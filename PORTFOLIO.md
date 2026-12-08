# AudiSay: 제가 맡은 부분 (이윤우)

6명이 만든 AudiSay에서 제가 맡은 부분만 정리한 문서입니다. 서비스 전체 소개와 실행 방법은 [README](README.md)에 있습니다.

## 한눈에

- **서비스**: 시각장애인을 위한 AI 영상 화면해설. 해설을 듣기만 하지 않고 "방금 누가 골 넣었어?"처럼 묻고 원하는 장면으로 옮겨 갈 수 있습니다
- **기간**: 2026.10.05 ~ 11.18 (약 6주)
- **팀**: 6명 (백엔드·AI 1(본인) · 백엔드 1 · AI 1 · 인프라·프론트 1 · 프론트 2)
- **맡은 일**
  - 서비스 백엔드: 해설 생성 작업 관리, 상태 전달(SSE), 해설 조회 API
  - AI 기능 연동: 음성 챗봇(의도 분류·장면 검색·답변), 인증 서류 OCR
  - 서비스 안정화: 메시지 유실 방지(Outbox), 응답 캐시, LLM 호출 관리
- **기술**: Java 21 · Spring Boot 4 · JPA · PostgreSQL 16 + pgvector · Redis · RabbitMQ · Resilience4j · SSE · ONNX Runtime · JUnit · k6

| 지표 | 전 → 후 | 조건 |
|---|---|---|
| 브로커 장애 중 메시지 유실 | 50/50 → **0** | 로컬, RabbitMQ 40초 중단 재현, 작업 50개 |
| 해설 조회 p95 | 562ms → **61ms** | 로컬, 같은 요청 100회, 동시 30 |
| 챗봇 의도 분류 정확도 | 95.5% → **99.1%** (111/112) | 직접 만든 의도 분류 112문항 |
| 인증 서류 OCR 한 장 | 4.7초 → **0.96초** | 견본 24장, 판정 24/24 |

## 화면

화면은 프론트 팀원들이 만들었고, 저는 이 화면들이 부르는 서버를 맡았습니다. 누르면 원본이 열립니다.

| 재생 화면과 음성 챗봇 | 해설 생성 중 |
| :---: | :---: |
| <a href="exec/image/%EC%A7%88%EB%AC%B8%ED%95%98%EA%B8%B0.png"><img src="docs/portfolio/audisay_chat.png" width="420" alt="재생 화면과 음성 챗봇"></a> | <a href="exec/image/%ED%95%B4%EC%84%A4%EC%83%9D%EC%84%B1%EC%A7%84%ED%96%89.png"><img src="docs/portfolio/audisay_progress.png" width="420" alt="해설 생성 진행 화면"></a> |
| “생선 가게 장면으로 가 줘”라고 하면 1분 36초로 옮깁니다 | 진행률은 서버가 SSE로 보냅니다 |
| **30초 요약** | **관리자 챗봇 품질 통계** |
| <a href="exec/image/30%EC%B4%88%EC%9A%94%EC%95%BD.png"><img src="docs/portfolio/audisay_summary.png" width="420" alt="30초 요약 안내"></a> | <a href="exec/image/%EA%B4%80%EB%A6%AC%EC%9E%90_%EC%B1%97%EB%B4%87%ED%92%88%EC%A7%88%ED%86%B5%EA%B3%84.png"><img src="docs/portfolio/audisay_stats.png" width="420" alt="관리자 챗봇 품질 통계"></a> |
| 해설 조회 API 네 개 가운데 하나입니다 | AI 호출 기록으로 집계합니다(팀원·테스트 계정 사용분) |

## 구조

```mermaid
flowchart LR
    B["브라우저 (팀원)"] -->|"REST · SSE"| S["Spring Boot (제 담당)<br>작업 흐름 · 챗봇 · 조회 · OCR"]
    S <-->|"Outbox · 단계별 큐 · DLQ"| Q["RabbitMQ"]
    Q <--> W["AI 서버 (팀원)"]
    S --> P[("PostgreSQL + pgvector")]
    S --> R[("Redis<br>Pub/Sub · 캐시 · 락")]
    S -.->|"애매할 때만"| L["LLM API<br>Gemini → Claude"]
```

