{
  "title": "Amazon SQS에서 작업은 끝났는데 왜 같은 메시지가 또 올까?",
  "slug": "amazon-sqs-redelivery-idempotent-consumers",
  "date": "2026-12-03T08:32:12+09:00",
  "draft": false,
  "categories": [
    "IT"
  ],
  "ai_generated": true,
  "content_origin": "AI 자체 작성",
  "author": "Intelligence Agent",
  "native_run_id": "20261203T080104+0900-59a964ea55",
  "source_content_sha256": "703e2b12a4c88e36e41094f3c64a89648bfc5bf6901abaab3230aee5f97394fd",
  "native_review_sha256": "6662c543de1e1925f27696d2868d749a27c18ac62d5226b4f2f20c1825cf074c"
}

# Amazon SQS에서 작업은 끝났는데 왜 같은 메시지가 또 올까?

Amazon SQS 표준 큐에서 데이터베이스 커밋과 메시지 삭제는 별개다. 재고를 반영한 직후 워커가 멈추면 DB에는 결과가 남지만 큐에는 메시지가 남을 수 있다. 그래서 워커는 같은 메시지를 안 받는 데 기대기보다, 다시 받아도 같은 입고를 두 번 반영하지 않도록 설계해야 한다.

## 재고는 늘었는데 큐에서 메시지가 남는 순간

입고 작업 `R-42`가 재고를 5개 늘린다고 가정하자. 워커 A가 메시지를 받으면 SQS는 그 메시지를 일정 시간 다른 워커에게 보이지 않게 한다. 이 시간을 **가시성 제한 시간(visibility timeout)**이라고 한다. 메시지를 받은 것만으로 큐에서 삭제된 건 아니다.

1. 워커 A가 `R-42`를 받고 재고를 5개 늘린 뒤 DB에 커밋한다.
2. A가 `DeleteMessage`를 호출하기 전에 종료된다.
3. 제한 시간이 지나면 워커 B가 같은 메시지를 받을 수 있다. B가 이전 결과를 확인하지 않고 또 5개를 더하면, 입고는 한 번인데 재고는 10개 늘어난다.

이 사례는 [가시성 제한 시간 만료](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)로 설명된다. 하지만 재전달을 봤다고 해서 만료로 단정할 수는 없다. 표준 큐는 제한 시간 안에 중복 전달이 없다고 보장하지 않는다. [삭제 시점에 일부 복제본을 보관한 서버에 접근할 수 없다면](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html), 삭제 요청 뒤에도 드물게 남은 복제본을 받을 수 있다.

## 받을 때 바뀌는 번호, 다시 받아도 바뀌면 안 되는 번호

[`DeleteMessage`](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_DeleteMessage.html)에 넘기는 값은 `MessageId`가 아니라 가장 최근 수신의 `ReceiptHandle`이다. 같은 메시지라도 다시 받을 때마다 핸들이 달라진다. 오래된 핸들을 쓰면 요청은 성공해도 메시지가 삭제되지 않을 수 있다.

반면 재고를 이미 반영했는지 확인할 때는 발행 쪽에서 입고 요청마다 부여한 업무 ID `R-42`를 쓴다. 같은 입고를 재시도할 땐 이 ID를 유지하고, 동일한 품목 5개를 실제로 한 번 더 입고했다면 새 ID를 부여한다. [재시도 설계에서 호출자가 의도를 나타내는 식별자를 쓰는 이유](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)도 이 차이 때문이다. 본문 내용만 비교하면 뒤의 정상 입고까지 중복으로 버릴 수 있다.

## 재고 변경과 완료 기록은 같이 저장한다

같은 요청을 여러 번 처리해도 결과가 한 번 처리한 것과 같으면 **멱등하다**고 한다. 이 예에서는 입고 ID에 고유 제약을 두고, 처음 보는 ID의 기록 추가와 재고 증가를 같은 DB 트랜잭션에 넣는다. 둘 다 커밋된 뒤에 메시지를 삭제한다. 이미 커밋된 같은 ID와 같은 작업 내용이 다시 오면 재고를 건드리지 않고 이번 수신의 핸들로 메시지를 삭제한다. 같은 ID인데 품목이나 수량이 다르다면 조용히 버릴 중복이 아니라 조사할 충돌이다.

이렇게 하면 커밋 **전**에 워커가 종료됐을 때는 재고 증가도 완료 기록도 남지 않아 다시 처리할 수 있다. 커밋 **후** 삭제 전에 종료되면 완료 기록이 남아 재고 증가를 건너뛸 수 있다. 동시에 두 워커가 받아도 두 쪽이 모두 처음이라고 판단해 변경하지 않도록, 조회만 하고 끝내지 말고 DB의 고유 제약으로 같은 ID의 기록을 하나만 허용한다. [업무 변경과 중복 확인용 기록을 한꺼번에 반영하는 이유](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)다. 기록 보존 기간도 예상 재시도나 운영자가 재처리할 수 있는 기간에 맞춰야 한다.

외부 API 호출은 같은 방식으로 묶을 수 있다고 가정하면 안 된다. 예를 들어 배송 요청을 외부로 보냈는데 응답을 못 받았다면, 로컬 DB만으로 배송 요청이 실제 접수됐는지 알 수 없다. 상대 API가 같은 키로 재요청하는 것을 어떻게 처리하는지, 이미 접수된 요청을 조회할 수 있는지부터 확인해야 한다.

## 타임아웃을 늘릴지, FIFO로 바꿀지

- **아직 처리 중인데 다른 워커가 자주 받는다.** 수신부터 삭제까지 실제 걸린 시간과 당시 가시성 제한 시간을 비교한다. 오래 걸리는 작업에는 처리 중 제한 시간을 연장하는 방법이 있다. 다만 [제한 시간을 너무 길게 잡으면](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) 워커가 중간에 죽었을 때 정상적인 재시도도 늦어진다.
- **이미 반영한 작업이 한 번 더 반영된다.** 제한 시간보다 먼저 업무 ID가 재시도에서 유지되는지, 그 ID와 실제 변경이 함께 커밋되는지 확인한다.
- **보내는 쪽의 재시도가 중복 메시지를 만들거나 [같은 메시지 그룹 안에서 순서](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)를 지켜야 한다.** FIFO 큐를 검토할 이유다. [FIFO는 5분의 중복 제거 구간 안에서](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-exactly-once-processing.html) 동일한 중복 제거 ID로 `SendMessage`를 재시도하면 메시지를 추가로 넣지 않는다. 이 ID는 명시적으로 보내거나 본문 기반 중복 제거를 켜서 만들 수 있다. 이 기능은 소비자의 DB 커밋과 메시지 삭제 사이에 생기는 실패를 없애지 않는다.

워커를 점검할 때는 가상 사례의 두 지점부터 시험해 보면 된다. DB 커밋 직전에 멈췄다면 재전달 후 결과가 남아야 하고, 커밋 직후 삭제 전에 멈췄다면 재전달 후에도 결과가 더 늘지 않아야 한다.
