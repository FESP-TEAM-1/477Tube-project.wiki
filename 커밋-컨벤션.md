## 1. 기본 규칙
- 문장은 간결하게 구성한다.
- 문장은 **현재형**을 사용한다.
- 어떻게 보다는 **무엇과 왜**를 설명한다.
- 첫 글자는 대문자로 한다.
- 깃모지를 사용한다.

<br>

## 2. 커밋 메시지 규칙
- 커밋 메시지는 `깃모지 타입: 주제 (#이슈번호)`와 같이 작성한다.
    - 예) `✨ Feat: 무한 스크롤 기능 추가 (#5)`
- 커밋 메시지는 제 3자가 봤을 때 무엇을 했는지 파악할 수 있게 **자세히** 작성한다.
- 한 커밋에는 한 가지 기능만 담는다.
    - 예1) 화면 개발 : 컴포넌트 단위
    - 예2) 기능 개발 : 기능 단위

<br>

## 3. setting.json 깃모지
```
"gitmoji.addCustomEmoji": [
    {
      "emoji": "✨",
      "code": ":sparkles:",
      "description": "Feat: 기능 및 코드 추가"
    },
    {
      "emoji": "🔥",
      "code": ":fire:",
      "description": "Remove: 기능 및 코드 제거"
    },
    {
      "emoji": "🎨",
      "code": ":art:",
      "description": "Style: 코드 스타일링"
    },
    {
      "emoji": "💄",
      "code": ":lipstick:",
      "description": "Design: UI/스타일 파일 추가/수정"
    },
    {
      "emoji": "➕",
      "code": ":heavy_plus_sign:",
      "description": "Add: 파일 추가"
    },
    {
      "emoji": "➖",
      "code": ":heavy_minus_sign:",
      "description": "Remove: 파일 제거"
    },
    {
      "emoji": "🏗️",
      "code": ":card_file_box:",
      "description": "Move: 프로젝트 구조 변경"
    },
    {
      "emoji": "🚚",
      "code": ":truck:",
      "description": "Rename: 폴더 및 파일 이름 변경"
    },
    {
      "emoji": "🐛",
      "code": ":bug:",
      "description": "Fix: 버그 수정"
    },
    {
      "emoji": "🚑",
      "code": ":ambulance:",
      "description": "Hotfix: 치명적인 버그 수정"
    },
    {
      "emoji": "♻️",
      "code": ":recycle:",
      "description": "Refactor: 코드 리팩토링"
    },
    {
      "emoji": "📝",
      "code": ":memo:",
      "description": "Docs: 문서작성 및 편집"
    },
    {
      "emoji": "🔖",
      "code": ":bookmark:",
      "description": "Chore: 기능에 영향을 주지 않는 변경 사항 및 빌드, 패키지 수정 등"
    },
    {
      "emoji": "🎉",
      "code": ":tada:",
      "description": "Init: 프로젝트 환경 설정"
    },
    {
      "emoji": "🚀",
      "code": ":rocket:",
      "description": "Deploy: 프로젝트 배포"
    }
  ],
  "gitmoji.onlyUseCustomEmoji": true
```