{
  "title": "PostgreSQL에서 LEFT JOIN을 했는데 왜 주문 없는 고객이 사라질까?",
  "slug": "postgresql-left-join-on-vs-where",
  "date": "2026-12-13T08:32:13.950501+09:00",
  "draft": false,
  "categories": [
    "IT"
  ],
  "ai_generated": true,
  "content_origin": "AI 자체 작성",
  "author": "Intelligence Agent",
  "native_run_id": "20261213T080040+0900-871ba995",
  "source_content_sha256": "231c4ccf78e468ecfc6ea7162508b8346612e7e035402c47bbf12a3038a2d17b",
  "native_review_sha256": "962a32251f676589eab3f12bec5e697e3411795211d8303dd77a01e6dfb5ed41"
}

# PostgreSQL에서 LEFT JOIN을 했는데 왜 주문 없는 고객이 사라질까?

결제 주문이 없는 고객도 목록에 남기려면 결제 상태를 주문의 연결 조건으로 삼아야 한다. 즉, `o.status = 'paid'`를 `LEFT JOIN`의 `ON`에 넣는다. `ON`은 어떤 주문을 고객에게 연결할지 정하고, `WHERE`는 연결한 결과에서 어떤 행을 남길지 정한다. `LEFT JOIN`이 고객을 남겨 줘도 뒤의 `WHERE`가 그 행을 다시 걸러낼 수 있다. [PostgreSQL 매뉴얼의 조인 예제](https://www.postgresql.org/docs/18/queries-table-expressions.html#QUERIES-JOIN)에서도 같은 조건을 어디에 두느냐에 따라 결과가 달라진다.

## 주문 없는 고객과 미결제 주문만 있는 고객

모든 고객을 보여 주되 결제 주문이 없으면 `0`을 표시하는 화면을 가정하자. 고객 A는 주문이 없고, B는 `pending` 주문 한 건만 있다. C는 `paid` 주문 두 건과 `pending` 주문 한 건이 있다. `customers.id`는 고객의 기본 키, `orders.id`는 `NULL`이 될 수 없는 주문 기본 키다.

```sql
SELECT c.id, o.id AS order_id
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.id
WHERE o.status = 'paid';
```

`ON`이 고객 ID만 비교하므로 A에게는 오른쪽 열이 모두 `NULL`인 행이 생기고, B에게는 실제 `pending` 주문이 연결된다. `WHERE`에서 A의 `NULL = 'paid'`는 [참도 거짓도 아닌 미정(`NULL`)](https://www.postgresql.org/docs/18/functions-comparison.html)이고, B의 비교 결과는 거짓이다. [`WHERE`는 참인 행만 남기므로](https://www.postgresql.org/docs/18/queries-table-expressions.html#QUERIES-WHERE) 둘 다 사라진다. 남는 건 C의 결제 주문 두 행뿐이다.

## 0건을 표시하려면 연결 조건과 세는 대상을 바꾼다

```sql
SELECT c.id, COUNT(o.id) AS paid_orders
FROM customers AS c
LEFT JOIN orders AS o
  ON o.customer_id = c.id AND o.status = 'paid'
GROUP BY c.id
ORDER BY c.id;
```

이번에는 결제 주문만 연결 대상이다. A와 B는 둘 다 연결할 주문이 없으므로 `LEFT JOIN`이 주문 쪽을 `NULL`로 채운 행을 하나씩 만든다. C에는 결제 주문 두 행이 연결된다. 이때 `COUNT(*)`는 A와 B의 빈 자리도 행 하나로 세어 각각 `1`을 내놓는다. 반면 [`COUNT(o.id)`는 `o.id`가 `NULL`이 아닌 행만 세므로](https://www.postgresql.org/docs/18/functions-aggregate.html) A와 B는 `0`, C는 `2`다.

## `OR o.id IS NULL`로는 왜 부족할까?

첫 쿼리의 `WHERE`에 `OR o.id IS NULL`을 붙이면 A는 돌아오지만 B는 여전히 빠진다. B는 고객 ID로 실제 주문과 연결됐기 때문에 `o.id`에 값이 있다. 결제 상태가 아니어서 그 주문 행이 탈락해도 `WHERE`는 B를 위한 빈 행을 새로 만들지 않는다.

조건을 어디에 둘지는 **결제하지 않은 고객도 화면에 있어야 하는가**부터 정하면 된다. 전체 고객의 결제 주문 건수가 필요하면 결제 상태는 `ON`에, 고객 목록 자체를 줄이는 조건(예: 활성 고객만 표시)은 `WHERE`에 둔다. 결제 주문이 있는 고객만 집계한다면 `INNER JOIN`으로 의도를 드러낼 수 있다. 테스트 데이터에는 주문이 전혀 없는 고객뿐 아니라 미결제 주문만 있는 고객도 넣자. 두 경우를 같이 확인해야 `OR ... IS NULL`로는 놓치는 차이가 보인다.
