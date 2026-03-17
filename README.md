# Android IAP Codelab Teaching Repo

Flutter in-app purchases 코드랩을 Android 강의용으로 재구성한 저장소다.

## Branch Order

- `codex/step-00`
- `codex/step-03`
- `codex/step-07`
- `codex/step-08`
- `codex/step-10`
- `codex/step-11`
- `codex/complete`

공식 코드랩 step 번호를 그대로 따라간다. `step-03`과 `step-07` 사이에는 Play Console, Firebase 같은 콘솔 작업이 많기 때문에, 브랜치 점프가 커 보여도 의도된 구조다.

## Layout

- `app/`: Flutter 앱
- `dart-backend/`: 구매 검증/동기화용 Dart 서버
- `docs/android_iap_step_lecture.md`: 단계별 강의 스크립트와 세팅 체크리스트

## Teaching Flow

1. `codex/step-00`에서 앱 구조와 모의 구매 흐름을 설명한다.
2. `codex/step-03`에서 `in_app_purchase` 의존성 추가 지점을 설명한다.
3. 콘솔 세팅을 먼저 끝낸다.
   - Play Console 앱/트랙/테스터/상품
   - Firebase 프로젝트/Auth/Firestore
   - Android SHA-1
4. `codex/step-07`에서 `purchaseStream` 구독을 설명한다.
5. `codex/step-08`에서 상품 조회, 구매 요청, `completePurchase()`를 설명한다.
6. `codex/step-10`에서 서버 검증과 `/verifypurchase` 흐름을 설명한다.
7. `codex/step-11`에서 구매 이력 동기화와 Pub/Sub 기반 추적을 설명한다.
8. `codex/complete`에서 마무리 코드를 확인한다.

## Useful Commands

```bash
git checkout codex/step-07
git diff codex/step-03..codex/step-07 -- app/lib/main.dart
git diff codex/step-07..codex/step-08 -- app/lib/logic/dash_purchases.dart
git diff codex/step-08..codex/step-10 -- dart-backend/bin/server.dart
git diff codex/step-10..codex/step-11 -- dart-backend/lib/google_play_purchase_handler.dart
```

브랜치 간 diff를 같이 보여주면 "이번 단계에서 어디를 왜 작성하는지" 설명하기 쉽다.
