# Step 08

이 브랜치는 실제 Play Console 상품을 조회하고 구매 요청을 보내는 단계다.

## 목표

- mock 상품 대신 스토어 상품을 보여준다.
- 상품 유형에 따라 구매 메서드를 분기한다.
- `completePurchase()`까지 연결한다.

## 집중해서 볼 파일

- `app/lib/logic/dash_purchases.dart`
- `app/lib/model/purchasable_product.dart`

## 이번 단계에서 중요한 것

- `queryProductDetails()`로 상품 정보를 받아온다.
- 상품 ID는 Play Console과 정확히 일치해야 한다.
- 소비형은 `buyConsumable`, 비소비형과 구독은 `buyNonConsumable`을 사용한다.
- `pendingCompletePurchase`가 true면 `completePurchase()`를 호출해야 한다.

## 해볼 것

- `loadPurchases()` 흐름을 따라가 본다.
- `buy()`에서 상품 유형별로 어떻게 분기하는지 확인한다.
- `_handlePurchase()`에서 구매 완료 처리를 읽어본다.

## 코드 외 세팅

- 상품 활성화 여부 확인
- 조회가 바로 안 되면 Play Console 반영 시간 고려

## 다음 단계

```bash
git checkout codex/step-10
git diff codex/step-08..codex/step-10
```
