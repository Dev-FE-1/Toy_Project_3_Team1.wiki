## Gitmoji 커밋 생성 방법
커밋을 생성할 때는 다음과 같은 포맷을 사용합니다.

```
✨ [#issue_number] ㅇㅇ기능 작성
```

<br/>

## Gitmoji 목록 및 설명
각 Gitmoji는 특정한 종류의 커밋을 나타내며, 아래 표에 따라 사용됩니다.

| Emoji | HTML Entity       | Code        | Description | Name      | Semver | 한국어 설명                        |
|-------|-------------------|-------------|-------------|-----------|--------|-----------------------------------|
| ✨    | `&#x2728;`        | `:sparkles:`| Feature     | Sparkles  | Minor  | 새로운 기능을 추가하고 배포  |
| ☠️    | `&#x2620;&#xFE0F;`| `:skull:`   | Fix         | Skull     | Patch  | 버그 수정, 파일/폴더 이름 변경, 파일 삭제 |
| 🔨    | `&#x1F528;`       | `:hammer:`  | Refactor    | Hammer    | None   | 기존 코드 개선 또는 재구성         |
| 🐱    | `&#x1F431;`       | `:cat:`     | Chore       | Cat       | None   | 문서 업데이트, 패키지 매니저 수정 등 |
| ⚗️    | `&#x2697;&#xFE0F;`| `:alembic:` | Test        | Alembic   | None   | 테스트 코드 추가 또는 리팩토링     |
| 📝    | `&#x1F4DD;`       | `:memo:`    | Design      | Memo      | None   | 사용자 인터페이스 디자인 변경      |
| 🍻    | `&#x1F37B;`       | `:beer:`    | Deploy      | Beer      | None   | 배포 관련 작업 수행                |


- **emoji**: 커밋에 사용되는 실제 이모티콘입니다.
- **entity**: HTML 문서에서 사용 가능한 이모티콘의 문자 엔티티 코드입니다.
- **code**: Git 커밋 메시지에서 사용되는 이모티콘의 코드명입니다.
- **description**: 커밋이 수행하는 작업의 종류를 설명합니다.
- **name**: 이모티콘의 고유 명칭입니다.
- **semver**: 소프트웨어 버전에 미치는 영향을 나타내며, 주요 변경(major), 부가 기능 추가(minor), 패치(patch), 변경 없음(none)으로 구분됩니다.

<br/>

## Semver 태그 설명
- **MAJOR (주요 변경)**: 호환되지 않는 API 변경이 포함되어 기존 버전과 호환되지 않습니다.
- **MINOR (부가 기능 추가)**: 이전 버전과 호환되면서 새로운 기능이 추가됩니다.
- **PATCH (패치)**: 이전 버전과 호환되면서 발생한 버그를 수정합니다.
- **NONE (변경 없음)**: 기능적 변경이 없으며, 주로 문서 작업이나 종속성 업데이트 같은 비기능적 작업에 사용됩니다.




<br/>


```
[
  {
    "emoji": "✨",
    "entity": "&#x2728;",
    "code": ":sparkles:",
    "description": "feature",
    "name": "sparkles",
    "semver": "minor"
  },
  {
    "emoji": "☠️",
    "entity": "&#x2620;&#xFE0F;",
    "code": ":skull:",
    "description": "fix",
    "name": "skull",
    "semver": "patch"
  },
  {
    "emoji": "🔨",
    "entity": "&#x1F528;",
    "code": ":hammer:",
    "description": "refactor",
    "name": "hammer",
    "semver": null
  },
  {
    "emoji": "🐱",
    "entity": "&#x1F431;",
    "code": ":cat:",
    "description": "chore",
    "name": "cat",
    "semver": null
  },
  {
    "emoji": "⚗️",
    "entity": "&#x2697;&#xFE0F;",
    "code": ":alembic:",
    "description": "test",
    "name": "alembic",
    "semver": null
  },
  {
    "emoji": "📝",
    "entity": "&#x1F4DD;",
    "code": ":memo:",
    "description": "design",
    "name": "memo",
    "semver": null
  },
  {
    "emoji": "🍻",
    "entity": "&#x1F37B;",
    "code": ":beer:",
    "description": "deploy",
    "name": "beer",
    "semver": null
  }
]
```

