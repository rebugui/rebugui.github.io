{
  "title": "TypeScript 설정 객체에서 `satisfies`는 언제 타입 주석보다 나을까?",
  "slug": "typescript-satisfies-vs-type-annotation",
  "date": "2026-12-15T23:32:35.839524+00:00",
  "draft": false,
  "categories": [
    "IT"
  ],
  "ai_generated": true,
  "content_origin": "AI 자체 작성",
  "author": "Intelligence Agent",
  "native_run_id": "20261216T080048+0900-20fe1d84",
  "source_content_sha256": "050e6f223aad9de0d09d5e281d8a3c7015128042f7b5af90f2186bd04e93ae4f",
  "native_review_sha256": "f6f2eff5b72ff3eb337c97f9da518af2cb7c555c04ed242d6269da0df34551dd"
}

# TypeScript 설정 객체에서 `satisfies`는 언제 타입 주석보다 나을까?

설정 객체가 팀에서 정한 규칙을 따르는지 확인하면서, 각 속성에 실제로 어떤 타입이 들어갔는지 활용하고 싶다면 `satisfies`가 알맞다. 예를 들어 공통 규칙이 문자열과 객체를 모두 허용해도, 내가 문자열로 작성한 항목에는 바로 문자열 메서드를 쓸 수 있다. 반대로 처음에는 문자열이지만 나중에 객체로 바꿔 넣을 변수라면, 처음부터 두 타입을 모두 허용하는 타입 주석이 의도를 더 잘 드러낸다.

## 같은 설정인데 왜 문자열 메서드가 막힐까?

개발 환경과 운영 환경의 접속 주소를 한곳에 모은다고 하자. 아래 가상 예제에서 `local`과 `prod`는 필수 키이고, `Endpoint`는 각 키에 넣을 수 있는 값의 타입이다. 주소만 있으면 문자열로, 타임아웃도 명시하려면 객체로 적는다. `satisfies`는 TypeScript 4.9에서 도입됐다.

```ts
type Endpoint = string | { url: string; timeoutMs: number };
type Endpoints = { local: Endpoint; prod: Endpoint };

const annotated: Endpoints = {
  local: "http://localhost:3000",
  prod: { url: "https://example.com", timeoutMs: 2000 },
};

const checked = {
  local: "http://localhost:3000",
  prod: { url: "https://example.com", timeoutMs: 2000 },
} satisfies Endpoints;

annotated.local.trim(); // 타입 오류: local은 Endpoint
checked.local.trim();   // 통과: local은 string
checked.prod.timeoutMs; // 통과: prod는 객체
```

`annotated`에서는 `local`을 읽을 때 선언된 타입인 `Endpoints`를 기준으로 본다. `Endpoint`가 문자열일 수도, 객체일 수도 있으니 `trim()`을 바로 부를 수 없다. `checked`에서는 객체가 `Endpoints`에 대입 가능한지 확인하지만 결과 타입을 `Endpoints`로 바꾸지는 않는다. 그래서 이 예제에서는 `local`이 문자열, `prod`가 객체라는 차이가 남는다. [TypeScript 4.9 릴리스 노트](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html#the-satisfies-operator)의 색상 팔레트도 같은 원리를 보여준다.

## 키 오타는 객체를 만드는 줄에서 잡는다

위 객체를 직접 작성하면서 `prod`를 빼면 필수 키가 없다는 오류가 난다. 두 필수 키를 모두 넣고 `prodd`를 하나 더 적어도, `Endpoints`에 없는 키라서 객체 리터럴 안에서 오류가 난다. 다만 이미 다른 변수에 담긴 객체를 검사할 때도 추가 키가 항상 걸러지는 것은 아니다. 위 예제의 `Endpoints`를 그대로 써서 비교해 보자.

```ts
const fromElsewhere = { local: "/local", prod: "/prod", prodd: "/typo" };
const stillHasExtra = fromElsewhere satisfies Endpoints;
stillHasExtra.prodd; // 통과: 추가 키가 사라지지 않는다
```

이 경우 `fromElsewhere`는 필요한 두 키를 모두 갖고 있고 값 타입도 맞는다. TypeScript는 객체 리터럴을 대상 타입과 직접 비교할 때 추가 속성을 따로 검사하지만, 위처럼 기존 변수를 넘긴 경우에는 그 검사를 적용하지 않는다. 따라서 키 오타를 잡는 것이 목적이라면, 검사식을 나중에 붙이기보다 **설정 객체를 작성하는 위치**에 두는 편이 낫다. [공식 핸드북의 추가 속성 검사 설명](https://www.typescriptlang.org/docs/handbook/2/objects.html#excess-property-checks)도 리터럴과 기존 변수의 차이를 보여준다.

## `true`가 `boolean`으로 넓어지지 않을 때

“결과를 대상 타입으로 바꾸지 않는다”는 말이 “`satisfies`를 붙이기 전과 추론이 항상 똑같다”는 뜻은 아니다. 오른쪽 타입은 왼쪽 표현식을 추론할 때도 힌트가 된다. TypeScript에서는 이를 문맥에 따른 타입 결정(contextual typing)이라고 부른다. 가령 아래의 `defaults.enabled`는 `boolean`이 아니라 값 하나만 허용하는 리터럴 타입 `true`로 남는다.

```ts
type Flag = { enabled: boolean };

const plain = { enabled: true };
plain.enabled = false; // 통과

const defaults = { enabled: true } satisfies Flag;
defaults.enabled = false; // 타입 오류: false를 true에 대입할 수 없음

const mutableFlag: Flag = { enabled: true };
mutableFlag.enabled = false; // 통과
```

`defaults`에 오류가 나는 건 속성이 읽기 전용이어서가 아니다. `enabled`의 타입이 `true`이기 때문이다. [TypeScript 메인테이너의 설명](https://github.com/microsoft/TypeScript/issues/55189)에 따르면 이 예에서는 `Flag`의 `boolean`이 문맥으로 주어질 때 `true`가 `boolean`으로 넓어지지 않는다. 같은 속성에 나중에 `false`도 넣어야 한다면 `mutableFlag`처럼 타입 주석으로 그 범위를 명시하면 된다.

## 코드에 쓴 설정과 외부에서 읽은 설정은 다르다

`as Endpoints`는 타입 단언이다. 컴파일러에게 그 타입으로 값을 취급하라고 말하는 문법이지, 객체가 실제로 필요한 키를 갖췄는지 확인하는 검증기가 아니다. `satisfies Endpoints`는 컴파일러가 알고 있는 타입을 검사하지만, 이것 역시 자바스크립트에 실행 시점 검사를 추가하지 않는다. 설정을 JSON 파일이나 API에서 읽어 온다면 실제로 `local`과 `prod`가 있는지, 각 값이 문자열인지 아니면 필요한 필드를 갖춘 객체인지 입력을 받는 곳에서 검사해야 한다. [공식 핸드북의 타입 단언 설명](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-assertions)도 타입 단언이 실행 시점의 검사나 변환을 만들지 않는다고 설명한다.

설정 코드를 리뷰할 때는 두 곳을 보자. 설정을 처음 만드는 줄에서는 키와 값의 규칙을 확인하고, 설정을 나중에 쓰는 줄에서는 속성별 타입이 필요한지, 다른 타입의 값으로 바꿔 넣을지를 확인한다. 두 번째 질문에 따라 `satisfies`와 타입 주석의 선택이 갈린다.
