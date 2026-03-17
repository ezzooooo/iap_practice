# Step 07

이 브랜치는 구매 이벤트를 수신하는 구조를 만드는 단계다.

## 목표

- `purchaseStream`을 구독한다.
- 구매 결과를 비동기로 받는 구조를 이해한다.

## 집중해서 볼 파일

- `app/lib/main.dart`
- `app/lib/logic/dash_purchases.dart`
- `app/test/widget_test.dart`

## 이번 단계에서 중요한 것

- 결제에서는 버튼 클릭보다 stream 수신이 더 중요하다.
- `purchaseStream.listen(...)`은 생성자에서 열고 `dispose`에서 닫는다.
- `onDone`, `onError` 처리를 넣어 두는 패턴을 익힌다.

## 해볼 것

- `DashPurchases` 생성자에서 stream 구독이 어떻게 열리는지 확인한다.
- `dispose`에서 정리하는 이유를 설명할 수 있어야 한다.

## 코드 외 세팅

- 테스트 계정이 로그인된 실제 Android 단말 준비
- Play Store 앱 상태 확인

## 다음 단계

```bash
git checkout codex/step-08
git diff codex/step-07..codex/step-08 -- app/lib/logic/dash_purchases.dart
```
