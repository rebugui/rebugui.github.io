{
  "title": "pandas에서 `left merge`를 했는데 왜 주문 행이 늘어날까?",
  "slug": "pandas-left-merge-duplicate-rows",
  "date": "2027-01-01T08:32:18+09:00",
  "draft": false,
  "categories": [
    "IT"
  ],
  "ai_generated": true,
  "content_origin": "AI 자체 작성",
  "author": "Intelligence Agent",
  "native_run_id": "20270101T080101+0900-c189be48",
  "source_content_sha256": "7e300b9af1c0be12182e65ebf91dc1bd7da9e83c20b4a21c5d97e29dc77382f0",
  "native_review_sha256": "b0dbfd9d5fec1f78e5db3b29a8bff27ffda1243b3dbea74422eef5007e6d3769"
}

# pandas에서 `left merge`를 했는데 왜 주문 행이 늘어날까?

왼쪽 병합은 상품 목록에서 짝을 못 찾은 주문도 결과에 남기지만, 주문당 한 줄을 보장하지는 않는다. 목록에 같은 상품 코드가 두 번 있으면 주문 한 줄이 그 두 줄과 모두 연결된다. 상품 분류만 붙여 주문당 한 줄을 유지하려면 `validate="many_to_one"`으로 오른쪽 목록의 키가 유일한지 검사하자. 상품 코드가 결측값인 주문은 따로 확인해야 한다. 양쪽에 결측 키가 하나씩만 있어도 pandas는 두 행을 연결한다.

## A07 주문 두 줄이 네 줄로 늘어나는 경우

가상의 주문 네 건에 상품 분류를 붙여 보자. 주문에는 A07이 두 번 나올 수 있지만, 상품 목록은 코드마다 현재 분류가 하나여야 한다고 가정한다.

```python
import pandas as pd

orders = pd.DataFrame({
    "order_id": [1, 2, 3, 4],
    "sku": pd.array(["A07", "A07", None, "B11"], dtype="string"),
    "amount": [100, 200, 300, 400],
})
catalog = pd.DataFrame({
    "sku": pd.array(["A07", "A07", None], dtype="string"),
    "category": ["문구", "행사", "미분류"],
})

joined = orders.merge(catalog, on="sku", how="left")
print(joined["order_id"].value_counts().sort_index().tolist())  # [2, 2, 1, 1]
print(orders["amount"].sum(), joined["amount"].sum())         # 1000 1300
```

A07 주문 두 건은 각각 `문구`와 `행사`에 한 번씩 붙는다. 원본 주문의 금액을 그대로 들고 오므로 두 주문의 금액이 한 번 더 합산된다. [pandas 병합 가이드](https://pandas.pydata.org/docs/user_guide/merging.html#merge-types)에서 설명하는 행 조합이다. 분류 열이 하나 추가됐는지만 보면 놓치기 쉽다. 원본의 주문 번호별로 결과에 몇 줄이 생겼는지 세어 보면 어느 키에서 늘었는지 보인다.

## 상품 목록이 중복이면 병합을 멈춘다

기존 `merge()` 호출에 `validate="many_to_one"`을 추가하면 위 목록은 `MergeError`로 거절된다. 이 옵션은 오른쪽 목록의 키가 유일한지만 검사하므로, 왼쪽 주문에 A07이 여러 번 나오는 건 허용한다. 양쪽을 모두 검사하는 `one_to_one`을 쓰면 정상적인 반복 주문까지 거절된다. [공식 API의 `validate` 설명](https://pandas.pydata.org/docs/reference/api/pandas.merge.html)과 [병합 가이드의 유일성 검사](https://pandas.pydata.org/docs/user_guide/merging.html#merge-key-uniqueness)에서 검사 범위를 확인할 수 있다.

중복이 나오면 첫 줄을 무조건 남기기보다 왜 두 분류가 들어왔는지 확인한다. 가령 한쪽은 행사 당시 분류이고 다른 쪽은 현재 분류라면, 주문 당시의 분류를 원하는 리포트에는 현재 분류 한 건을 붙여서는 안 된다. 어느 시점의 값을 써야 하는지 먼저 정해야 한다.

## 행 수가 맞아도 분류가 틀릴 수 있다

이 예제에서는 원본 목록을 확인해 A07의 현재 분류가 `문구`라고 판정했다고 가정하자. 중복만 해결하고 코드가 비어 있는 `미분류` 행을 남기면, 주문 3번이 그 행에 붙는다. 유일성 검사도 통과하고 결과도 네 줄이다. 일반적인 SQL의 `ON a.sku = b.sku`와 달리 [pandas는 양쪽의 결측 키를 서로 매칭한다](https://pandas.pydata.org/docs/reference/api/pandas.merge.html). 빈 키가 어떤 상품도 뜻하지 않는 목록이라면 오른쪽에서만 결측 키 행을 빼고 병합한다. 그러면 상품 코드 누락 자체를 점검할 수 있도록 주문 3번이 결과에 남는다.

```python
confirmed_catalog = catalog.iloc[[0, 2]]  # 예시에서 확인한 A07 행과 아직 남은 결측 행
lookup = confirmed_catalog.loc[confirmed_catalog["sku"].notna()]
result = orders.merge(
    lookup, on="sku", how="left", validate="many_to_one", indicator=True,
)

no_sku = result["sku"].isna()
unlisted_sku = result["sku"].notna() & result["_merge"].eq("left_only")
print(result.loc[no_sku, "order_id"].tolist())         # [3]
print(result.loc[unlisted_sku, "order_id"].tolist())   # [4]
```

`indicator=True`가 붙여 주는 `_merge`에서 두 주문 모두 `left_only`다. 3번은 주문 쪽 코드가 없고, 4번은 코드 `B11`이 있지만 상품 목록에 없다. 3번은 주문 데이터의 코드 누락 여부를, 4번은 상품 목록의 갱신 여부나 주문 코드의 오타를 확인할 대상이다. 주문별 매출을 내는 배치라면 오른쪽 키 중복은 집계 전에 막고, 이 두 미매칭 건수는 분리해서 기록해 두는 편이 원인을 찾기 쉽다.