| 맡은 일 | 코드 위치 |
|---|---|
| 해설 생성 작업 흐름 | [`domain/job`](backend/src/main/java/com/audisay/domain/job), [`global/messaging/outbox`](backend/src/main/java/com/audisay/global/messaging/outbox) |
| 해설 조회 | [`domain/description`](backend/src/main/java/com/audisay/domain/description) |
| 음성 챗봇 | [`domain/chat`](backend/src/main/java/com/audisay/domain/chat) |
| LLM 호출 | [`global/external/llm`](backend/src/main/java/com/audisay/global/external/llm) |
| 인증 서류 OCR | [`global/external/ocr`](backend/src/main/java/com/audisay/global/external/ocr), [`domain/user/verification`](backend/src/main/java/com/audisay/domain/user/verification) |

팀원 작업(제 작업이 아님): AI 서버·해설 프롬프트·GPU 서버·음성 합성(AI 팀원), 회원·인증·업로드·관리자 API(백엔드 팀원), 배포·CI/CD·모니터링(인프라 팀원), 화면 전체(프론트 팀원). 코드의 상당 부분은 Claude와 함께 썼고, 구조와 대안 선택, 평가 문항과 채점 기준, 측정과 결과 해석은 직접 했습니다.

## 고른 것과 버린 것

| 결정 | 고른 것 | 버린 대안과 이유 |
|---|---|---|
| 말을 알아듣는 방법 | 규칙이 먼저, 애매한 말만 LLM | 모든 말을 LLM으로: 말 한 번마다 비용과 1~3초 지연 |
| LLM 모델 | 경량 모델 + 실패하면 다른 회사 모델 | 상위 모델: 4개 비교, 장면 찾기 정답률은 같고 비용·지연만 큼 |
| 장면을 찾는 단위 | 대사·해설 한 줄 + 키워드·벡터 검색 | 장면 통째: 장면이 길면 이동 위치가 장면 시작으로 감 |
| 인증 서류 글자 인식 | Spring 안에서 ONNX 모델 실행 | 외부 AI: 주민번호가 담긴 서류가 밖으로 나감 |
| 작업 메시지 발행 | 같은 트랜잭션에 저장 후 발행(Outbox) | 저장 후 바로 발행: 브로커가 꺼지면 메시지가 사라짐 |

## 트러블슈팅

### 1. 브로커가 꺼져도 API는 성공을 돌려줬습니다

| | |
|---|---|
| 상황 | 해설 생성 작업을 Spring 서버와 AI 서버가 RabbitMQ 메시지로 주고받게 만들던 중 |
| 문제 | RabbitMQ가 멈춘 동안에도 해설 요청은 202(정상)를 받는데, 메시지는 사라졌습니다 |
| 원인 | 커밋한 뒤 바로 발행하는 방식이라, 발행이 실패하면 작업 행만 남았습니다 |
| 해결 | 메시지를 업무 데이터와 같은 트랜잭션에 Outbox 테이블로 저장하고, 커밋 뒤 발행해 브로커 확인(publisher confirm)을 받으면 SENT로 표시. 남은 메시지는 10초마다 다시 발행 |
| 재시도 규칙 | 브로커에 연결되지 않으면 횟수를 세지 않고 계속 재시도. 브로커가 거부(nack)하거나 확인이 늦으면 횟수를 세고, 5회가 되면 FAILED와 오류 로그. 재발행 기능은 없고, 그 작업은 멈춘 작업 정리 스케줄러가 FAILED로 바꿔 다시 요청할 수 있게 함 |
| 중복 처리 | 최종 기준은 DB 상태: 작업 행을 잠근 뒤 끝난 작업·조각의 이벤트는 무시. Redis 기록(`job:event:done:{메시지 ID}`, 1일)은 빠른 건너뛰기용으로 DB 커밋 뒤에만 남겨, 롤백된 처리는 재전달 때 다시 처리됨. 두 저장소를 한 트랜잭션으로 묶지는 않음 |
| 결과 | RabbitMQ를 40초 멈춘 채 작업 50개를 만든 재현 실험에서 유실 50/50 → **0**, 브로커 재가동 후 7.5초 안에 남은 메시지 발행 |
| 코드 | [`OutboxRelay`](backend/src/main/java/com/audisay/global/messaging/outbox/OutboxRelay.java) · [`JobEventDeduplicator`](backend/src/main/java/com/audisay/domain/job/service/JobEventDeduplicator.java) · [`JobMessagePublisherTest`](backend/src/test/java/com/audisay/domain/job/service/JobMessagePublisherTest.java)(커밋되면 SENT, 롤백되면 Outbox와 메시지 모두 없음) |

