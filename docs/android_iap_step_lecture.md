# Android IAP Step Lecture Guide

이 문서는 브랜치 기준으로 강의를 진행할 수 있도록 정리한 운영 문서다.

## 진행 순서

1. `codex/step-00`
2. `codex/step-03`
3. 콘솔 세팅
4. `codex/step-07`
5. `codex/step-08`
6. `codex/step-10`
7. `codex/step-11`
8. `codex/complete`

## Step 00

### 목적

- 앱 구조를 먼저 이해시킨다.
- 결제 전용 화면, 상태 객체, 구매 이력 저장소가 어디에 붙는지 보여준다.
- 아직은 "모의 구매" 상태라는 점을 명확히 설명한다.

### 핵심 파일

- `app/lib/main.dart`
- `app/lib/logic/dash_purchases.dart`
- `app/lib/pages/purchase_page.dart`
- `app/lib/repo/iap_repo.dart`

### 수강생에게 설명할 포인트

- 결제 도메인 모델이 먼저 있고, 실제 스토어 연결은 나중에 붙는다.
- `DashPurchases`는 현재 mock 데이터와 fake 구매 흐름만 가진다.
- `PurchasePage`는 UI, `DashPurchases`는 결제 상태, `IAPRepo`는 과거 구매 조회 역할을 가진다.

### 직접 작성할 코드

- 이 단계는 거의 작성보다 구조 파악이 목적이다.
- `DashPurchases.buy()`가 현재는 mock 구현이라는 점만 분명히 짚는다.
- 다음 단계에서 어떤 의존성과 스트림이 들어올지 예고한다.

### 스크립트

“먼저 앱 구조를 보겠습니다. 지금은 실제 결제창을 띄우지 않고, 구매 상태가 `pending -> purchased -> purchasable`로 바뀌는 모의 흐름만 들어 있습니다. 이 단계에서는 수강생이 결제 UI와 상태 관리 책임이 어디에 있는지 이해하는 것이 중요합니다.”

### 코드 외 세팅

- Flutter SDK 설치
- Android Studio / emulator 준비
- Google Play Console, Firebase 계정은 아직 설명만 하고 실제 입력은 다음 단계에서 진행

## Step 03

### 목적

- 앱에 `in_app_purchase` 플러그인을 붙이는 출발점을 만든다.
- 아직 로직은 거의 안 바뀌지만, 이후 단계의 기반 의존성이 이 시점에 들어온다.

### 핵심 파일

- `app/pubspec.yaml`

### 수강생에게 설명할 포인트

- 인앱 결제는 Flutter 코드만 추가한다고 끝나지 않는다.
- 패키지를 추가해도 Play Console 상품이 없으면 상품 조회는 비어 있게 된다.

### 직접 작성할 코드

- `app/pubspec.yaml`에 `in_app_purchase` 의존성을 추가한다.
- 테스트 코드에서 필요한 경우 `in_app_purchase_platform_interface` dev dependency도 같이 설명한다.

### 스크립트

“이 단계는 코드 양이 적지만 중요합니다. `in_app_purchase`를 앱에 연결하는 순간부터 실제 스토어 메타데이터를 받아올 준비가 됩니다. 다만 이 상태로는 아직 조회할 상품이 없기 때문에, 다음으로 콘솔 세팅을 먼저 끝내야 합니다.”

### 코드 외 세팅

- Google Play Console 앱 생성
- release keystore 생성
- `flutter build appbundle` 가능 상태로 서명 설정
- 비공개 또는 내부 테스트 트랙에 AAB 업로드
- 내부 테스트 테스터 등록
- 라이선스 테스터 등록
- 상품 3개 생성
  - `dash_consumable_2k`
  - `dash_upgrade_3d`
  - `dash_subscription_doubler`

## Step 03 -> Step 07 사이의 콘솔 작업

### Play Console

- 앱 생성
- 테스트 트랙 활성화
- 테스트 계정 등록
- 인앱 상품/구독 활성화

### Firebase

- Firebase 프로젝트 생성
- Authentication에서 Google 로그인 활성화
- Firestore 생성
- `flutterfire configure`
- Android 앱 등록
- debug SHA-1 등록

### 강조 멘트

“이 구간은 코드보다 콘솔이 더 중요합니다. 여기 세팅이 안 끝나면 `queryProductDetails()`가 비어 있거나, 로그인/검증 흐름이 줄줄이 막힙니다.”

## Step 07

### 목적

