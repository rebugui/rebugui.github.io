{
  "title": "CSS에서 `top: 0`을 줬는데 왜 `position: sticky`가 안 붙을까?",
  "slug": "css-position-sticky-overflow-scroll-container",
  "date": "2026-12-14T08:32:24.434494+09:00",
  "draft": false,
  "categories": [
    "IT"
  ],
  "ai_generated": true,
  "content_origin": "AI 자체 작성",
  "author": "Intelligence Agent",
  "native_run_id": "20261214T080045+0900-8c753616",
  "source_content_sha256": "845426fe96e0ce3bc65f186952e4450a725e2a9df11b90391db59abb50397392",
  "native_review_sha256": "18fd35d9436b3d5918f2c841f7330356f8a5b8e7fafd00a2f471d1188284216f"
}

# CSS에서 `top: 0`을 줬는데 왜 `position: sticky`가 안 붙을까?

페이지를 내려도 헤더가 따라오지 않는다면 먼저 어느 요소가 스크롤의 기준인지 확인하자. `top: 0`은 무조건 브라우저 화면 맨 위에 붙이라는 뜻이 아니다. `position: sticky`는 가장 가까운 조상 스크롤 컨테이너에서 **내용이 보이는 영역의 위쪽**을 기준으로 삼는다. 가로로 삐져나온 내용을 숨기려고 중간 요소에 `overflow-x: hidden`을 줬다면, 그 요소가 기준이 될 수 있다. 정작 스크롤하는 건 페이지라서 헤더가 목록과 함께 위로 사라지는 것이다. [CSSWG 위치 지정 초안](https://www.w3.org/TR/css-position-3/#sticky-pos) · [MDN `position`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position)

## 어디에 붙는지와 어디까지 따라오는지는 다르다

`sticky` 요소는 일반 배치에서 차지하던 자리를 유지한다. 스크롤로 자기 위쪽이 기준선을 넘어가려 하면 화면에 그려지는 위치가 조정된다. 이때 스크롤 컨테이너에서 내용이 보이는 창을 *스크롤포트*(scrollport)라고 한다. `top: 0`은 그 창의 위쪽에 기준선을 놓는다. `top`과 `bottom`이 둘 다 `auto`라면 세로축에서는 붙지 않는다. [MDN `position`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position)

위치를 조정할 수 있는 범위는 *포함 블록*(containing block), 즉 레이아웃이 정한 경계로 제한된다. 페이지 전체가 스크롤되더라도, 일반적인 블록 레이아웃에서 헤더가 한 섹션에 속한다면 그 섹션 끝을 넘어 다음 섹션까지 따라가지 않는다. `top: 0`이 적용됐는데도 처음부터 안 붙는다면 스크롤포트를, 잘 붙다가 구역 끝에서 풀린다면 포함 블록을 먼저 살펴본다. [CSSWG 위치 지정 초안 §3.4](https://www.w3.org/TR/css-position-3/#sticky-pos)

## 가로만 잘랐는데 세로 고정도 달라진다

페이지가 세로로 스크롤되는 검색 화면을 가정해 보자. 아래에서 `.results`에는 높이 제한이 없고, 목록은 페이지가 스크롤될 만큼 길다.

목록을 감싸는 요소의 클래스는 `results`, 그 안에 들어 있는 제목의 클래스는 `results-title`이다.

```css
.results { overflow-x: hidden; }
.results-title { position: sticky; top: 0; }
```

코드에서는 가로축만 바꿨지만, 브라우저의 계산값은 `overflow-x: hidden`, `overflow-y: auto`다. 한 축이 `hidden`이면 반대 축의 기본값인 `visible`이 `auto`로 바뀐다. `hidden`은 스크롤바를 보여 주지 않아도 스크롤 컨테이너를 만든다. `.results`가 목록 높이만큼 늘어나 내부에 세로로 스크롤할 거리가 없다면, 페이지를 내릴 때 헤더와 그 기준선인 `.results`의 위쪽이 같이 움직인다. 그래서 헤더는 화면 상단에 남지 않는다. [MDN `overflow` 계산값 규칙](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow) · [CSSWG Overflow 초안 §3.1](https://www.w3.org/TR/css-overflow-3/#overflow-properties)

## 페이지에 붙일지, 패널에 붙일지 먼저 정한다

**페이지 스크롤을 따라야 하고 가로 자르기만 필요하다면**, 이 예에서는 `overflow-x: clip`을 쓸 수 있다. 반대 축이 `visible`이면 `.results`가 스크롤 컨테이너가 되지 않는다. 다만 `clip`은 잘린 부분을 스크롤해서 보여 주지 못한다. 내용 중 링크나 입력이 잘릴 수 있다면 키보드로 이동할 때 포커스 위치가 보이는지 확인하고, 필요하면 자르는 범위를 줄인다. 반대 축에 `auto`, `scroll`, `hidden`이 걸려 있으면 `clip`도 `hidden`으로 계산되므로 한 줄만 바꿔서는 해결되지 않을 수 있다. [MDN `overflow`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow)

**목록 안에서만 붙어야 한다면**, `.results` 자체가 세로로 스크롤하게 만든다. 예를 들어 `.results { max-height: 20rem; overflow: auto; }`로 바꾸고 내용이 그 높이를 넘으면, 목록 안을 스크롤할 때 제목이 패널 위쪽에 붙는다. [MDN `overflow`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overflow)

화면 전체에 늘 남겨야 하는 도구 모음이라면 `fixed`가 더 알맞을 수 있다. `fixed`는 보통 뷰포트 기준이고 일반 배치에서 자리를 차지하지 않는다. 조상이 별도의 기준을 만들 수도 있어, 패널 헤더가 안 붙는다는 이유로 `fixed`를 주면 원하는 배치와 달라질 수 있다. [CSSWG 위치 지정 초안](https://www.w3.org/TR/css-position-3/#sticky-pos)

개발자 도구에서는 헤더의 `top`·`bottom` 계산값을 확인한 뒤, 조상을 하나씩 올라가며 `overflow-x`와 `overflow-y`를 함께 본다. 페이지와 패널을 각각 스크롤해 어느 쪽에서 헤더가 반응하는지 확인한다. 의도한 곳과 기준이 다르면 `top`을 더 조정하기보다 어느 요소가 스크롤을 맡아야 하는지부터 고친다.
