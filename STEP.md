# Step 08

이 단계에서는 실제 Play Console 상품을 조회하고 구매 요청까지 연결해 봅니다.

## 목표

- mock 상품 대신 스토어 상품을 화면에 보여줍니다.
- 상품 유형에 따라 구매 메서드를 나눠서 연결해 봅니다.
- `completePurchase()`까지 이어지는 흐름을 확인합니다.

## 집중해서 볼 파일

- `app/lib/logic/dash_purchases.dart`
- `app/lib/model/purchasable_product.dart`

## 이번 단계에서 중요한 것

- `queryProductDetails()`로 상품 정보를 받아오는 흐름이 핵심이에요.
- 상품 ID는 Play Console에 등록한 값과 정확히 같아야 합니다.
- 소비형은 `buyConsumable`, 비소비형과 구독은 `buyNonConsumable`을 사용해요.
- `pendingCompletePurchase`가 true면 `completePurchase()`를 꼭 호출해야 합니다.

## 해볼 것

- `loadPurchases()` 흐름을 한 번 따라가 보세요.
- `buy()`에서 상품 유형별로 어떻게 분기하는지도 확인해 보세요.
- `_handlePurchase()`에서 구매 완료 처리가 어떻게 들어가는지도 같이 읽어보면 좋습니다.

## 코드 외 세팅

- 상품 활성화 여부 확인
- 조회가 바로 안 되면 Play Console 반영 시간 고려

## 다음 단계

```bash
git checkout codex/step-10
git diff codex/step-08..codex/step-10
```
