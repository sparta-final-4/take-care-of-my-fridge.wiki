# 🥦 냉장고를 부탁해 (take-care-of-my-fridge) Wiki

> **"냉장고에 남은 재료에서 출발해 레시피 탐색, AI 상담, 부족한 재료 구매까지 한 흐름으로 이어 주는 푸드 커머스 서비스"**

본 공간은 `take-care-of-my-fridge` 프로젝트의 아키텍처, 도메인 비즈니스 로직, 기술적 의사결정, 트러블슈팅 및 협업 규칙을 정리한 개발 위키입니다.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/sparta-final-4/take-care-of-my-fridge/team-commits.svg" alt="팀 커밋 기록">
</p>



---

## 📌 주요 리소스
* **GitHub Repository**: [sparta-final-4/take-care-of-my-fridge](https://github.com/sparta-final-4/take-care-of-my-fridge)
* **Dev 환경 도메인**: `https://dev.imhungry.click`

---

## 🔭 마무리 후 리팩토링 계획

> 프로젝트를 마친 뒤 이어서 손볼 방향입니다. 아직 반영되지 않은 **계획**이에요.

### 1. Jev 도입 검토 &nbsp;`🧪 검토`
**대상** 레시피 매칭, AI 상담 의도 분류<br>
**지금** AI가 상담 의도를 뽑고, 서버 규칙이 그 결과를 다시 보정<br>
**방향** 두 판단을 Jev(타입 질문에 확률로 답하는 판단 모델)로 맡기는 방안을 검토<br>
<sub>[🤖 AI 상담](AI-Chat) · [🔎 검색 · 레시피 · 상품](Search-and-Recipe)</sub>

### 2. 후기 요약 정합성 &nbsp;`🔧 개선`
**지금** 후기를 고치거나 지워도 이미 만든 AI 요약에는 반영되지 않음<br>
**방향** 후기 수정·삭제가 요약에 반영되도록 해결<br>
<sub>[🍳 요리 기록 · 후기](Cooking-Review)</sub>

### 3. 주문 흐름에 배송 단계 추가 &nbsp;`🔧 개선`
**지금** 결제 완료 → 구매 확정(직접 또는 7일 뒤 자동)<br>
**방향** 결제와 구매 확정 사이에 배송 단계를 추가<br>
<sub>[💳 주문 · 결제](Order-Payment)</sub>

### 4. 자체 결제 시스템 도입 &nbsp;`📅 예정`
**지금** PortOne 결제창·빌링키로 결제<br>
**방향** 자체 페이 시스템 도입 예정<br>
<sub>[💳 주문 · 결제](Order-Payment)</sub>

---

> 💡 **탐색 안내**: 각 도메인별 기능 명세, 기술적 의사결정, 트러블슈팅 및 인프라 문서는 **오른쪽 사이드바 메뉴**를 통해 바로 이동하실 수 있습니다.