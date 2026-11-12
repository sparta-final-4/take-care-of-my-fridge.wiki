> 📈 **관리자가 다음 주 판매량을 예측해 보고, 할인하면 판매가 늘 상품을 골라 바로 행사로 등록하는** 관리자 분석 영역입니다. 판매 예측·할인 후보·관리자 작업 이력을 묶어 설명합니다.

| 항목 | 내용 |
|---|---|
| 백엔드 패키지 | `domain/forecast`, `domain/deal`, `domain/admin` |
| 별도 모듈 | `forecast_model/` (Python + PyTorch 예측 워커) |
| 주요 테이블 | `prediction_runs`, `sales_forecasts`, `forecast_batch_runs`, `deal_analyses`, `deal_candidates`, `admin_audit_logs` |
| 외부 연동 | 예측 워커 HTTP(내부 네트워크, `FORECAST_WORKER_URL`), ShedLock |

---

## 1. 무엇을 하나요
- **다음 주 판매 TOP 10 예측**: 과거 순판매 이력으로 PyTorch 모델을 학습해 다음 주 상품별 판매량을 예측합니다.
- **예측 vs 실제 비교**: 주가 끝나면 실제 판매량을 확정해 예측과 나란히 보여 줍니다.
- **할인 후보 추천**: 대상 요일·할인율을 정해 분석을 돌리면, 검색 클릭은 많은데 구매가 적은 상품을 후보로 고르고 지난 할인 판매 기록으로 할인율에 따른 판매 증가율(할인 효과)을 계산합니다.
- **원클릭 행사 등록**: 검토에서 고른 후보를 기존 할인 행사 생성 서비스로 바로 등록합니다.
- **관리자 작업 이력**: 관리자 승격, 할인 분석 실행·검토·행사 등록을 성공·실패·권한 거부(DENIED)로 남기고 조회합니다.

## 2. 핵심 흐름

### 주간 판매 예측 배치
```mermaid
sequenceDiagram
    participant J as Java 배치 (매시간 확인)
    participant DB as MySQL
    participant W as Python 예측 워커
    Note over J: 일요일 18:00 입력 마감, 22:00 실행
    J->>DB: 구매 확정 수량 − 완료 환불 수량 (순판매)
    J->>J: 상품별 지난 28일 수량 · 과거 8주 학습 표본 · 기준선
    J->>W: 학습 + 다음 주 추론 요청
    W-->>J: 모델 버전 · 예측 수량
    J->>DB: prediction_runs · sales_forecasts 저장
    Note over J: 실패하면 다음 월요일 06:00 전까지 매시간 재시도
    Note over J: 주가 끝난 월요일 06:00에 실제 판매량 확정
```

### 할인 후보 분석
```mermaid
flowchart TD
    A[분석 실행<br/>대상 요일 · 할인율] --> B[입력 읽기<br/>상품 · 재고 · 4주 클릭 · 4주 순판매]
    B --> C{제외 판정}
    C -- 재고 50 미만 --> X1[LOW_STOCK]
    C -- 그 요일 판매 상위 --> X2[TOP_SELLER_ON_DAY]
    C -- 후보 --> D[클릭 − 구매 큰 순 정렬<br/>할인 효과 계산]
    D --> E[분석 · 후보 저장]
    E --> F[관리자 검토<br/>SELECTED · HELD]
    F --> G[행사 등록<br/>NONE → APPROVED]
```
- 할인 효과는 종료된 일반 특가가 3건 이상, 할인율 종류가 2개 이상일 때만 학습합니다. 모자라면 422와 함께 부족한 건수를 알려 줍니다.

## 3. 주요 API
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/admin/forecasts/latest` · `/{weekStart}` | 최신·주간 예측 |
| GET | `/api/admin/forecasts/demo` | dev 시연용 예측 |
| POST | `/api/admin/deal-analyses` | 할인 후보 분석 실행 |
| GET | `/api/admin/deal-analyses/latest` · `/{analysisId}` · `/demo` | 분석 결과 |
| PUT | `/api/admin/deal-analyses/{analysisId}/reviews` | 검토 저장 |
| POST | `/api/admin/deal-analyses/{analysisId}/event-requests` | 후보를 행사로 등록 |
| GET | `/api/admin/audit-logs` | 관리자 작업 이력 |

전체 요청·응답은 [판매 예측](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/forecast-api.md) · [할인 후보](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/deal-analysis-api.md) · [회원·관리자](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/member-auth-admin-api.md) API 명세를 봅니다.

## 4. 다른 도메인과의 연결
| 상대 | 주고받는 것 |
|---|---|
| 주문 · 환불 | 순판매 수량 (구매 확정일 기준, 완료 환불 차감) |
| 상품 | 상품 ID · 이름 · 정가 · 판매 상태 · 재고 |
| 검색 | 상품별 최근 4주 같은 요일 검색 클릭 수 |
| 할인 행사 | 특가 · 번개 드롭 생성과 행사 ID |
| 회원 | 관리자 역할 검사, 작업 이력의 행위자 |

## 5. 기술 포인트
- **Java ↔ Python 분리**: 데이터 집계·저장·스케줄은 Java, 학습·추론은 Python 워커가 맡습니다. 워커 포트는 호스트에 열지 않고 내부 네트워크로만 부릅니다.
- **놓친 배치 따라잡기**: 예측·실적 배치는 매시간 미확정 주를 확인해, 서버가 정해진 시각에 꺼져 있었어도 원래 기준 시각으로 처리합니다. ShedLock(`forecastPrediction`, `forecastActual`)으로 한 서버만 돕니다.
- **시간대 고정**: 운영 JVM 시간대를 `Asia/Seoul`로 고정해 주문·환불 시각과 배치 기준 시각을 맞춥니다.
- **같은 백엔드 안의 읽기 전용 조회**: 예측·할인 분석의 입력은 다른 도메인 서비스를 내부 호출로 읽습니다. 별도 HTTP API는 없고, 할인 분석은 상품 가격을 직접 바꾸지 않습니다.
- **분석은 덮어쓰지 않음**: 실행할 때마다 새 분석으로 저장해 이전 결과를 고치지 않습니다.
- **행사 등록 원자성**: 행사 생성과 후보 상태·행사 ID 기록을 한 트랜잭션으로 묶습니다.
- **시연 데이터 격리**: 시연 결과는 `syntheticData=true`로 저장하고 `/demo`로만 봅니다. 실제 행사 등록은 dev 환경에서만 허용합니다.
- **빈 결과 진단**: 최신 예측·분석이 없으면 404 메시지에 대상 상품 수·학습 표본 수·마지막 배치 상태처럼 왜 비었는지를 담습니다.

## 6. 관련 문서
- 설계: [판매 예측](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/sales-forecast.md) · [할인 후보](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/deal-analysis.md) · [회원(관리자 작업 이력)](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/member.md)
- 함께 보기: [할인 프로모션](Sale-Event) · [회원 & 인증](Member-Auth)
