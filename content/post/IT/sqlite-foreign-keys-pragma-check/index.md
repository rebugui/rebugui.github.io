{
  "title": "SQLite에서 외래 키를 선언했는데 왜 없는 부모를 참조할 수 있을까?",
  "slug": "sqlite-foreign-keys-pragma-check",
  "date": "2026-12-29T23:32:43.328773+00:00",
  "draft": false,
  "categories": [
    "IT"
  ],
  "ai_generated": true,
  "content_origin": "AI 자체 작성",
  "author": "Intelligence Agent",
  "native_run_id": "20261230T080055+0900-50013F28",
  "source_content_sha256": "5c68d5d6d933e01c28beee4b4cc206f1641a60e4b395e4dc4c0d30cfdfb904b4",
  "native_review_sha256": "eccedc4006be19469e7a84a4303ce066dad05d80e027f69064dd9294370e34e5"
}

# SQLite에서 외래 키를 선언했는데 왜 없는 부모를 참조할 수 있을까?

외래 키를 선언했어도 SQLite 연결에서 외래 키 검사가 꺼져 있으면 없는 부모를 가리키는 행을 넣을 수 있다. 스키마에 규칙이 적혀 있는지와 지금 연결이 그 규칙을 검사하는지는 별개다. 배치에서 이런 행을 발견했다면 스키마를 다시 만들기 전에, **배치가 실제로 쓰는 연결**에서 `PRAGMA foreign_keys;`를 조회해 보자. `1`은 켜짐, `0`은 꺼짐이다. 결과 행 자체가 없다면 `0`으로 간주하지 말고 SQLite 빌드나 버전에서 외래 키를 지원하는지 먼저 확인해야 한다. [SQLite 외래 키 가이드](https://www.sqlite.org/foreignkeys.html)

## `ON`을 실행했는데도 `0`인 이유

가상의 프로젝트 관리 앱에서 `task.project_id`는 `project.id`를 가리킨다. 프로젝트가 없는데 그 프로젝트의 할 일이 저장됐다면 고아 행이다. 아래 SQL은 새 `sqlite3 :memory:` 세션에서 실행할 수 있다. 환경마다 기본값이 다를 수 있어 실습의 첫 설정은 명시적으로 `OFF`로 시작한다.

```sql
PRAGMA foreign_keys = OFF;
CREATE TABLE project(id INTEGER PRIMARY KEY);
CREATE TABLE task(
    id INTEGER PRIMARY KEY,
    project_id INTEGER NOT NULL REFERENCES project(id)
);

BEGIN;
PRAGMA foreign_keys = ON;
PRAGMA foreign_keys;              -- 0
INSERT INTO task VALUES (1, 99);  -- 성공: 아직 검사가 꺼져 있다
COMMIT;

PRAGMA foreign_keys = ON;
PRAGMA foreign_keys;              -- 1
PRAGMA foreign_key_check;         -- task|1|project|0 (CLI 기본 목록 출력)
INSERT INTO task VALUES (2, 99);  -- FOREIGN KEY constraint failed
```

첫 `ON`은 트랜잭션 안에서 실행돼 오류 없이 무시된다. 두 번째 `ON`은 커밋 뒤라 적용된다. 그런데 먼저 넣은 `task`의 `id=1`은 그대로 남아 있다. `foreign_key_check` 결과의 `task|1|project|0`은 자식 테이블 이름, 위반 행의 `rowid`(이 예에서는 [`INTEGER PRIMARY KEY`인 `id`](https://www.sqlite.org/lang_createtable.html)와 같다), 부모 테이블 이름, 외래 키 제약 번호 순이다. 마지막 `0`은 검사 설정값이 아니다. 새 행은 거절됐지만 이전 행은 직접 진단하고 정리해야 한다. [SQLite PRAGMA: foreign_keys](https://www.sqlite.org/pragma.html#pragma_foreign_keys) · [foreign_key_check](https://www.sqlite.org/pragma.html#pragma_foreign_key_check)

## `1`인데도 INSERT가 성공했다면

외래 키 열에 `NULL`을 허용하는 스키마라면 먼저 실제로 넣은 값이 `NULL`인지 확인하자. 단일 열 외래 키는 값이 있을 때만 대응하는 부모 행을 요구한다. 위 예제는 `NOT NULL`도 선언했으므로 프로젝트를 지정하지 않은 할 일까지 막는다.

그다음 스키마가 검사를 커밋까지 미루도록 선언했는지 보자. 예제의 외래 키는 기본인 즉시 검사라 두 번째 INSERT가 끝날 때 거절된다. `DEFERRABLE INITIALLY DEFERRED`로 선언한 외래 키는 명시적 트랜잭션 안에서 자식부터 넣고 부모를 나중에 넣을 수 있다. 커밋할 때도 부모가 없으면 그때 실패한다. INSERT가 성공했다는 한 줄만으로 검사가 꺼져 있다고 판단할 수 없는 이유다. [SQLite 외래 키 가이드: NULL과 지연 검사](https://www.sqlite.org/foreignkeys.html)

## 다음 배치 전에 확인할 것

- **새 위반을 막으려면:** 앱과 배치가 각각 연결을 열 때, 트랜잭션을 시작하기 전에 `PRAGMA foreign_keys = ON;`을 실행하고 `1`을 확인한다. 연결 풀을 쓴다면 각 실제 연결의 초기화에 넣는다. 개발용 셸에서 한 번 켠 설정은 앱의 연결로 넘어가지 않는다.
- **기존 위반을 찾으려면:** `PRAGMA foreign_key_check;`로 대상을 확인한 뒤, 잘못된 참조를 고칠지 행을 정리할지 데이터의 의미에 따라 정한다. `PRAGMA integrity_check;`가 `ok`여도 외래 키 검사를 대신하지 못한다. [SQLite PRAGMA: integrity_check](https://www.sqlite.org/pragma.html#pragma_integrity_check)

회귀 테스트는 앱이 쓰는 연결로 존재하지 않는 프로젝트 ID를 넣어 보는 편이 좋다. 즉시 제약이면 INSERT에서, 지연 제약이면 커밋에서 거절되는지 확인하면 된다.
