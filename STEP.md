# Step 03

이 단계에서는 실제 인앱 결제 패키지를 앱에 붙이기 시작합니다.

## 목표

- `in_app_purchase` 의존성을 앱에 추가해 봅니다.
- 다음 단계에서 스토어 이벤트를 받을 준비를 해 둡니다.

## 집중해서 볼 파일

- `app/pubspec.yaml`

## 이번 단계에서 중요한 것

- 코드 변경은 많지 않지만 의미는 꽤 큽니다.
- 패키지를 추가했다고 바로 결제가 동작하는 것은 아니에요.
- 다음 단계로 가기 전에 Play Console, Firebase 세팅이 먼저 끝나 있어야 합니다.

## 해볼 것

- `app/pubspec.yaml`에서 어떤 패키지가 추가됐는지 확인해 보세요.
- 왜 `step-03` 다음에 바로 `step-07`로 넘어가는지도 같이 이해해 두면 좋습니다.

## 코드 외 세팅

- Google Play Console 앱 생성
- release keystore 준비
- 테스트 트랙 업로드
- 테스트 계정 등록
- 상품 3개 생성
- Firebase 프로젝트 생성
- Android SHA-1 등록

## 다음 단계

```bash
git checkout codex/step-07
git diff codex/step-03..codex/step-07
```
