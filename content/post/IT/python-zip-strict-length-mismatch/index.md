{
  "title": "Python `zip(strict=True)`는 길이가 다르면 언제 오류를 낼까?",
  "slug": "python-zip-strict-length-mismatch",
  "date": "2027-01-02T08:32:44.788897+09:00",
  "draft": false,
  "categories": [
    "IT"
  ],
  "ai_generated": true,
  "content_origin": "AI 자체 작성",
  "author": "Intelligence Agent",
  "native_run_id": "20270102T080108+0900-81F38EE0",
  "source_content_sha256": "6b093ee443a1a2a93cd15e088cbf6c4875bd10d6602cfa36a89f7154559325eb",
  "native_review_sha256": "1ae1ffd58521048d72aa119893c1ce43298beb6eabea1557ae22c17ef5168de3"
}

# Python `zip(strict=True)`는 길이가 다르면 언제 오류를 낼까?

두 입력의 길이가 달라도 zip을 호출하는 순간에는 길이 불일치 오류가 나지 않습니다. `strict=True`를 켜면 순회 중 한쪽만 먼저 끝났다는 사실을 확인하는 순간 `ValueError`가 납니다. 그전까지 만들어진 짝은 이미 루프에 전달됐기 때문에, 루프 안에서 파일에 썼다면 앞부분은 그대로 남습니다. 길이 검사를 추가하는 일과 불완전한 결과가 밖으로 나가지 않게 하는 일은 별개입니다.

## 주문은 세 건인데 결과는 왜 두 줄일까?

주문 번호와 배송 상태가 같은 순서로 들어온다고 가정해 봅시다. 주문은 세 건인데 상태는 두 건만 도착했습니다.

```python
orders = ["O-101", "O-102", "O-103"]
states = ["배송 중", "배송 완료"]

print(list(zip(orders, states)))
# [('O-101', '배송 중'), ('O-102', '배송 완료')]
```

[`zip()`](https://docs.python.org/3/library/functions.html#zip)은 첫 번째 값끼리, 두 번째 값끼리 묶습니다. 주문 번호를 보고 상태를 찾아오는 기능은 없습니다. 기본 동작은 어느 한쪽에서 다음 값을 얻을 수 없을 때 끝나는 것이어서, 이 코드는 세 번째 주문을 빠뜨린 채 정상 종료합니다. 짧은 쪽까지만 처리하려는 의도라면 맞는 동작이지만, 모든 주문에 상태가 있어야 하는 보고서라면 오류를 놓친 겁니다.

## `strict=True`를 붙여도 앞부분은 먼저 나온다

Python 3.10부터 쓸 수 있는 `strict=True`는 기본 `zip`이 조용히 끝나는 지점에서 길이 불일치를 오류로 바꿉니다. 앞의 가상 데이터를 그대로 써서 한 쌍씩 꺼내 보면 차이가 보입니다.

```python
rows = zip(orders, states, strict=True)
print(next(rows))  # ('O-101', '배송 중')
print(next(rows))  # ('O-102', '배송 완료')
next(rows)        # ValueError
```

`zip`이 돌려주는 것은 결과 전체가 아니라, 요청할 때마다 다음 짝을 만드는 반복자입니다. [PEP 618의 명세](https://peps.python.org/pep-0618/#specification)대로 위 예제의 오류는 세 번째 짝을 꺼내려 할 때 납니다. 미리보기로 첫 줄만 읽고 멈추면 이 오류는 보이지 않습니다. 반대로 두 줄을 파일에 쓴 뒤 세 번째에서 실패하면, 예외가 앞서 쓴 두 줄을 지워주지 않습니다.

## 끝까지 검사한 뒤에 결과를 내놓으려면

입력이 작다면 `rows = list(zip(orders, states, strict=True))`로 먼저 끝까지 읽고, 이 문장이 성공한 뒤에 출력 파일을 여세요. 예제처럼 길이가 다르면 새 목록을 받기 전에 예외가 납니다. 특히 기존 결과 파일을 덮는 작업이라면, 검사가 끝나기 전에 쓰기 모드로 파일을 열지 않는 게 중요합니다.

목록으로 담기 어려운 큰 입력은 임시 파일에 먼저 쓰고, 순회가 정상 종료된 뒤에만 최종 결과로 옮기는 방식을 고려할 수 있습니다. 데이터베이스에 쓴다면 묶어서 롤백할 수 있는 트랜잭션인지 먼저 확인하세요. `strict=True`가 해주는 일은 불일치를 알리는 것까지입니다. 실패한 배치의 결과가 독자에게 보이지 않도록 하는 건 출력 쪽에서 정해야 합니다.

## 빠진 값도 보고서에 남겨야 한다면

예제처럼 마지막 주문의 배송 상태만 비어 있고 그 주문도 보여줘야 한다면, 길이가 다르다고 작업 전체를 실패시킬 필요는 없습니다. [`itertools.zip_longest()`](https://docs.python.org/3/library/itertools.html#itertools.zip_longest)는 가장 긴 입력까지 읽고 짧은 입력이 끝난 뒤의 자리를 `fillvalue`로 채웁니다. 기본 채움값은 `None`입니다. `None`이 원래 데이터에도 들어갈 수 있다면 `missing = object()`로 별도 표식을 만들고 `fillvalue=missing`을 넘겨, 보고서를 만들 때 `state is missing`으로 빠진 자리를 구분할 수 있습니다.

두 입력이 반드시 같은 순서로 정렬돼 있고 하나라도 빠지면 실패해야 할 때 `strict=True`가 맞습니다. 반대로 두 파일의 행 순서를 따로 바꿀 수 있거나 상태가 중간에서 누락될 수 있다면, 길이 검사나 끝자리 채움만으로는 부족합니다. 상태 데이터에 주문 번호를 포함시켜 그 번호로 연결해야 어느 주문의 값이 정말 비었는지 알 수 있습니다.
