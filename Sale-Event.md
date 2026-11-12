> ⚡ **관리자가 상품에 기간 한정 할인(특가·번개 드롭)을 걸고, 상품·장바구니·주문 어디서든 같은 판매가를 보이게 하는** 할인 행사 도메인입니다.

| 항목 | 내용 |
|---|---|
| 백엔드 패키지 | `domain/sale` |
| 주요 테이블 | `sale_events`, `sale_event_items` |
| 외부 연동 | Kafka `notification-requested` 발행(번개 드롭 시작 알림), ShedLock |

---

## 1. 무엇을 하나요
- **특가**: 정해진 기간 동안 상품을 할인가로 팝니다.
- **번개 드롭**: 짧은 시간 수량 한정으로 열리는 행사입니다. 1인 1개만 살 수 있고, 시작하면 일반 회원 모두에게 알림을 보냅니다.
- **행사 관리**: 시작 전에는 수정·삭제, 진행 중에는 중간 종료를 할 수 있습니다. 한 상품은 예정·진행 중인 행사에 하나만 들어갑니다.
- **판매가 한 입구**: 상품 목록·상세·검색, 장바구니, 주문이 모두 `SaleEventReader` 하나로 단가·할인·품절을 읽습니다.
- **지금 뜨는 할인**: 메인 화면에 진행 중 할인 상품을 최근 7일 검색 클릭이 많은 순으로 최대 6개 보여 줍니다.

## 2. 핵심 흐름

### 행사 상태
```mermaid
stateDiagram-v2
    [*] --> 예정: 등록 (시작은 지금 이후)
    예정 --> 예정: 수정 (시작 전)
    예정 --> [*]: 삭제 (시작 전)
    예정 --> 진행중: 시작 시각 도래 (1분 주기)
    진행중 --> 종료: 중간 종료 · 종료 시각 도래
    종료 --> [*]
```
- 진행 중인지는 **상태 값이 아니라 시각**(시작 ≤ 지금 < 종료)으로 판단합니다. 상태 값은 목록 조회와 상태 갱신용입니다. 그래서 상태 갱신이 1분 늦어도 가격은 정확히 그 시각에 바뀝니다.

### 번개 드롭 시작 알림
```mermaid
sequenceDiagram
    participant S as 할인 행사 스케줄러
    participant M as 회원
    participant K as Kafka
    participant N as 알림
    S->>S: 예정 → 진행 중 (번개 드롭)
    S->>M: 정지되지 않은 일반 회원 ID 조회
    S-)K: notification-requested (회원마다, 키 = 회원 ID)
    K-)N: 알림 저장 → SSE 신호
```

## 3. 주요 API
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/sales/popular` | 메인 "지금 뜨는 할인" |
| GET | `/api/admin/sale-events` · `/{saleEventId}` | 행사 목록 · 상세 |
| GET | `/api/admin/sale-events/products` | 등록 가능한 후보 상품 |
| POST | `/api/admin/sale-events/special` · `/flash-drop` | 특가 · 번개 드롭 등록 |
| PATCH | `/api/admin/sale-events/{saleEventId}` · `/end` | 수정 · 중간 종료 |
| DELETE | `/api/admin/sale-events/{saleEventId}` | 삭제 (시작 전만) |

전체 요청·응답은 [할인 행사 API 명세](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/sale-event-api.md)를 봅니다.

## 4. 다른 도메인과의 연결
| 상대 | 주고받는 것 |
|---|---|
| 상품 | 정가·재고·판매 상태 읽기 (판매 중지·품절은 등록 불가) |
| 장바구니 | 진행 중 할인 조회, 번개 드롭 1개 한도 |
| 주문 | 판매가 확인, 번개 드롭 남은 수량 차감·복구 |
| 검색 | 최근 7일 상품 클릭 수 |
| 회원 · 알림 | 알림 대상 회원 ID → 알림 요청 |
| 관리자 분석 | 할인 후보에서 고른 상품을 원클릭으로 행사 등록 |

## 5. 기술 포인트
- **할인가 계산 한 곳**: 정가 × (100 − 할인율) / 100의 원 아래를 버립니다. 판매가를 읽는 입구가 하나라 화면마다 가격이 어긋나지 않습니다.
- **번개 드롭 수량**: 한정 수량 = 남은 수량으로 시작해 주문하면 줄고 취소하면 한정 수량까지 늘어납니다. 주문 도메인이 상품 재고와 함께 한 트랜잭션에서 뺍니다.
- **원자적 등록**: 여러 상품을 한 번에 등록할 때 한 상품이라도 거절되면 모두 저장하지 않습니다.
- **스케줄러 중복 방지**: 1분 주기 상태 갱신은 ShedLock(`saleEventOpenClose`)으로 한 서버만 실행합니다.
- **알림은 커밋 뒤**: 번개 드롭 알림은 상태 변경 커밋 뒤 Kafka로 보내, 알림 장애가 행사 시작을 막지 않습니다.

## 6. 관련 문서
- 설계: [할인 행사 설계](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/sale-event.md)
- API: [할인 행사 API 명세](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/sale-event-api.md)
- 함께 보기: [실시간 알림](Notification) · [관리자 & 판매 분석](Admin-Analytics)
