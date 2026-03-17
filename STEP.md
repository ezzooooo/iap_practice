# Step 11

이 단계에서는 구매 이력과 구독 상태를 계속 동기화하는 흐름을 살펴봅니다.

## 목표

- 서버에서 구매 이력을 최신 상태로 유지해 봅니다.
- 앱이 서버의 구매 이력을 다시 읽어서 UI 상태를 복원하도록 연결해 봅니다.

## 집중해서 볼 파일

- `app/lib/main.dart`
- `app/lib/logic/dash_purchases.dart`
- `dart-backend/bin/server.dart`
- `dart-backend/lib/google_play_purchase_handler.dart`
- `dart-backend/lib/app_store_purchase_handler.dart`

## 이번 단계에서 중요한 것

- 앱이 꺼져 있어도 구독 갱신이나 만료는 계속 일어납니다.
- 그래서 서버가 스토어 이벤트를 받아서 DB를 갱신해 주어야 해요.
- 앱은 `IAPRepo`를 통해 서버에 저장된 구매 상태를 다시 읽어옵니다.
- Google Play 쪽은 Pub/Sub 메시지를 받아 처리하는 흐름으로 되어 있어요.

## 해볼 것

- `DashPurchases`가 `IAPRepo`와 어떻게 연결되는지 먼저 확인해 보세요.
- `GooglePlayPurchaseHandler`의 Pub/Sub polling 흐름도 같이 읽어보면 좋습니다.
- 서버 갱신 결과가 앱 상태에 어떻게 반영되는지도 끝까지 따라가 보세요.

## 코드 외 세팅

- Google Cloud Pub/Sub topic 생성
- Play Console monetization 설정에서 topic 연결
- Pub/Sub 게시 권한 부여

## 다음 단계

```bash
git checkout codex/complete
git diff codex/step-11..codex/complete
```
