{
  "title": "Flexbox에서 말줄임을 설정했는데 왜 파일명이 안 잘릴까?",
  "slug": "css-flexbox-filename-ellipsis-min-width",
  "date": "2026-12-31T08:33:20+09:00",
  "draft": false,
  "categories": [
    "IT"
  ],
  "ai_generated": true,
  "content_origin": "AI 자체 작성",
  "author": "Intelligence Agent",
  "native_run_id": "20261231T080045+0900-cb002bc0",
  "source_content_sha256": "c1527385cde4a38bce39e42bfab8cc85348a13e86e02e134a58f15f8166ceb3b",
  "native_review_sha256": "c193d1ebb69423e41204a3f2a19b4df9d3c3a1e783f76e4a88b681a6b31bb6c6"
}

# Flexbox에서 말줄임을 설정했는데 왜 파일명이 안 잘릴까?

파일명에 말줄임을 설정했는데도 오른쪽 버튼이 밀려난다면, 파일명을 감싼 flex 아이템의 폭부터 보자. 래퍼가 긴 파일명만큼 넓게 남아 있으면 안쪽 텍스트는 자기 박스를 넘치지 않는다. 이때는 **줄어들어야 하는 flex 아이템**에 `min-width: 0`을 주고, **넘치는 글자를 표시하는 박스**에는 말줄임 설정을 유지하면 된다. 여기서는 가로 쓰기 모드의 한 줄짜리 행을 다룬다.

## 버튼을 빼고 남은 폭은 188px인데

가로 260px짜리 파일 목록 한 행에 폭을 64px로 고정한 열기 버튼과 간격 8px을 둔다고 하자. 파일명 칸에 남는 폭은 `260 - 64 - 8 = 188px`이다. 그런데 파일명 칸에 `flex: 1`을 줘도 실제 폭이 188px이 아닐 수 있다.

가로 방향 flex 행에서 아이템의 `min-width` 기본값은 `auto`다. 아래처럼 래퍼의 `overflow`가 기본값인 `visible`이면 자동 최소 너비는 내용에 영향을 받는다. 안쪽 파일명을 `white-space: nowrap`으로 한 줄에 묶으면 긴 문자열이 그 최소 너비를 키운다. Flexbox가 공간을 배분하면서 칸을 줄이려 해도 최소 너비 제한을 넘어서 줄이지는 않는다. [Flexbox 규격의 자동 최소 크기](https://www.w3.org/TR/2025/CRD-css-flexbox-1-20251014/#min-size-auto)와 [배분 후 최소·최대 크기 적용 절차](https://www.w3.org/TR/2025/CRD-css-flexbox-1-20251014/#resolve-flexible-lengths)가 이 과정을 설명한다.

## 파일명 박스와 파일명 칸은 다른 요소다

아래 예에서 `.row`의 직접 자식인 `.file`과 `.open`이 flex 아이템이다. `.name`은 `.file` 안에서 실제로 글자를 그리는 블록이다. 브라우저에서 `about:blank`를 열고 개발자 도구의 콘솔에 아래 코드를 실행하면 이 구조를 볼 수 있다. 기존 페이지가 아닌 빈 탭에서 실행한다.

```javascript
const row = document.createElement('div');
const file = document.createElement('div');
const nameBox = document.createElement('div');
const openButton = document.createElement('button');
row.className = 'row';
file.className = 'file';
nameBox.className = 'name';
nameBox.textContent = 'year-end-report-attachment-final-revised-2026.pdf';
openButton.className = 'open';
openButton.type = 'button';
openButton.textContent = '열기';
file.append(nameBox);
row.append(file, openButton);

const rules = document.createElement('style');
rules.textContent = `
.row {
  display: flex;
  width: 260px;
  gap: 8px;
}
.file { flex: 1; }
.open { flex: 0 0 64px; min-width: 0; box-sizing: border-box; }
.name {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
`;
document.head.append(rules);
document.body.append(row);
```

이 상태에서는 행 바깥으로 버튼이 밀려도 `.name` 안에서 글자가 넘치지 않을 수 있다. [MDN의 `text-overflow` 설명](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-overflow)대로, 이 속성은 이미 넘친 글자를 어떻게 표시할지 정할 뿐 박스 폭을 줄이지는 않는다. 콘솔에서 아래 한 줄을 실행해 `.file`에 CSS 규칙을 추가해 보자.

```javascript
rules.textContent += '\n.file { min-width: 0; }';
```

`min-width: 0`은 `.file`의 폭을 0으로 고정하지 않는다. [최소 너비](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/min-width)만 낮춰 남은 188px까지 줄어들 수 있게 한다. `.name`도 그 안에서 좁아지므로, 한 줄로 유지된 파일명이 이제는 자기 박스를 넘어 말줄임의 대상이 된다.

## 개발자 도구에서 어느 쪽을 볼까?

먼저 행에 실제 폭 제한이 있는지 확인하고, 다음으로 버튼과 간격을 뺀 폭보다 `.file`이 큰지 본다. `.file`이 여전히 넓다면 `.name`의 말줄임 속성을 더 만지기보다, 직접 flex 아이템에서 `min-width: 0`을 켰다 꺼 보자. 반대로 `.file`의 폭은 맞는데 말줄임이 없다면 `.name`의 `scrollWidth`가 `clientWidth`보다 큰지 확인하자. 글자 때문에 넘친 게 맞다면 `overflow`, `white-space`, `text-overflow`가 글자를 담은 박스에 적용됐는지 본다.

텍스트가 직접 flex 아이템에 들어 있는 구조라면 두 설정을 한 요소에 둘 수 있다. 위처럼 래퍼가 따로 있다면 그 래퍼 전체를 잘라 버릴 필요는 없다. 줄어들 폭은 `.file`에서 정하고, 실제로 잘라 표시할 범위는 `.name`에만 두면 된다.
