> 🔎 **검색어 하나로 레시피와 상품을 찾고, 찾은 레시피를 내 냉장고 재료로 얼마나 만들 수 있는지** 보여 주는 영역입니다. 통합검색·레시피·상품 세 도메인을 묶어 설명합니다.

| 항목 | 내용 |
|---|---|
| 백엔드 패키지 | `domain/search`, `domain/recipe`, `domain/product`, `infra/elasticsearch`, `infra/s3` |
| 주요 테이블 | `recipes`, `recipe_ingredients`, `recipe_steps`, `recipe_tastes`, `products`, `ingredient_products`, `mealkit_products`, `search_*_histories` |
| 외부 연동 | Elasticsearch(nori 형태소·kNN), OpenAI 임베딩(`text-embedding-3-small`), Redis(인기 검색어), S3 Presigned URL |

---

## 1. 무엇을 하나요
- **레시피·상품 검색**: nori 형태소 분석으로 레시피(이름·재료·요약)와 상품(이름·설명)을 찾습니다. 필터(분류·조리 시간·난이도·가격)는 점수와 상관없는 필터로 겁니다.
- **벡터 검색 대체**: 레시피 키워드 결과가 0건이면 검색어 임베딩으로 kNN 검색을 한 번 더 합니다.
- **자동완성·인기 검색어**: 레시피 이름 자동완성(최대 8개), 최근 7일 인기 검색어 TOP 10을 줍니다.
- **냉장고 비교**: 레시피 재료와 내 냉장고 재료를 표준 재료 ID로 비교해 가진 재료·부족한 재료를 보여 줍니다.
- **레시피**: 목록·상세(재료·조리 단계·영양), 관리자 등록·수정을 제공합니다.
- **상품**: 재료 상품·밀키트 카탈로그, 관리자 등록·수정·판매 중지, 이미지 업로드를 제공합니다.

## 2. 핵심 흐름

### 레시피 검색
```mermaid
flowchart TD
    Q[검색 요청] --> E{검색어 있음 &<br/>엔진 = elasticsearch?}
    E -- 아니오 --> M[MySQL 조회]
    E -- 예 --> K["ES 키워드 검색<br/>cross_fields + AND<br/>이름^3 · 재료^2 · 요약"]
    K -- ES 장애 --> M
    K --> Z{결과 0건 &<br/>벡터 검색 켜짐?}
    Z -- 예 --> V["kNN 벡터 검색<br/>(같은 필터·정렬)"]
    Z -- 아니오 --> IDS
    V --> IDS[ES에서 ID 목록만 받음]
    IDS --> DB["ID 순서대로 DB에서 읽기<br/>가격·할인·판매 상태는 DB 값"]
    M --> R[응답]
    DB --> R
```
- ES는 **ID와 전체 건수만** 돌려주고, 화면에 보이는 값은 항상 DB에서 읽습니다. 색인이 늦어 판매 중지 상품이 섞여도 이때 걸러집니다.
- ES가 실패하면 오류 없이 MySQL 조회로 대신하고 경고 로그만 남깁니다.

### 색인 갱신
레시피·상품을 등록·수정·삭제하면 `RecipeChangedEvent`·`ProductChangedEvent`를 커밋 뒤 받아 그 문서만 다시 색인합니다. 상품은 매일 02시에 한 서버만(ShedLock `esProductReindex`) 전체를 다시 색인합니다.

## 3. 주요 API
| Method | Path | 설명 |
|---|---|---|
| GET | `/api/search/recipes` · `/api/search/products` | 레시피·상품 검색 |
| GET | `/api/search/suggestions` | 자동완성 |
| GET | `/api/search/popular` | 인기 검색어 |
| GET | `/api/search/fridge-matches` | 레시피 재료 ↔ 내 냉장고 비교 |
| POST | `/api/search/clicks` · `/api/search/recipe-clicks` | 검색 결과 클릭 기록 |
| GET | `/api/recipes` · `/api/recipes/{recipeId}` | 레시피 목록·상세 |
| GET | `/api/products` · `/api/products/{productId}` | 상품 목록·상세 |
| POST·PATCH | `/api/admin/recipes`, `/api/admin/products` | 관리자 등록·수정 |
| POST | `/api/admin/images/presign` | 상품 이미지 업로드 URL |

전체 요청·응답은 [검색](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/search-api.md) · [레시피](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/recipe-api.md) · [상품](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/api/product-api.md) API 명세를 봅니다.

## 4. 다른 도메인과의 연결
| 상대 | 주고받는 것 |
|---|---|
| 냉장고·재료 | 표준 재료 ID, 기본 양념 판단, 소비기한 안 지난 냉장고 재료 |
| 할인 행사 | 판매가·할인·품절(`SaleEventReader` 한 입구) |
| 주문·환불 | 주문 때 재고 차감, 취소·환불 때 복구 → 품절·판매 중 자동 전환 |
| 할인 행사·관리자 분석 | 상품 클릭 수(메인 "지금 뜨는 할인", 할인 후보 분석 입력) |
| 후기 | 레시피 팁 요약(`tip_summary`) 저장 |
| AI 상담 | 추천 후보 레시피, 장볼 재료 상품·밀키트 |

## 5. 기술 포인트
- **검색 기록은 첫 페이지만**: 검색어가 있고 필터 없는 첫 페이지일 때만 기록합니다. 0건 검색어는 따로 남겨 재료 사전 보강 근거로 씁니다.
- **인기 검색어**: Redis ZSET에 날마다 점수를 올리고 7일을 합칩니다. 같은 회원·검색어는 하루 한 번, 2번 이상 검색된 것만, 결과는 5분 캐시합니다. Redis 장애면 빈 목록입니다.
- **클릭 어뷰징 거르기**: 상품 클릭은 할인 분석 입력이라 로그인 회원은 10분에 한 번, 비로그인은 상품별 1분 30건까지만 저장합니다.
- **판매 중지는 삭제 대신 상태**: 주문·장바구니가 `productId`를 참조하므로 행을 지우지 않고 `STOPPED`로 바꿉니다. 원자적 UPDATE가 주문 생성과 같은 행을 잠가, 삭제 직후 진행 중 주문이 판매 중지 상품을 사지 못하게 합니다.
- **상태는 재고가 결정**: 판매 중지가 아니면 재고 0 = `SOLD_OUT`입니다. 요청한 상태가 재고와 어긋나도 재고를 따릅니다.
- **이미지 직접 업로드**: 5분짜리 Presigned PUT URL에 Content-Type·크기를 서명해 넣고, 키는 매번 새 UUID라 CloudFront 캐시를 지울 필요가 없습니다.
- **분류 캐시**: 레시피 분류 값은 캐시하고 등록·수정 때 비웁니다.

## 6. 관련 문서
- 설계: [통합검색](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/search.md) · [레시피](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/recipe.md) · [상품](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/architecture/domains/product.md)
- 평가: [레시피 벡터 폴백 평가](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/testing/recipe-vector-fallback-evaluation.md)
- 데이터: [ERD](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/database/erd.md) · [데이터 사전](https://github.com/sparta-final-4/take-care-of-my-fridge/blob/dev/docs/database/data-dictionary.md)
