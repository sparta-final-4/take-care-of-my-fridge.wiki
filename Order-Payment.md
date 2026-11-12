> 💳 **부족한 재료를 장바구니에 담아 주문하고, PortOne으로 결제하고, 상품 단위로 환불받고, 관리자가 매출을 정산하는** 커머스 흐름 전체입니다. 장바구니·주문·결제·환불·정산 다섯 도메인을 묶어 설명합니다.

| 항목 | 내용 |
|---|---|
| 백엔드 패키지 | `domain/cart`, `domain/order`, `domain/payment`, `domain/webhook`, `domain/refund`, `domain/settlement`, `infra/portone` |
| 주요 테이블 | `carts`, `cart_items`, `orders`, `order_items`, `payments`, `payment_histories`, `webhook_events`, `billing_keys`, `payment_pins`, `refunds`, `refund_items`, `daily_sales` |
| 외부 연동 | PortOne V2(결제창·빌링키·웹훅), Redis(주문번호 순번), Kafka `purchase-confirmed` 발행, ShedLock |

---

## 1. 무엇을 하나요
- **장바구니**: 회원당 하나, 같은 상품은 수량을 더합니다. 가격·할인은 저장하지 않고 조회할 때마다 읽습니다.
- **주문**: 장바구니 항목 1~50개로 주문하고, 주문 시점의 상품명·이미지·정가·단가를 **스냅샷**으로 저장합니다. 재고는 주문을 만들 때 확정합니다.
- **결제**: 카카오페이·토스페이·이지페이·KG이니시스·토스페이먼츠 결제창과, 등록 카드(빌링키) + 결제 비밀번호 6자리 결제를 지원합니다.
- **환불**: 결제 완료 주문의 일반 상품을 상품·수량 단위로 부분·전체 환불합니다. 관리자 승인 없이 바로 PG에 취소를 요청합니다.
- **정산**: 결제 이력 원장으로 일·주·월 결제·환불·순매출과 결제 수단별 합계를 봅니다.
- **자동 처리**: 결제 안 한 주문 5분 뒤 만료, 결제 완료 7일 뒤 자동 구매 확정, 매일 00:10 전날 매출 집계.

## 2. 핵심 흐름

### 주문 상태
```mermaid
stateDiagram-v2
    [*] --> PENDING: 주문하기
    PENDING --> [*]: 취소 · 5분 만료<br/>(결제 시도 없음, 행 삭제)
    PENDING --> CANCELLED: 결제 정리<br/>(시도 후 10분 방치)
    PENDING --> PAID: 결제 승인
    PAID --> CONFIRMED: 구매 확정 · 7일 자동 확정<br/>· 환불 뒤 확정
    PAID --> REFUNDED: 전액 환불
    CONFIRMED --> [*]
    REFUNDED --> [*]
```

### 결제창 결제
```mermaid
sequenceDiagram
    actor U as 회원
    participant P as 결제
    participant PG as PortOne
    participant O as 주문
    participant C as 장바구니
    U->>P: 결제 준비 (결제대행사 선택)
    P->>P: 남은 결제 대기 건 PG 조회 후 정리
    P-->>U: 결제 ID · 채널 키 · 결제 방식
    U->>PG: 결제창에서 결제
    U->>P: 결제 확정 요청
    P->>PG: 결제 건 직접 조회 (브라우저 결과는 믿지 않음)
    P->>P: 금액 = 주문 금액? 만료 전 결제?
    alt 불일치 · 만료 · 주문이 결제 대기 아님
        P->>PG: 보상 취소
    else 정상
        P->>O: 결제 완료 처리 (PAID)
        P--)C: PaymentCompletedEvent → 결제한 상품 장바구니에서 삭제
    end
    PG--)P: 웹훅 (창을 닫아 확정 요청이 안 와도 승인)
```

### 환불
신청 → `REQUESTED` 저장 → **트랜잭션 밖에서** PG 부분 취소(멱등 키 = 환불 ID 기반 UUID) → 성공하면 `COMPLETED` + 재고 복구 + 결제 이력에 취소 기록 + 주문 상태 맞춤. PG 결과를 모르면 바로 PG를 조회하고, 그래도 모르면 웹훅·5분 주기 정리 스케줄러가 마무리합니다.

