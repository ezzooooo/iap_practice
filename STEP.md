# Step 10

이 브랜치는 구매 검증을 서버로 넘기는 단계다.

## 목표

- 앱이 직접 결제를 신뢰하지 않도록 만든다.
- `/verifypurchase` endpoint를 통해 서버 검증을 붙인다.

## 집중해서 볼 파일

- `app/lib/logic/dash_purchases.dart`
- `app/lib/logic/firebase_notifier.dart`
- `app/lib/pages/purchase_page.dart`
- `dart-backend/bin/server.dart`
- `dart-backend/lib/purchase_handler.dart`
- `dart-backend/lib/google_play_purchase_handler.dart`

## 이번 단계에서 중요한 것

- 앱은 구매 토큰을 받는 곳이고, 서버는 진위를 판단하는 곳이다.
- 앱은 `source`, `productId`, `verificationData`, `userId`를 서버에 보낸다.
- 서버는 Google Play Developer API를 호출해 결제를 검증한다.
- 검증 성공 후에만 혜택을 적용해야 한다.

## 해볼 것

- `_verifyPurchase()`가 어디서 호출되는지 확인한다.
- `server.dart`에서 `/verifypurchase` 흐름을 따라가 본다.
- `GooglePlayPurchaseHandler`가 어떤 API를 호출하는지 읽어본다.

## 코드 외 세팅

- Firebase service account JSON 준비
- Google Play API service account JSON 준비
- `androidPackageId`, `serverIp`, `googleCloudProjectId` 설정

## 다음 단계

```bash
git checkout codex/step-11
git diff codex/step-10..codex/step-11
```