- 결제 이벤트 수신 구조를 만든다.
- `purchaseStream`을 앱 수명주기 안에서 어떻게 관리하는지 설명한다.

### 핵심 파일

- `app/lib/main.dart`
- `app/lib/logic/dash_purchases.dart`
- `app/test/widget_test.dart`

### 수강생에게 설명할 포인트

- 결제는 버튼 클릭이 아니라 stream 수신이 본체다.
- 앱은 실행 중 언제든 결제 결과를 다시 받을 수 있다.
- `purchaseStream.listen(...)`을 생성자에서 열고, `dispose`에서 닫는 패턴이 중요하다.

### 직접 작성할 코드

- `DashPurchases`에 `purchaseStream` 구독 필드를 추가한다.
- 생성자에서 `iapConnection.purchaseStream.listen(...)`을 연결한다.
- `onDone`, `onError`, `dispose` 처리 코드를 추가한다.
- 필요하면 `main.dart`에서 provider 생성부가 바뀌는 지점도 같이 설명한다.

### 스크립트

“실제 결제 기능에서 가장 중요한 것은 구매 버튼이 아니라 `purchaseStream`입니다. 사용자가 결제를 완료하면 결과가 비동기로 들어오고, 앱은 이 스트림을 계속 듣고 있어야 합니다. 그래서 이 단계에서 먼저 스트림 구독 구조를 잡습니다.”

### 코드 외 세팅

- Android 에뮬레이터보다는 실제 테스트 계정이 로그인된 단말 권장
- Play Store 앱 최신 상태 확인
- 테스트용 계정이 Play Store에 로그인되어 있는지 확인

## Step 08

### 목적

- mock 상품 대신 실제 Play Console 상품을 조회한다.
- 소비형/비소비형/구독 구매 호출 차이를 설명한다.
- `completePurchase()`의 중요성을 설명한다.

### 핵심 파일

- `app/lib/logic/dash_purchases.dart`
- `app/lib/model/purchasable_product.dart`
- `app/lib/pages/purchase_page.dart`

### 수강생에게 설명할 포인트

- `queryProductDetails()`로 스토어에서 상품 메타데이터를 가져온다.
- 상품 ID는 코드와 Play Console이 정확히 일치해야 한다.
- 소비형은 `buyConsumable`, 비소비형/구독은 `buyNonConsumable`을 쓴다.
- `pendingCompletePurchase`가 true면 `completePurchase()`를 호출해야 한다.

### 직접 작성할 코드

- `PurchasableProduct`를 `ProductDetails` 기반 모델로 바꾼다.
- `loadPurchases()`를 만들어 스토어 사용 가능 여부와 상품 조회를 구현한다.
- `buy()`에서 상품 유형별 구매 메서드를 분기한다.
- `_handlePurchase()`에서 `PurchaseStatus.purchased` 처리와 `completePurchase()`를 추가한다.

### 스크립트

“이 단계부터 진짜 결제 화면이 됩니다. 더 이상 앱 내부의 더미 상품을 쓰지 않고, Play Console에 등록한 상품을 직접 조회합니다. 그리고 구매가 끝난 뒤에는 반드시 `completePurchase()`를 호출해야 한다는 점을 같이 강조하겠습니다.”

### 코드 외 세팅

- Play Console 상품 활성화 확인
- 상품이 조회되지 않으면 propagation time 고려
- 앱 패키지명과 Play Console 앱이 같은지 확인

## Step 10

### 목적

- 앱이 직접 구매를 신뢰하지 않고 서버 검증을 거치게 만든다.
- Flutter 앱, Dart 백엔드, Google Play Developer API의 연결점을 설명한다.

### 핵심 파일

- `app/lib/logic/dash_purchases.dart`
- `app/lib/logic/firebase_notifier.dart`
- `app/lib/pages/purchase_page.dart`
- `dart-backend/bin/server.dart`
- `dart-backend/lib/google_play_purchase_handler.dart`
- `dart-backend/lib/purchase_handler.dart`
- `dart-backend/lib/products.dart`

### 수강생에게 설명할 포인트

- 앱은 토큰을 받는 곳이고, 검증은 서버가 한다.
- 앱은 `/verifypurchase`로 `source`, `productId`, `verificationData`, `userId`를 보낸다.
- 서버는 Google Play Developer API를 호출해 토큰 진위를 확인한다.
- 검증 성공 후에만 로컬 혜택을 반영해야 한다.

### 직접 작성할 코드

