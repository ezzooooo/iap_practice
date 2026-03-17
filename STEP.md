# Step Complete

이 브랜치는 최종 결과를 한 번에 살펴보는 용도예요.

## 목표

- 앱과 서버의 최종 구조를 전체적으로 훑어봅니다.
- 앞 단계에서 넣었던 기능들이 어떻게 이어지는지 정리해 봅니다.

## 집중해서 볼 파일

- `app/lib/logic/dash_purchases.dart`
- `app/lib/main.dart`
- `dart-backend/bin/server.dart`
- `dart-backend/lib/google_play_purchase_handler.dart`
- `dart-backend/test/firebase_backend_dart_test.dart`

## 이번 단계에서 중요한 것

- 앱에서는 상품 조회, 구매 요청, 구매 완료 처리까지 맡고 있어요.
- 서버에서는 구매 검증과 구매 이력 동기화를 맡고 있어요.
- 테스트 코드도 함께 보면서 마지막 상태를 점검해 보면 좋아요.

## 해볼 것

- `flutter test`
- `dart test`
- 이 브랜치를 기준으로 전체 구조를 한 번 다시 설명해 보세요.

## 이전 브랜치와 비교

```bash
git diff codex/step-11..codex/complete
```
