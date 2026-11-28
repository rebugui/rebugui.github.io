{
  "title": "Python에서 오전 1시가 두 번 오면 어느 쪽을 저장해야 할까?",
  "slug": "python-zoneinfo-fold-ambiguous-local-time",
  "date": "2026-11-29T08:32:30+09:00",
  "draft": false,
  "categories": [
    "IT"
  ],
  "ai_generated": true,
  "content_origin": "AI 자체 작성",
  "author": "Intelligence Agent",
  "native_run_id": "20261129T080109+0900-0daa278d",
  "source_content_sha256": "728f39a52a0b4f8c82e029447a1d8659bebe9d5bd63a0c0244b3343cf9844fd5",
  "native_review_sha256": "aedd0655622117d091e7aa74ec551f1d22231d87f46ec38b7e31c31532d3b785"
}

# Python에서 오전 1시가 두 번 오면 어느 쪽을 저장해야 할까?

시계를 뒤로 돌리는 날에는 같은 지역의 오전 1시가 두 번 올 수 있습니다. 예약 폼에 날짜·시각·지역만 들어왔다면 어느 쪽인지 아직 정해지지 않은 겁니다. 두 후보의 UTC 오프셋을 보여 주고 하나를 고르게 하세요. 이미 확정된 일회성 예약이라면 선택된 순간을 UTC로 저장하고, 예약을 현지 시각으로 다시 보여 줄 때 쓸 지역 이름은 따로 보관하는 편이 좋습니다.

## 같은 오전 1시, 실제로는 한 시간 차이

UTC 오프셋은 그 순간의 현지 시계가 UTC보다 얼마나 앞서거나 뒤처지는지 나타냅니다. `-07:00`은 7시간 뒤라는 뜻입니다. 반면 `America/Los_Angeles`는 날짜와 시각에 따라 어느 오프셋을 적용할지 정하는 지역 규칙의 이름입니다. 고정 오프셋 하나로 이미 확정된 순간을 표현할 수는 있지만, 지역 규칙을 대신하게 하면 전환 전후의 차이를 놓칩니다.

[Python의 `zoneinfo` 문서](https://docs.python.org/3/library/zoneinfo.html#using-zoneinfo)는 로스앤젤레스의 2020년 11월 1일을 예로 듭니다. 첫 오전 1시는 `-07:00`이라 UTC 오전 8시이고, 두 번째 오전 1시는 `-08:00`이라 UTC 오전 9시입니다. [PEP 495](https://peps.python.org/pep-0495/#the-fold-attribute)는 이렇게 중복되는 구간에서 `fold=0`을 앞선 순간, `fold=1`을 뒤의 순간으로 정의합니다. `fold`는 서머타임 사용 여부를 나타내는 스위치가 아닙니다. 이 예에서는 한 시간 차이지만 전환 폭이 항상 한 시간인 것도 아닙니다.

```python
from datetime import datetime, timezone
from zoneinfo import ZoneInfo

la = ZoneInfo("America/Los_Angeles")
first = datetime(2020, 11, 1, 1, tzinfo=la, fold=0)
second = first.replace(fold=1)

print(first.astimezone(timezone.utc).isoformat())   # 2020-11-01T08:00:00+00:00
print(second.astimezone(timezone.utc).isoformat())  # 2020-11-01T09:00:00+00:00
print(first == second)  # True
```

마지막 줄 때문에 현지 `datetime`을 그대로 중복 제거에 쓰면 두 예약 시각 중 하나를 잃을 수 있습니다. [Python의 `datetime` 비교 규칙](https://docs.python.org/3/library/datetime.html#datetime.datetime)은 두 객체가 같은 `tzinfo` 객체를 공유하면 `fold`를 무시하고 날짜·시각 필드를 비교합니다. 서로 다른 순간인지 확인하거나 발생 순서대로 정렬하려면 먼저 둘 다 UTC로 변환하세요.

## 예약 폼에서는 가능한 순간을 세면 된다

시계를 앞으로 당기는 날에는 반대로 건너뛴 시각이 생깁니다. [PEP 495](https://peps.python.org/pep-0495/#strict-invalid-time-checking)에 따르면 `tzinfo`를 붙여 객체를 생성했다고 해서 입력한 현지 시각이 실제로 존재한다는 검사가 이뤄진 것은 아닙니다. 오프셋이 두 가지로 계산된다는 사실만으로 시각이 두 번 나타났다고 판단하면, 건너뛴 시각도 잘못 받아들일 수 있습니다.

예약 폼에서는 입력한 날짜·시각에 지역을 붙이되 `fold=0`과 `fold=1`을 각각 시도해 볼 수 있습니다. 두 값을 각각 UTC로 변환한 뒤 다시 원래 지역으로 돌립니다. 돌아온 날짜·시각 필드가 입력과 같은 후보만 남기고, 동일한 UTC 값은 하나로 합칩니다. UTC에서 지역으로 변환할 때 `zoneinfo`가 올바른 `fold`를 설정한다는 [문서의 변환 규칙](https://docs.python.org/3/library/zoneinfo.html#using-zoneinfo)을 이용한 판별법입니다.

- **후보 0개:** 건너뛴 시각입니다. 예를 들어 로스앤젤레스의 2020년 3월 8일 오전 2시 30분은 되돌렸을 때 입력과 일치하는 후보가 없습니다. 다른 시각을 입력받습니다.
- **후보 1개:** 그 순간을 확정할 수 있습니다.
- **후보 2개:** 반복된 시각입니다. `01:00 (UTC−07:00)`과 `01:00 (UTC−08:00)`처럼 두 선택지를 구별해 보여 줍니다.

## 예약 한 건과 매주 반복되는 약속은 다르다

일회성 예약에서는 이미 고른 순간을 UTC로 저장하면 여러 지역의 예약을 시간순으로 정렬하기 쉽습니다. 그렇다고 UTC 시각을 예약 자체의 고유 키로 삼을 필요는 없습니다. 서로 다른 고객이 같은 순간에 예약할 수 있기 때문입니다.

반대로 ‘로스앤젤레스에서 매주 월요일 오전 9시’는 특정 순간이 아니라 현지 시각의 반복 규칙입니다. 첫 회차의 UTC 시각만 가지고 매주 같은 UTC 시각에 실행하면 오프셋이 바뀐 뒤 현지 오전 9시를 지키지 못합니다. 현지 요일·시각과 지역을 보관하고 각 회차의 순간을 계산하세요. 배포 환경에서도 [시간대 데이터](https://docs.python.org/3/library/zoneinfo.html#data-sources)를 확인해야 합니다. `ZoneInfo`는 시스템 데이터에서 키를 먼저 찾고 `tzdata`로 대체 검색하며, 어느 쪽에서도 찾지 못하면 `ZoneInfoNotFoundError`가 납니다.