- 앱 쪽 `DashPurchases`에 `_verifyPurchase()` HTTP 호출을 추가한다.
- `FirebaseNotifier`에서 현재 로그인 사용자 접근자를 제공한다.
- `PurchasePage`에서 로그인 여부에 따라 구매 화면 진입을 제어한다.
- 백엔드에 `/verifypurchase` endpoint를 추가한다.
- `PurchaseHandler`, `GooglePlayPurchaseHandler`, `products.dart`를 만들어 검증 구조를 분리한다.

### 스크립트

“실무에서 가장 중요한 보안 포인트는 앱이 결제를 최종 판정하지 않는다는 점입니다. 앱은 영수증 데이터를 서버로 보내고, 서버가 Google Play에 다시 물어본 뒤 유효한 결제일 때만 혜택을 지급합니다.”

### 코드 외 세팅

- Firebase service account JSON 준비
- Google Play Developer API용 service account JSON 준비
- Play Console에서 service account에 권한 부여
- `dart-backend/lib/constants.dart` 값 설정
  - `androidPackageId`
  - `googleCloudProjectId`
- `app/lib/constants.dart`의 `serverIp`를 실제 개발 머신 IP로 변경

## Step 11

### 목적

- 서버가 구매 이력을 지속적으로 동기화하게 만든다.
- 앱 재실행과 무관하게 구독 상태를 최신화하는 구조를 설명한다.

### 핵심 파일

- `app/lib/main.dart`
- `app/lib/logic/dash_purchases.dart`
- `dart-backend/bin/server.dart`
- `dart-backend/lib/google_play_purchase_handler.dart`

### 수강생에게 설명할 포인트

- 앱이 꺼져 있어도 구독 만료/갱신은 계속 발생한다.
- 그래서 백엔드가 RTDN을 받아서 DB를 최신 상태로 유지해야 한다.
- 코드랩은 Pub/Sub 메시지를 polling 해서 처리하는 구조를 보여준다.
- 앱은 `IAPRepo`를 통해 서버에 반영된 구매 이력을 다시 읽는다.

### 직접 작성할 코드

- 앱 쪽 `DashPurchases`에 `IAPRepo` 연동을 추가한다.
- 과거 구매 이력을 바탕으로 구독/업그레이드 상태를 복원하는 로직을 넣는다.
- 서버 쪽 `GooglePlayPurchaseHandler`에 Pub/Sub polling과 ack 처리를 추가한다.
- `server.dart`에서 Pub/Sub client를 생성하고 핸들러에 주입한다.

### 스크립트

“구독은 구매 순간 한 번 처리하고 끝나는 기능이 아닙니다. 갱신, 만료, 취소가 계속 일어나기 때문에 서버가 스토어 이벤트를 따라가야 합니다. 이 단계에서는 Google Play의 실시간 개발자 알림을 Pub/Sub로 받아와 DB를 갱신하는 큰 흐름을 설명하겠습니다.”

### 코드 외 세팅

- Google Cloud Pub/Sub topic 생성
- `google-play-developer-notifications@system.gserviceaccount.com`에 Pub/Sub 게시 권한 부여
- Play Console의 monetization 설정에 topic 연결

## Complete

### 목적

- 최종 동작을 확인한다.
- step-11 대비 마무리된 상태와 테스트를 본다.

### 핵심 파일

- `app/lib/logic/dash_purchases.dart`
- `dart-backend/test/firebase_backend_dart_test.dart`

### 수강생에게 설명할 포인트

- 강의용으로는 `step-11`까지만 가도 충분하다.
- `complete`는 최종 확인용 branch로 사용하면 된다.

## 추천 진행 방식

### 실습 시작 전

- `git checkout codex/step-00`
- 앱 구조 설명

### 실제 구현 설명 시

- `git diff codex/step-03..codex/step-07`
- `git diff codex/step-07..codex/step-08`
- `git diff codex/step-08..codex/step-10`
- `git diff codex/step-10..codex/step-11`

### 데모 순서

1. 상품 조회
2. 소비형 구매
3. 서버 검증 로그
4. 구매 이력 반영
5. 구독/업그레이드 상태 반영

## 흔한 실패 포인트

- 상품 ID 오타
- 테스트 트랙 업로드 누락
- 라이선스 테스터 미등록
- SHA-1 미등록
- `serverIp` 오설정
- `androidPackageId` 오설정
- `completePurchase()` 누락
- Pub/Sub topic 권한 누락
