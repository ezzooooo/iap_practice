# Step Complete

이 브랜치는 최종 확인용 브랜치다.

## 목표

- 앱과 서버의 최종 구조를 한 번에 확인한다.
- 앞 단계에서 추가한 기능이 전체적으로 어떻게 연결되는지 정리한다.

## 집중해서 볼 파일

- `app/lib/logic/dash_purchases.dart`
- `app/lib/main.dart`
- `dart-backend/bin/server.dart`
- `dart-backend/lib/google_play_purchase_handler.dart`
- `dart-backend/test/firebase_backend_dart_test.dart`

## 이번 단계에서 중요한 것

- 앱은 상품 조회, 구매 요청, 구매 완료 처리까지 담당한다.
- 서버는 구매 검증과 구매 이력 동기화를 담당한다.
- 테스트 코드가 최소한의 회귀 방지 역할을 한다.

## 해볼 것

- `flutter test`
- `dart test`
- 최종 브랜치를 기준으로 전체 구조를 다시 설명해 본다.

## 이전 브랜치와 비교

```bash
git diff codex/step-11..codex/complete
```
