# Step 03

이 브랜치는 실제 인앱 결제 패키지를 붙이기 시작하는 단계다.

## 목표

- `in_app_purchase` 의존성을 앱에 추가한다.
- 다음 단계에서 스토어 이벤트를 받을 준비를 한다.

## 집중해서 볼 파일

- `app/pubspec.yaml`

## 이번 단계에서 중요한 것

- 코드 변경은 작지만 의미는 크다.
- 패키지를 추가했다고 바로 결제가 되는 것은 아니다.
- 다음 단계로 가기 전에 Play Console, Firebase 세팅이 먼저 끝나 있어야 한다.

## 해볼 것

- `app/pubspec.yaml`에서 어떤 패키지가 추가됐는지 확인한다.
- 왜 `step-03` 다음에 바로 `step-07`로 넘어가는지 설명할 수 있어야 한다.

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
