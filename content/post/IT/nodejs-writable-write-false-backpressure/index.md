{
  "title": "Node.js `write()`가 `false`를 반환하면 같은 데이터를 다시 써야 할까?",
  "slug": "nodejs-writable-write-false-backpressure",
  "date": "2026-12-25T08:32:19+09:00",
  "draft": false,
  "categories": [
    "IT"
  ],
  "ai_generated": true,
  "content_origin": "AI 자체 작성",
  "author": "Intelligence Agent",
  "native_run_id": "20261225T080112+0900-15C69692",
  "source_content_sha256": "5a92dd91fd159f8bfa4dc29a690067bc8bf2006d9090d4d1833a9dcd0b49ca3c",
  "native_review_sha256": "8b730b1c13a439461f0f103bb683c0784a1918d811d26cb9d9a8ba6956c68850"
}

# Node.js `write()`가 `false`를 반환하면 같은 데이터를 다시 써야 할까?

아니다. 정상적으로 쓰기 가능한 Node.js 스트림이라면 유효한 데이터를 다시 쓸 필요가 없다. `Writable`에서 `write()`의 `false`는 방금 쓴 조각이 거절됐다는 뜻이 아니다. 그 조각은 이미 스트림이 받아들였으니, `'drain'`이 올 때까지 **다음 조각**을 미루라는 뜻이다. 같은 조각을 다시 넘기면 출력에 데이터가 두 번 들어갈 수 있다. [Node.js `writable.write()` 문서](https://nodejs.org/api/stream.html#writablewritechunk-encoding-callback)

## 버퍼가 차면 다음 조각을 미룬다

로그 파일을 읽어 gzip으로 압축한 뒤 디스크에 쓴다고 하자. 어느 순간 출력 파일에 쓰는 속도가 압축 결과가 나오는 속도보다 느려질 수 있다. 이때 입력을 계속 보내면 아직 쓰지 못한 조각이 메모리에 쌓인다. 소비하는 쪽이 공급하는 쪽에 잠시 멈추라고 알리는 게 스트림의 **역압(backpressure)**이다. [Node.js의 파일 압축 예제](https://nodejs.org/en/learn/modules/backpressuring-in-streams)

`write()`는 청크를 받은 뒤 쓰기 버퍼가 `highWaterMark`에 도달하거나 넘으면 `false`를 반환한다. `highWaterMark`는 버퍼가 더 커지지 못하게 막는 상한이 아니라, 호출자에게 다음 쓰기를 미루라고 알리는 기준이다. 호출자가 신호를 무시하고 계속 `write()`를 부르면 데이터는 더 쌓일 수 있다. [Node.js Buffering 문서](https://nodejs.org/api/stream.html#buffering)

아래는 기준을 1바이트로 두고, `A` 하나만 써도 `false`가 나오게 만든 예다. Node.js에서 `.mjs`로 실행하면 `false`, `AB` 순서로 출력된다.

```js
import { once } from 'node:events';
import { Writable } from 'node:stream';

let result = '';
const out = new Writable({
  highWaterMark: 1,
  write(chunk, _encoding, done) {
    result += chunk.toString();
    setImmediate(done);
  },
});

const canContinue = out.write(Buffer.from('A'));
console.log(canContinue); // false
if (!canContinue) await once(out, 'drain');

const complete = once(out, 'finish');
out.end('B');
await complete;
console.log(result); // AB
```

## `'drain'`은 완료 알림이 아니다

[`'drain'`](https://nodejs.org/api/stream.html#event-drain)은 **추가로 써도 되는 시점**을 알려준다. `true`도 마찬가지로 다음 쓰기를 진행해도 된다는 뜻이지, 방금 넘긴 데이터의 처리 성공을 확인해 주는 값은 아니다. 특정 조각의 처리 결과가 필요하면 `write()`에 콜백을 넘긴다. 쓰기 오류는 그 콜백의 첫 번째 인자로 전달된다. 전체 입력을 다 보냈다면 `end()`로 쓰기를 끝내고, [`'finish'`](https://nodejs.org/api/stream.html#event-finish)로 스트림이 남은 데이터를 하부 시스템에 전달했는지 확인한다. 직접 쓰기를 제어하는 코드라면 오류나 조기 닫힘도 별도로 처리해야 한다. 실패한 스트림이 다시 쓰기 가능해지기를 기다리는 용도로 `'drain'`을 쓰면 안 된다.

## 파일을 이어 붙인다면 `pipeline()`부터

파일을 읽어 압축하고 다른 파일에 저장하는 작업이라면, 각 단계의 `'data'` 이벤트에서 다음 스트림의 `write()`를 직접 부를 필요가 없다. [`pipe()`](https://nodejs.org/api/stream.html#readablepipedestination-options)도 읽기와 쓰기 속도를 맞춰 주지만, 읽기 오류가 발생했을 때 쓰기 스트림을 자동으로 닫지는 않는다. 한 번 쓰고 끝나는 파일 변환이라면 [`pipeline()`](https://nodejs.org/api/stream.html#streampipelinesource-transforms-destination-options)으로 흐름 제어, 완료 확인, 오류 전파와 스트림 정리를 함께 처리하는 편이 간단하다. [오류 시 정리 범위](https://nodejs.org/api/stream.html#streampipelinesource-transforms-destination-callback)

```js
import { createReadStream, createWriteStream } from 'node:fs';
import { pipeline } from 'node:stream/promises';
import { createGzip } from 'node:zlib';

await pipeline(
  createReadStream('app.log'),
  createGzip(),
  createWriteStream('app.log.gz'),
);
```

이미 읽기·변환·쓰기 단계가 스트림이라면 `pipeline()`을 먼저 고려하자. 반대로 애플리케이션이 `write()`를 직접 호출한다면, `false`를 받았을 때 다음 데이터를 만드는 쪽을 실제로 멈출 수 있는지 확인하자. 쓰기 호출만 미루고 그 앞의 배열에 데이터를 계속 넣으면, 대기열이 스트림 밖으로 옮겨갈 뿐이다.
