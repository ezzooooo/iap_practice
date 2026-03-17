# Step 10

이 단계에서는 구매 검증을 서버 쪽으로 넘기는 흐름을 붙여 봅니다.

## 목표

- 앱이 직접 결제 결과를 믿지 않도록 구조를 바꿔 봅니다.
- `/verifypurchase` endpoint를 통해 서버 검증을 연결해 봅니다.

## 집중해서 볼 파일

- `app/lib/logic/dash_purchases.dart`
- `app/lib/logic/firebase_notifier.dart`
- `app/lib/pages/purchase_page.dart`
- `dart-backend/bin/server.dart`
- `dart-backend/lib/purchase_handler.dart`
- `dart-backend/lib/google_play_purchase_handler.dart`

## 이번 단계에서 중요한 것

- 앱은 구매 토큰을 받는 역할을 하고, 서버는 그 토큰의 진위를 판단하는 역할을 해요.
- 앱은 `source`, `productId`, `verificationData`, `userId`를 서버로 보냅니다.
- 서버는 Google Play Developer API를 호출해서 결제를 검증합니다.
- 검증이 끝난 뒤에만 혜택을 적용하는 흐름이 중요해요.

## 해볼 것

- `_verifyPurchase()`가 어디서 호출되는지 먼저 확인해 보세요.
- `server.dart`에서 `/verifypurchase` 흐름을 차근차근 따라가 보면 좋습니다.
- `GooglePlayPurchaseHandler`가 어떤 API를 호출하는지도 함께 읽어보세요.

## 코드 외 세팅

- Firebase service account JSON 준비
- Google Play API service account JSON 준비
- `androidPackageId`, `serverIp`, `googleCloudProjectId` 설정

## 다음 단계

```bash
git checkout codex/step-11
git diff codex/step-10..codex/step-11
```
