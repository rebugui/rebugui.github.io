{
  "title": "asyncio.gather()가 실패했는데 왜 다른 작업은 계속 돌까?",
  "slug": "python-asyncio-gather-vs-taskgroup",
  "date": "2026-12-11T08:31:59.742805+09:00",
  "draft": false,
  "categories": [
    "IT"
  ],
  "ai_generated": true,
  "content_origin": "AI 자체 작성",
  "author": "Intelligence Agent",
  "native_run_id": "20261211T080047+0900-1ca83aef",
  "source_content_sha256": "ced2b9ebd69ee60e6874e1b292e8694a8dcc374ad09119dfabf4e400e9565a55",
  "native_review_sha256": "ff0b0a465af0965ef84ba6cbe603bab54dcde8550d79787f812f7fff71d31633"
}

# asyncio.gather()가 실패했는데 왜 다른 작업은 계속 돌까?

asyncio.gather()의 기본 동작은 첫 예외를 호출자에게 전달하는 것이지, 나머지 작업을 멈추는 것이 아니다. 상품 상세 API에서 재고 조회가 실패해 `await gather(...)`가 예외를 던져도, 이벤트 루프가 계속 돌면 아직 끝나지 않은 가격 조회는 계속 진행할 수 있다. 재고와 가격이 모두 있어야 응답을 만들 수 있다면, Python 3.11부터 제공되는 `asyncio.TaskGroup`으로 두 작업을 같은 종료 경계에 묶는 편이 맞다.

## 첫 오류를 받았다고 다른 조회까지 끝난 건 아니다

[`gather()`의 기본값은 `return_exceptions=False`](https://docs.python.org/3.14/library/asyncio-task.html#asyncio.gather)다. 이때 `await gather(...)`는 나머지 작업의 종료를 기다리지 않고 첫 예외를 전달한다. `gather`가 그 작업들을 취소하는 것도 아니다. 그래서 예외를 받은 뒤 `gather.cancel()`을 붙이는 것도 해결책이 아니다. 첫 예외를 전달해 `gather`가 이미 완료된 상태라면 그 호출로는 남은 작업이 취소되지 않는다. 반대로 **아직 실행 중인 `gather` 자체가 취소되면** 완료되지 않은 입력 작업에 취소가 전파된다. 자식 작업 하나가 취소되는 것과도 다른 경로다.

[`TaskGroup`](https://docs.python.org/3.14/library/asyncio-task.html#asyncio.TaskGroup)은 `tg.create_task()`로 등록한 작업이 `async with`를 벗어나기 전에 모두 끝나도록 기다린다. 이처럼 작업의 수명을 코드 블록에 묶는 것이 구조적 동시성의 핵심이다. 소속 작업 하나가 `CancelledError`가 아닌 예외로 실패하면 아직 끝나지 않은 형제 작업에 취소를 요청하고, 정리가 끝날 때까지 기다린 뒤 실패를 `ExceptionGroup` 또는 `BaseExceptionGroup`으로 전달한다. `KeyboardInterrupt`와 `SystemExit`는 같은 정리 과정을 거치되 원래 예외를 다시 올린다.

## 같은 실패를 두 방식으로 기다려 보면

다음 예시는 가격 작업이 대기 상태에 들어간 뒤에만 재고 작업이 실패하도록 `Event`를 사용한다. 실제 네트워크 요청이나 타이밍에 의존하지 않는다.

```python
import asyncio


async def compare(use_group):
    started = asyncio.Event()
    release = asyncio.Event()

    async def price():
        try:
            started.set()
            await release.wait()
            print("가격 조회 완료")
        finally:
            print("가격 작업 정리")

    async def stock():
        await started.wait()
        raise ValueError("재고 조회 실패")

    if use_group:
        try:
            async with asyncio.TaskGroup() as tg:
                tg.create_task(price())
                tg.create_task(stock())
        except* ValueError:
            print("TaskGroup에서 오류를 받음")
    else:
        price_task = asyncio.create_task(price())
        try:
            await asyncio.gather(price_task, stock())
        except ValueError:
            print("gather에서 오류를 받음")
        release.set()
        await price_task  # 남은 작업을 기다리는 주체는 호출자다.


async def main():
    await compare(False)
    await compare(True)


asyncio.run(main())
```

`gather` 쪽은 **오류 수신 → 가격 조회 완료 → 가격 작업 정리** 순서다. `TaskGroup` 쪽은 **가격 작업 정리 → 오류 수신** 순서이며, 가격 조회 완료는 찍히지 않는다. `except* ValueError`는 묶음 안의 `ValueError`만 처리한다. 가령 정리 중 다른 유형의 오류도 발생했다면, 그 오류는 이 절에서 처리되지 않고 계속 전파된다. ([Python 언어 참조](https://docs.python.org/3.14/reference/compound_stmts.html#except-star), [PEP 654의 미일치 예외 규칙](https://peps.python.org/pep-0654/#unmatched-exceptions))

[취소는 작업을 강제로 끊는 명령이 아니다](https://docs.python.org/3.14/library/asyncio-task.html#task-cancellation). 작업은 다음 취소 가능 시점에 `CancelledError`를 받고, 예제의 `finally`처럼 자원을 정리할 기회를 얻는다. `CancelledError`를 명시적으로 잡았다면 정리 후 보통 다시 올린다. 이 취소가 이미 원격 서버에서 처리된 요청이나 커밋까지 되돌려 주지는 않는다.

## 실패해도 계속할 일은 따로 정한다

배송 예상일 없이도 상품 상세를 보여줄 수 있다면, 그 조회의 일시 실패까지 재고·가격을 포기할 이유는 없다. 서로 독립적인 여러 조회의 성공과 실패를 모두 모아 응답을 조립할 때는 [`gather(return_exceptions=True)`](https://docs.python.org/3.14/library/asyncio-task.html#asyncio.gather)를 쓸 수 있다. 이때 예외는 결과 목록의 값으로 들어오므로 호출자가 각 슬롯을 보고 대체값을 쓸지, 요청 자체를 실패시킬지 정해야 한다.

반면 재고·가격의 실패는 요청을 중단하되 배송 예상일만 생략하려면, `TaskGroup`은 유지하고 배송 작업 안에서 **예상된 일시 실패만** `None` 같은 값으로 바꾼다. 이 위치에서는 어떤 조회가 실패했는지 알고 있어 대체 여부를 결정하기 쉽다. 그룹 바깥에서 예외를 걸러도 이미 취소된 작업을 되살릴 수는 없다. ([PEP 654의 예외 그룹 처리 설명](https://peps.python.org/pep-0654/#handling-exception-groups))

선택 기준은 간단하다. 결과를 따로 써도 된다면 각 결과와 오류를 모은다. 한 결과가 빠지면 나머지 작업도 의미가 없다면, 같은 그룹에 넣고 종료까지 함께 기다린다.
