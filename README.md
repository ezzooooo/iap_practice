# Android IAP Codelab Repo

Flutter in-app purchases 코드랩을 Android 실습용 브랜치로 정리한 저장소다.

## Branch Order

- `codex/step-00`
- `codex/step-03`
- `codex/step-07`
- `codex/step-08`
- `codex/step-10`
- `codex/step-11`
- `codex/complete`

## How To Use

1. `git checkout codex/step-00`
2. 루트의 `STEP.md`를 읽는다.
3. 안내된 파일을 기준으로 실습을 진행한다.
4. 다음 단계로 넘어갈 때 다음 브랜치로 checkout 한다.

## Layout

- `app/`: Flutter 앱
- `dart-backend/`: 구매 검증/동기화용 Dart 서버
- `STEP.md`: 현재 브랜치에서 집중할 작업 안내

## Diff Examples

```bash
git diff codex/step-03..codex/step-07 -- app/lib/main.dart
git diff codex/step-07..codex/step-08 -- app/lib/logic/dash_purchases.dart
git diff codex/step-08..codex/step-10 -- dart-backend/bin/server.dart
git diff codex/step-10..codex/step-11 -- dart-backend/lib/google_play_purchase_handler.dart
```
