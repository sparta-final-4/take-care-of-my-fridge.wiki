> 🧊 **냉장고에 무엇이 얼마나 있고 언제까지 먹어야 하는지** 한눈에 보여 주는 도메인입니다. 재료를 넣는 순간부터 다 먹거나 버릴 때까지를 기록합니다.

| 항목 | 내용 |
|---|---|
| 백엔드 패키지 | `domain/fridge`, `domain/ingredient`(표준 재료 사전·매칭) |
| 주요 테이블 | `fridge`, `fridge_item_logs`, `fridge_commerce_histories`, `ingredients` |
| 외부 연동 | Elasticsearch(재료 후보 검색), Kafka `purchase-confirmed` 수신 |

---

## 1. 무엇을 하나요
- **재료 등록**: 여러 재료를 한 번에 등록합니다. 보관 방식·소비기한을 비우면 표준 재료의 기본값(`오늘 + defaultShelfDays`)으로 채웁니다.
- **표준 재료 매핑**: "국산 흙대파 300g", "서울우유"처럼 제각각인 이름을 표준 재료(대파, 우유)로 잇습니다. 레시피·검색·AI 상담이 모두 이 표준 재료 ID로 냉장고와 비교합니다.
- **빼기·비우기**: 쓴 만큼만 빼는 부분 소진, 사유(`CONSUMED`·`DISCARDED`·`WRONG_ENTRY`)를 남기는 비우기를 지원합니다.
- **변동 이력**: 언제 넣고 언제 꺼냈는지 기간별 타임라인으로 봅니다.
- **구매 확정 자동 입고**: 주문을 구매 확정하면 산 상품이 표준 재료로 바뀌어 냉장고에 들어옵니다.
- **요리 완료 자동 차감**: 요리 기록 도메인이 요리 완료를 남기면 레시피 재료만큼 냉장고에서 뺍니다.

## 2. 핵심 흐름

### 재료 이름 → 표준 재료 매핑 (`IngredientMatcher`)
```mermaid
flowchart LR
    A["입력 이름<br/>[특가] 국산 흙대파 300g"] --> B["다듬기<br/>괄호·수량·단위 제거"]
    B --> C{DB에 같은 이름?}
    C -- 예 --> OK[표준 재료]
    C -- 아니오 --> D["ES 후보 검색"]
    D --> E{1등이 정확 일치?}
    E -- 예 --> OK
    E -- 아니오 --> F{"입력 이름이 후보 이름으로 끝남?<br/>(두 글자 이상 후보)"}
    F -- 예 --> OK
    F -- 아니오 --> X["ING_CUSTOM (기타)"]
```
- 한국어 재료명은 수식어가 앞에, 재료가 끝에 온다는 점을 이용해 **끝부분이 같은 후보만** 고릅니다. 점수만 보면 "마늘빵 → 마늘", "콜라 → 루콜라"처럼 엉뚱한 재료가 잡히기 때문입니다.
- ES가 꺼져 있거나 장애면 그 이름은 `ING_CUSTOM`으로 두고 등록은 계속합니다.

### 구매 확정 → 냉장고 입고
```mermaid
sequenceDiagram
    participant O as 주문
    participant K as Kafka<br/>purchase-confirmed
    participant F as 냉장고
    O->>O: 구매 확정 (커밋)
    O-)K: 확정 수량이 남은 주문 상품 발행
    K-)F: PurchaseConfirmedConsumer
    F->>F: 이미 입고된 주문 상품 거르기
    F->>F: 상품 → 표준 재료 변환 후 저장<br/>+ 입고 이력(order_item_id UNIQUE)
    Note over F: 같은 메시지가 다시 와도<br/>유니크 제약으로 건너뜀
```

## 3. 주요 API
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/fridge/items` | 내 냉장고 재료 목록 |
| POST | `/api/fridge/items` | 재료 여러 개 등록 |
| PATCH | `/api/fridge/items/{fridgeId}` | 재료 수정(보낸 칸만) |
| POST | `/api/fridge/items/{fridgeId}/take-out` | 일부·전부 빼기 |
| DELETE | `/api/fridge/items/{fridgeId}` | 사유와 함께 비우기 |
| GET | `/api/fridge/logs` | 변동 이력(기간) |

전체 요청·응답은 [냉장고 API 명세](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/fridge-api.md)를 봅니다.

## 4. 다른 도메인과의 연결
| 상대 | 주고받는 것 |
|---|---|
| 주문 | 구매 확정 메시지(Kafka)를 받아 입고 |
| 요리 기록 | 요리 완료 때 재료 차감 요청(`consumeForCooking`) |
| 통합검색 | 레시피 재료와 내 냉장고 재료 비교(`fridge-matches`) |
| AI 상담 | 냉장고 재료·임박 재료로 추천, "냉장고 보기" 답 |

## 5. 기술 포인트
- **동시성**: 단건 수정·빼기·비우기는 `SELECT ... FOR UPDATE`로 행을 잠급니다. 요리 차감은 교착을 막으려고 `ingredientId` 오름차순으로 잠그고, 같은 재료는 소비기한 빠른 순(FIFO)으로 뺍니다.
- **부분 수정**: 수정은 보낸 칸만 바꿔, 수정 창을 연 사이 요리 차감으로 바뀐 수량을 덮어쓰지 않습니다.
- **트랜잭션 밖 매핑**: ES 매핑은 쓰기 트랜잭션 밖에서 해 DB 잠금 시간을 줄입니다.
- **0 보정**: 남은 양이 0.05 미만이면 0으로 보고 행을 지웁니다.
- **멱등 입고**: 입고 이력의 `order_item_id` 유니크 제약으로 Kafka 재전송에도 한 번만 들어옵니다. 다른 실패는 재시도 뒤 DLT로 보냅니다.

## 6. 관련 문서
- 설계: [냉장고 설계](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/fridge.md)
- API: [냉장고 API 명세](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/fridge-api.md)
- 데이터: [ERD](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/database/erd.md) · [데이터 사전](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/database/data-dictionary.md)
