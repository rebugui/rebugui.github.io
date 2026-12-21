{
  "title": "Python `Decimal`에 왜 `float` 대신 문자열을 넘길까?",
  "slug": "python-decimal-string-vs-float",
  "date": "2026-12-22T08:33:01+09:00",
  "draft": false,
  "categories": [
    "IT"
  ],
  "ai_generated": true,
  "content_origin": "AI 자체 작성",
  "author": "Intelligence Agent",
  "native_run_id": "2026-12-22T080049+0900-eoax25j7",
  "source_content_sha256": "7c01494a46f3e118c1ec9775e264c93d900227d78540ccf9e4468f135bed3d15",
  "native_review_sha256": "a953a95982357d0e26b44bc6d855431b0e77f301f710fdba32def1d65098cbf0"
}

# Python `Decimal`에 왜 `float` 대신 문자열을 넘길까?

청구 금액 2.675를 소수 둘째 자리로 반올림했는데 2.68 대신 2.67이 나왔다면, 먼저 `Decimal`에 어떤 값이 들어갔는지 보자. `Decimal('2.675')`는 문자열에 적힌 십진값을 읽는다. `Decimal(2.675)`는 Python이 이미 `float`로 만든 값을 십진수로 옮긴다. 이 예에서 `float` 값은 `2.675`보다 조금 작다. 반올림 규칙은 같아도 한쪽은 딱 중간이고, 다른 쪽은 중간에 못 미친다. [Python `Decimal` 생성자 문서](https://docs.python.org/3.14/library/decimal.html#decimal.Decimal)

## `2.675`라고 출력돼도 같은 값은 아니다

대부분의 Python 환경에서 `float`는 이진 소수로 수를 저장한다. `0.625`처럼 정확히 들어가는 십진 소수도 있지만, `0.1`처럼 이진법으로 쓰면 끝없이 반복되는 수는 가까운 값으로 저장한다. Python은 그 값을 출력할 때 짧게 보여 줄 수 있으므로, 화면에서 `2.675`를 봤다고 해서 정확히 그 수가 저장됐다고 볼 수 없다. [Python 부동소수점 튜토리얼](https://docs.python.org/3.14/tutorial/floatingpoint.html)

```python
from decimal import Decimal, ROUND_HALF_UP

x = 2.675
cent = Decimal('0.01')

print(Decimal(x))  # 2.67499999999999982236431605997495353221893310546875
print(Decimal(x).quantize(cent, rounding=ROUND_HALF_UP))        # 2.67
print(Decimal('2.675').quantize(cent, rounding=ROUND_HALF_UP))  # 2.68
```

간단한 예에서는 `Decimal(str(x))`도 `Decimal('2.675')`처럼 보인다. 하지만 이때 읽는 것은 처음 입력된 문자열이 아니라 `float`를 다시 표시한 문자열이다. 가령 `str(0.1 + 0.2)`가 `0.30000000000000004`라면, `Decimal`은 그 문자열을 그대로 읽는다. 이미 일어난 `float` 연산을 거꾸로 돌려 주지는 않는다.

## 정확한 값을 넣어도 합계는 달라질 수 있다

`quantize(Decimal('0.01'), ...)`는 결과를 소수 둘째 자리까지 맞춘다. 자릿수와 동점 처리 규칙은 별개다. 예를 들어 정확한 `2.665`는 `2.66`과 `2.67`의 중간이다. `ROUND_HALF_UP`이면 0에서 멀어지는 쪽인 `2.67`, `ROUND_HALF_EVEN`이면 마지막 자리가 짝수인 `2.66`을 고른다. 반올림 인자를 생략하면 컨텍스트의 규칙을 따르므로, 업무 규칙이 정해져 있다면 인자로 드러내는 편이 읽기 쉽다. [Python `quantize()` 문서](https://docs.python.org/3.14/library/decimal.html#decimal.Decimal.quantize)

이제 항목 두 줄이 각각 `0.015`이고 둘째 자리에서 `ROUND_HALF_UP`으로 맞추는 정산을 가정해 보자. **항목마다 먼저** 반올림하면 `0.02 + 0.02 = 0.04`다. **합계를 먼저** 내면 `0.030`을 반올림해 `0.03`이 된다. 이번에는 `float`를 전혀 쓰지 않았는데도 1센트 차이가 난다. 어느 결과가 맞는지는 청구서에서 항목별 확정 금액을 더하는지, 반올림 전 금액의 합계를 한 번만 확정하는지에 달려 있다.

## JSON이라면 숫자를 읽는 곳부터 확인한다

JSON 원문에 `{"amount": 2.675}`가 있고 직접 파싱할 수 있다면, `json.loads(raw, parse_float=Decimal)`로 읽을 수 있다. 기본 디코더는 이 토큰을 `float`로 변환하지만, `parse_float`를 지정하면 `Decimal` 생성자가 숫자 토큰의 문자열을 직접 받는다. 이 옵션은 `amount` 한 필드에만 적용되지 않는다. 소수점이나 지수가 있는 숫자 토큰 전체에 적용되고, `2`처럼 정수인 토큰의 처리는 별도다. [Python `json.loads()` 문서](https://docs.python.org/3.14/library/json.html#json.loads)

이미 `float`로 변환된 객체만 건네받는다면, 뒤에서 형을 바꾸기 전에 원문을 읽는 쪽을 확인하자. 입력 계약을 바꿀 수 있다면 금액을 십진 문자열로 받는 것도 방법이다. 테스트에는 처음 들어온 값이 그대로 보존되는지, 정확히 중간인 값은 어느 쪽으로 가는지, 여러 항목은 어디서 반올림하는지를 각각 남겨 두면 다음 1센트 차이를 찾기가 쉽다.
