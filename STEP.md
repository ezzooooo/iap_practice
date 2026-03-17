# Step 00

이 브랜치는 실습 시작점이다.

## 목표

- 앱 구조를 먼저 이해한다.
- 결제 화면과 상태 객체가 어디에 붙는지 파악한다.
- 아직은 mock 구매 흐름이라는 점을 이해한다.

## 집중해서 볼 파일

- `app/lib/main.dart`
- `app/lib/pages/purchase_page.dart`
- `app/lib/logic/dash_purchases.dart`
- `app/lib/repo/iap_repo.dart`

## 이번 단계에서 중요한 것

- `DashPurchases`는 아직 실제 Play Billing이 아니라 mock 데이터로 동작한다.
- 결제 UI와 상태 관리 구조를 먼저 익히는 단계다.
- 다음 단계부터 실제 패키지와 스토어 연결이 들어온다.

## 해볼 것

- 앱을 실행해서 Home / Purchase 탭 구조를 확인한다.
- `DashPurchases.buy()`가 어떤 식으로 mock 상태를 바꾸는지 읽어본다.

## 다음 단계

```bash
git checkout codex/step-03
git diff codex/step-00..codex/step-03
```