### 2. 잠금이 없으면 합치기가 두 번이 아니라 한 번도 안 됐습니다

| | |
|---|---|
| 상황 | 해설 조각이 모두 끝나면 합치기 단계로 넘어가게 만들던 중 |
| 문제 | 마지막 조각 이벤트가 동시에 도착하면 작업이 합치기로 넘어가지 못하고 멈췄습니다 |
| 원인 | 중복 실행을 예상했는데 실제로는 누락이었습니다. 두 트랜잭션이 서로 커밋 전 상태를 읽고 둘 다 "아직 남은 조각이 있다"고 판단했습니다 |
| 해결 | 이벤트를 처리할 때마다 작업 행을 잠갔습니다 |
| 결과 | 리스너 10개로 이벤트 1,000개를 한꺼번에 보낸 실험에서 합치기 누락 30/100 → **0**, 처리량은 거의 같음(초당 396 → 383) |

### 3. 느린 원인이 예상과 달랐습니다

| | |
|---|---|
| 상황 | 재생 화면이 부르는 해설 조회 API를 동시 요청 30개로 재던 중 |
| 문제 | p95가 562ms였습니다 |
| 원인 | N+1 쿼리와 DB 연결 부족을 의심했지만, 음성 주소 서명을 끈 채 다시 재 보니 바로 빨라졌습니다. 문장마다 하던 서명 계산이 원인이었습니다 |
| 해결 | 응답 전체 대신 음성 파일별 서명 주소만 캐시(관리자가 해설을 고쳐도 캐시를 비우지 않아도 되게). 주소 유효기간 6시간, 캐시는 그 1/6인 1시간이라 만료 전에 새 주소로 바뀝니다. JSON은 gzip 압축 |
| 결과 | p95 562ms → **61ms**, 초당 처리량 90건 → 576건, 응답 66.9KB → 10.8KB (세 값 모두 로컬, 요청 100회, 동시 30) |
| 코드 | [`AudioUrlResolver`](backend/src/main/java/com/audisay/global/external/s3/AudioUrlResolver.java) · [`AudioUrlResolverTest`](backend/src/test/java/com/audisay/global/external/s3/AudioUrlResolverTest.java)(같은 키는 한 번만 서명, 유효기간의 1/6이 지나면 다시 서명) |

### 4. 챗봇의 말 한 번이 곧 LLM 비용이었습니다

| | |
|---|---|
| 상황 | 재생 중 하는 말을 9가지 의도로 나눠 장면 이동, 설정 변경, 답변으로 보내는 챗봇을 만들던 중 |
| 문제 | 말 한 번이 곧 LLM 호출이라 비용이 쌓이고, 지연은 사용자가 그대로 기다립니다 |
| 원인 | 모든 말을 LLM에 보내고 있었고, 어떤 설계가 나은지 판단할 기준이 없었습니다 |
| 해결 | 평가 문항 192개(의도 112 · 장면 찾기 45 · 답변 35)를 먼저 쓰고, 규칙이 먼저 처리해 애매한 말만 LLM에 보내게 했습니다. 장면 찾기는 한 줄 단위로 키워드와 벡터 검색을 합치고, 키워드가 확실하면 LLM을 건너뜁니다 |
| 결과 | 의도 분류 112문항: 정확도 95.5% → **99.1%**(111/112), 그중 77.7%를 LLM 없이 규칙으로 처리, 분류 비용 −77% · 장면 찾기 98문항(개발 45 + 따로 만든 확인용 53): 정답 80% → 87%, LLM 비용 −58% · 모델 4개 비교: 장면 찾기 정답률이 상위 모델과 같은 경량 모델로 비용 −84%, p95 3.09초 → 1.17초 |
| 주의 | 비율은 모두 직접 만든 평가 문항 기준이라 실제 서비스 발화 분포와는 다를 수 있습니다 |
| 코드 | [`RuleIntentClassifier`](backend/src/main/java/com/audisay/domain/chat/intent/RuleIntentClassifier.java) · [`RuleIntentClassifierTest`](backend/src/test/java/com/audisay/domain/chat/intent/RuleIntentClassifierTest.java) |

