# Android IAP Codelab Repo

Flutter in-app purchases 코드랩을 Android 실습 흐름에 맞게 브랜치별로 정리해 둔 저장소예요.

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
2. 루트의 `STEP.md`를 먼저 읽어보세요.
3. 거기에 적힌 파일과 포인트를 기준으로 실습을 진행하면 됩니다.
4. 다음 단계로 넘어갈 때는 다음 브랜치로 checkout 해서 이어가면 돼요.

## Layout

- `app/`: Flutter 앱이 들어 있는 폴더예요.
- `dart-backend/`: 구매 검증과 동기화를 담당하는 Dart 서버예요.
- `STEP.md`: 현재 브랜치에서 어디를 보면 좋은지 정리한 안내 파일이에요.

## Diff Examples

```bash
git diff codex/step-03..codex/step-07 -- app/lib/main.dart
git diff codex/step-07..codex/step-08 -- app/lib/logic/dash_purchases.dart
git diff codex/step-08..codex/step-10 -- dart-backend/bin/server.dart
git diff codex/step-10..codex/step-11 -- dart-backend/lib/google_play_purchase_handler.dart
```
