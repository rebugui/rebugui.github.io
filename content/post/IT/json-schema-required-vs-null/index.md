{
  "title": "JSON Schema에서 필수 필드인데 왜 `null`이 통과할까?",
  "slug": "json-schema-required-vs-null",
  "date": "2026-12-12T08:32:44+09:00",
  "draft": false,
  "categories": [
    "IT"
  ],
  "ai_generated": true,
  "content_origin": "AI 자체 작성",
  "author": "Intelligence Agent",
  "native_run_id": "20261212T080042+0900-2FD3CED6",
  "source_content_sha256": "7caf7120a5d8b7337228cdbf65f176fd1df2d0275522ef747b836296944e75c1",
  "native_review_sha256": "661bfe59d3fb1483dddd97544558b9ef627555a8e613f6a1eea12780f50144e9"
}

# JSON Schema에서 필수 필드인데 왜 `null`이 통과할까?

JSON Schema에서 필수 키를 검사하는 required는 객체에 키가 있는지만 확인한다. `{"displayName": null}`에는 `displayName` 키가 있으므로 `required`를 통과한다. 이 요청을 최종적으로 받아들일지는 `type` 같은 값 규칙이 결정한다. 이름을 반드시 받고 `null`도 막으려면, 키를 `required`에 넣고 그 값의 `type`을 `"string"`으로 제한해야 한다. [JSON Schema의 객체 검증 규칙](https://json-schema.org/draft/2020-12/json-schema-validation)에서 두 조건을 따로 두는 이유다.

## 같은 요청을 세 가지 스키마에 넣어 보면

가상의 프로필 API에서 `displayName`을 검증해 보자. 아래 스키마는 키를 반드시 보내되 값으로 문자열과 `null`을 모두 받는다. `properties`는 해당 키가 들어왔을 때 적용할 값 규칙을 정하고, `type` 배열은 나열된 타입 중 하나를 허용한다. [객체 가이드](https://json-schema.org/understanding-json-schema/reference/object)와 [`null` 가이드](https://json-schema.org/understanding-json-schema/reference/null)의 구분대로, `{}`에는 검사할 `displayName` 값 자체가 없고 `{"displayName": null}`에는 `null`이라는 값이 있다.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "displayName": { "type": ["string", "null"] }
  },
  "required": ["displayName"]
}
```

원본에서 한 줄씩 바꾸면 어느 조건이 결과를 바꾸는지 보인다.

- **원본 — 키는 필수, `null`은 허용.** `{}`는 키가 없어서 실패한다. `{"displayName": null}`은 통과한다.
- **`required`만 삭제 — 키는 선택, `null`은 허용.** `{}`와 `{"displayName": null}`이 모두 통과한다. 그렇다고 `{"displayName": 42}`까지 통과하는 것은 아니다. 키가 들어온 이상 값 규칙은 그대로 적용된다.
- **원본에서 필드의 `type`만 `"string"`으로 변경 — 키는 필수, `null`은 금지.** `{}`는 키 조건에서, `{"displayName": null}`은 타입 조건에서 실패한다.

`{"displayName": "민지"}`와 `{"displayName": ""}`는 세 경우에 모두 통과한다. 빈 문자열도 문자열이기 때문이다. 빈 이름을 금지하려면 필드 스키마에 [`minLength: 1`](https://json-schema.org/draft/2020-12/json-schema-validation)을 더한다. 공백만으로 된 이름도 막으려면 길이 검사 외에 공백을 어떻게 처리할지 정해야 한다.

## `default`는 빠진 값을 채워 주지 않는다

필드 스키마에 `"default": "이름 없음"`을 넣어도, [JSON Schema의 `default` 규칙](https://json-schema.org/understanding-json-schema/reference/annotations)은 검증 중에 값을 채우지 않는다. 원본처럼 키가 필수라면 `{}`는 여전히 실패한다. 반대로 필수가 아니라면 `{}`가 통과하지만, 그건 키를 빠뜨려도 된다는 뜻이지 검증 결과에 `"이름 없음"`이 들어간다는 뜻은 아니다. 누락된 값이 실제로 채워졌다면, 스키마부터 고치기 전에 검증기에 넘긴 데이터와 애플리케이션의 기본값 처리 시점을 확인하는 편이 빠르다.

## 생성과 수정에서 같은 필드가 다른 뜻을 가질 때

프로필을 만들 때 이름이 꼭 필요하다면 `required`와 `type: "string"`을 함께 쓴다. 반면 다른 설정만 바꾸는 부분 수정 요청에서는 이름을 생략해도 기존 이름을 남겨야 할 수 있다. 이 경우 `required`에서 빼고, 삭제를 허용하지 않는다면 문자열 타입은 그대로 둔다. 이름 지우기를 지원한다면 `null`을 타입에 추가하고, 서버 코드에서도 **키가 없으면 유지, 값이 `null`이면 지우기**로 처리할 수 있다. 이건 가상의 API 계약이다. 스키마가 이름을 직접 지워 주지는 않는다.

API를 설계할 때는 먼저 **안 보내도 되는가**와 **보낸 값이 `null`이어도 되는가**를 따로 결정한다. 그 답에 맞춰 생성·수정 스키마를 고르고, 테스트에서 `{}`, `{"displayName": null}`, `{"displayName": ""}`를 별개 입력으로 확인하면 된다. 부분 수정에서 이름 지우기를 지원한다면, 검증 통과 여부뿐 아니라 두 요청의 저장 결과도 확인한다. `{}`를 보냈을 때는 기존 이름이 남고, `{"displayName": null}`을 보냈을 때는 지워져야 한다.