## 3. 주요 API
| Method | Path | 설명 |
|---|---|---|
| GET · POST · PATCH · DELETE | `/api/cart-items` | 장바구니 조회 · 담기 · 수량 변경 · 삭제 |
| POST | `/api/orders` | 주문하기 (`Idempotency-Key` 필수) |
| GET | `/api/orders` · `/api/orders/{orderId}` · `/checkout` | 주문 목록 · 상세 · 주문 확인 화면 |
| PATCH | `/api/orders/{orderId}/cancel` · `/confirm` | 취소 · 구매 확정 |
| POST | `/api/orders/{orderId}/payments` | 결제창 결제 준비 |
| POST | `/api/orders/{orderId}/payments/billing-key` | 등록 카드 결제 |
| POST | `/api/payments/confirm` | 결제 확정 |
| POST | `/api/webhooks/portone` | PortOne 웹훅 |
| * | `/api/billing-keys`, `/api/payment-pin` | 카드 등록·관리, 결제 비밀번호 |
| POST · GET | `/api/refunds`, `/refundable-items`, `/summaries` | 환불 신청 · 환불 가능 수량 · 내역 |
| GET | `/api/admin/settlements`, `/payments`, `/today` | 정산 · 건별 · 오늘 매출 |

전체 요청·응답은 [장바구니](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/cart-api.md) · [주문](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/order-api.md) · [결제](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/payment-api.md) · [환불](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/refund-api.md) · [정산](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/settlement-api.md) API 명세를 봅니다.

## 4. 다른 도메인과의 연결
| 상대 | 주고받는 것 |
|---|---|
| 상품 | 재고 차감(주문)·복구(취소·환불), 판매 상태 |
| 할인 행사 | 판매가 확인, 번개 드롭 남은 수량 차감·복구, 1인 1개 한도 |
| 냉장고 | 구매 확정 메시지(Kafka `purchase-confirmed`) → 자동 입고 |
| 관리자 분석 | 구매 확정 수량 − 완료 환불 수량 = 순판매(예측·할인 후보 입력) |

## 5. 기술 포인트
- **주문 멱등성**: `Idempotency-Key`로 같은 요청을 다시 보내면 처음 주문을 돌려줍니다.
- **가격 변경 감지**: 화면에서 본 단가·할인 구분이 주문 시점과 하나라도 다르면 오르든 내리든 거절합니다(`ORDER_010`).
- **동시성**: 장바구니 행 → 상품 행 순서로 `SELECT ... FOR UPDATE`를 잡습니다. 환불 신청과 구매 확정은 같은 주문 행을 잠가 하나씩 처리합니다. 분산 락 라이브러리는 쓰지 않습니다.
- **주문번호**: 밀리초 17자리 + Redis 밀리초별 순번 3자리로 서버가 여러 대여도 겹치지 않습니다. Redis에 못 붙으면 503으로 거절합니다.
- **결제는 서버가 확인**: 금액은 클라이언트 값이 아니라 주문 금액을 쓰고, 결과는 PG를 직접 조회해 판단합니다. 금액 불일치·만료 후 결제·이미 처리된 주문이면 PG를 **보상 취소**합니다.
- **결제 1:N**: 한 주문에 결제 시도가 여러 건 생길 수 있고, 결제 대기 건은 최대 한 건입니다.
- **웹훅**: PortOne SDK로 서명을 검증하고 `webhook_id` UNIQUE로 한 번만 처리합니다. 받을 때마다 PG를 다시 조회해 상태를 맞춥니다.
- **빌링키 보호**: 빌링키는 AES-256-GCM 암호문과 HMAC-SHA256 지문만 저장하고, PortOne 호출 직전에만 풉니다. 결제 비밀번호는 5번 틀리면 잠깁니다.
- **환불 정합성**: PG 누적 취소 금액 − 기록된 취소 금액으로 결과를 판단합니다. 한 주문에 진행 중 환불은 한 건만 둡니다.
- **결제 이력 = 원장**: 결제 상태에 환불을 섞지 않고 `payment_histories`에 결제·부분 취소·전체 취소를 남깁니다. 정산은 이 원장만 읽고, 재집계는 몇 번 돌려도 결과가 같습니다.
- **커밋 뒤 비동기**: 장바구니 삭제, 구매 확정 Kafka 발행은 `AFTER_COMMIT`으로 분리해 실패해도 결제·확정을 되돌리지 않습니다.
- **스케줄러 중복 실행 방지**: 주문 만료·자동 확정·환불 정리·정산·빌링키 삭제 재시도는 ShedLock으로 한 서버만 실행합니다. 결제 만료·정리 스케줄러(`PaymentTimeoutScheduler`)에는 ShedLock이 없고, 상태 조건을 확인한 뒤 바꿉니다.

## 6. 관련 문서
- 설계: [장바구니](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/cart.md) · [주문](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/order.md) · [결제](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/payment.md) · [등록 카드 결제](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/payment-card.md) · [환불](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/refund.md) · [정산](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/settlement.md)
- 데이터: [ERD](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/database/erd.md) · [데이터 사전](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/database/data-dictionary.md)
