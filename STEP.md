# Step 07

이 단계에서는 구매 이벤트를 받아오는 기본 구조를 만들어 봅니다.

## 목표

- `purchaseStream`을 구독해 봅니다.
- 구매 결과를 비동기로 받는 흐름에 익숙해지는 것이 목표예요.

## 집중해서 볼 파일

- `app/lib/main.dart`
- `app/lib/logic/dash_purchases.dart`
- `app/test/widget_test.dart`

## 이번 단계에서 중요한 것

- 결제에서는 버튼 클릭보다 stream 수신 흐름이 더 중요합니다.
- `purchaseStream.listen(...)`은 생성자에서 열고 `dispose`에서 닫는 패턴으로 많이 가져가요.
- `onDone`, `onError` 처리도 같이 넣어 두는 편이 좋습니다.

## 해볼 것

- `DashPurchases` 생성자에서 stream 구독이 어떻게 열리는지 먼저 확인해 보세요.
- `dispose`에서 왜 정리하는지도 같이 설명해 볼 수 있으면 좋습니다.

## 코드 외 세팅

- 테스트 계정이 로그인된 실제 Android 단말 준비
- Play Store 앱 상태 확인

## 다음 단계

```bash
git checkout codex/step-08
git diff codex/step-07..codex/step-08 -- app/lib/logic/dash_purchases.dart
```
