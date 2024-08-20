## Gitmoji 커밋 컨벤션

- **emoji**: 커밋에 사용되는 실제 이모티콘입니다.
- **entity**: HTML 문서에서 사용 가능한 이모티콘의 문자 엔티티 코드입니다.
- **code**: Git 커밋 메시지에서 사용되는 이모티콘의 코드명입니다.
- **description**: 커밋이 수행하는 작업의 종류를 설명합니다.
- **name**: 이모티콘의 고유 명칭입니다.
- **semver**: 소프트웨어 버전에 미치는 영향을 나타내며, 주요 변경(major), 부가 기능 추가(minor), 패치(patch), 변경 없음(none)으로 구분됩니다.

  - **MAJOR (주요 변경)**: 호환되지 않는 API 변경이 포함되어 기존 버전과 호환되지 않습니다.
  - **MINOR (부가 기능 추가)**: 이전 버전과 호환되면서 새로운 기능이 추가됩니다.
  - **PATCH (패치)**: 이전 버전과 호환되면서 발생한 버그를 수정합니다.
  - **NONE (변경 없음)**: 기능적 변경이 없으며, 주로 문서 작업이나 종속성 업데이트 같은 비기능적 작업에 사용됩니다.


| Emoji | Entity         | Code        | Description | Name      | Semver |
|-------|----------------|-------------|-------------|-----------|--------|
| ✨    | `&#x2728;`     | `:sparkles:`| Feature     | Sparkles  | Minor  |
| ☠️    | `&#x2620;&#xFE0F;` | `:skull:`  | Fix         | Skull     | Patch  |
| 🔨    | `&#x1F528;`    | `:hammer:`  | Refactor    | Hammer    | None   |
| 🐱    | `&#x1F431;`    | `:cat:`     | Chore       | Cat       | None   |
| ⚗️    | `&#x2697;&#xFE0F;`| `:alembic:`| Test        | Alembic   | None   |
| 📝    | `&#x1F4DD;`    | `:memo:`    | Design      | Memo      | None   |
| 🍻    | `&#x1F37B;`    | `:beer:`    | Deploy      | Beer      | None   |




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