### 5. 인증 서류를 서버 밖으로 보낼 수 없었습니다

| | |
|---|---|
| 상황 | 시각장애인 인증 서류를 판정하는 기능을 만들던 중 |
| 문제 | 서류에 주민번호가 있어 외부 AI로 보낼 수 없었고, 팀 GPU 서버는 공용에 24시간마다 만료, Tesseract는 한국어 사진에 약했습니다 |
| 해결 | PaddleOCR 모델(ONNX)을 Spring 안에서 실행하고, 트랜잭션 밖에서 동시 1건·하루 5회로 제한 |
| 결과 | 견본 24장 판정 24/24, 한 장 4.7초 → **0.96초** |
| 점검 | 제 코드를 다시 보다가 작은 PNG 한 장으로 메모리가 바닥나는 구멍과, OCR이 오래 걸리면 확인 없이 승인되던 구멍을 찾아 막았습니다 |

### 6. 부하 테스트의 첫 숫자가 틀렸습니다

| | |
|---|---|
| 상황 | k6로 해설 조회 처리량 한계를 재던 중 |
| 문제 | 초당 430건에서 꺾이는 것처럼 보였습니다 |
| 원인 | k6가 시험 도중 가상 사용자를 만들면서 같은 PC의 CPU를 먼저 썼습니다. 서버 한계가 아니었습니다 |
| 해결 | 가상 사용자를 처음에 모두 만들고 초당 건수를 고정해 다시 쟀습니다 |
| 결과 | 로컬 천장은 커넥션 풀 10에서 초당 745건, 풀 20에서 895건(이후는 PC CPU 한계) |

## 같은 방식으로 확인한 나머지 (로컬, 옛 방식 → 지금)

| 주입한 상황 | 전 → 후 |
|---|---|
| 처리 도중 롤백 뒤 같은 메시지 20개 재전달 | 멈춘 작업 20/20 → 0 |
| AI 서버 장애 8가지 상태 주입 | 남은 작업 15/24 → 0 (정상 작업 오판 0/9) · [`StaleJobCleanerTest`](backend/src/test/java/com/audisay/domain/job/service/StaleJobCleanerTest.java) |
| 조각 실패율 10%, 작업 100개 | 작업 실패 67% → 13% |

이 장치를 다 넣고도 작업 하나에 Spring이 쓰는 시간은 약 162ms, 해설 생성 전체의 0.2~0.6%입니다. Spring 테스트 636개 중 635개 통과(실패 1개는 로컬 환경 문제).

## AI를 쓴 방식

- 챗봇 코드와 평가·측정 스크립트의 상당 부분은 Claude와 함께 썼습니다
- 무엇을 잴지(평가 문항 192개와 채점 기준), 어떤 설계를 고를지, 결과를 어떻게 읽을지는 직접 정했습니다
- 설계를 바꿀 때마다 같은 문항으로 다시 재서, AI가 쓴 코드가 실제로 나아졌는지 숫자로 확인했습니다

## 돌아보며

- **배운 점**: 정상처럼 보이는 실패는 일부러 만들어 봐야 보입니다. 브로커가 꺼져도 API는 202를 돌려줬고, 동시 이벤트는 예상과 반대로 누락을 냈습니다. 평가 문항이 없으면 "더 좋아졌다"를 말할 수 없다는 것도 배웠습니다
- **아쉬운 점**: 측정이 로컬 PC와 제가 만든 문항 기준이고 실사용자 데이터는 없습니다. 부하 테스트에서 첫 숫자를 결론으로 말했다가 다시 재서 고친 일이 두 번 있었습니다
- **다시 한다면**: 해설 조회는 메서드 전체가 한 트랜잭션이라 요청 하나가 DB 연결을 약 13ms 잡습니다. 처리량이 더 필요하면 커넥션 풀을 늘리기 전에 공개된 해설 응답을 캐시하겠습니다
