# Step 00

이 브랜치는 실습을 시작할 때 보는 출발점이에요.

## 목표

- 앱 구조를 먼저 가볍게 훑어봅니다.
- 결제 화면과 상태 객체가 어디에 붙는지 파악해 봅니다.
- 아직은 mock 구매 흐름이라는 점도 함께 이해해 둡니다.

## 집중해서 볼 파일

- `app/lib/main.dart`
- `app/lib/pages/purchase_page.dart`
- `app/lib/logic/dash_purchases.dart`
- `app/lib/repo/iap_repo.dart`

## 이번 단계에서 중요한 것

- `DashPurchases`는 아직 실제 Play Billing이 아니라 mock 데이터로 동작해요.
- 이 단계에서는 결제 UI와 상태 관리 구조를 먼저 익히는 쪽에 집중하면 됩니다.
- 실제 패키지와 스토어 연결은 다음 단계부터 들어옵니다.

## 해볼 것

- 앱을 실행해서 Home / Purchase 탭 구성을 먼저 확인해 보세요.
- `DashPurchases.buy()`가 어떤 식으로 mock 상태를 바꾸는지도 읽어보면 좋습니다.

## 다음 단계

```bash
git checkout codex/step-03
git diff codex/step-00..codex/step-03
```
