# design-workflow

Claude가 프론트엔드 디자인 작업을 할 때 **어떤 결과물로, 어떤 스킬로, 어떤 순서로** 만들지 정해 주는 스킬입니다.

직접 디자인을 하는 스킬이 아니라, 여러 디자인 스킬을 언제 어떤 순서로 쓸지 정리한 작업 순서표입니다. 웹사이트, 랜딩 페이지, 앱 화면, 대시보드, UI 디자인이나 리디자인 요청이 들어오면 이 스킬이 먼저 작동하고, 다른 디자인 스킬은 정해진 단계에서 필요한 것만 불러옵니다.

## 왜 만들었나

- **디자인 스킬끼리 규칙이 부딪칩니다.** 예를 들어 frontend-design은 카드마다 호버 효과를 넣지 말라고 하지만, design-taste-frontend는 링크 카드가 호버 시 2px 떠오르는 것을 필수로 둡니다. 여러 스킬을 한꺼번에 적용하면 결과물이 어중간해집니다.
- **같은 일을 여러 번 하게 됩니다.** 메인 디자인 스킬마다 기획부터 검사까지 자체 과정이 있어서, 다른 스킬로 같은 단계를 반복하면 시간과 사용량만 늘어납니다.

그래서 **한 작업에 메인 스킬은 하나만** 쓰고, 나머지 스킬은 검토와 보조 단계에만 붙이도록 순서를 정했습니다.

## 핵심 규칙

- 한 작업에 메인 디자인 스킬은 하나만 씁니다.
- 메인 스킬의 자체 기획·검사 과정을 그대로 쓰고, 같은 단계를 다른 스킬로 반복하지 않습니다.
- 검토 스킬은 문제를 지적만 하고, 고칠 때는 메인 스킬의 규칙 안에서 고칩니다.
- 사용자가 고른 시안과 정한 방향이 모든 스킬의 기본값보다 우선합니다.

## 작동 순서

| 단계 | 하는 일 | 쓰는 스킬·기능 |
|---|---|---|
| 0. 분류 | 실제 사이트·앱인지, 보기만 할 시안인지, 대시보드·디자인 시스템·Figma 작업인지 나눔 | Design·Data·Design System 아티팩트, Figma |
| 1. 메인 스킬 선택 | 웹사이트·랜딩 → design-taste-frontend / 앱·대시보드·문서·리디자인 → impeccable / 작은 화면 → frontend-design | 셋 중 하나 |
| 2. 준비 | 기존 코드·브랜드 색·디자인 시스템이 있으면 먼저 반영 | impeccable `document`, design-taste-frontend `brand`, design-system |
| 3. 기획 | 메인 스킬의 기획 방식으로 구성·문구·색·글꼴 계획 (코드 작성 전) | 메인 스킬 |
| 4. 시안 확인 | Design 캔버스에 방향이 다른 시안 2~3개와 기획 요약을 보여 주고 사용자 선택을 기다림 | Design 캔버스 |
| 5. 제작 | 고른 시안대로 코드 제작. 차트·문구만 보조 스킬 사용 | 메인 스킬, dataviz, ux-copy |
| 6. 검사 | 자체 검사는 항상. 큰 작업은 다른 스킬로 교차 검토 (최대 2회) | 메인 스킬 검사, design-critique, accessibility-review, impeccable `critique` |
| 7. 마무리 | 마지막 다듬기, 실제 화면 확인, 짧은 보고 | impeccable `polish`, artifact-emulator, design-handoff |

### 교차 검토 짝

| 만든 스킬 | 검토 스킬 |
|---|---|
| design-taste-frontend | impeccable `critique` |
| impeccable | design-critique + accessibility-review |
| frontend-design | design-critique |

교차 검토는 새 웹사이트·앱 전체를 만들거나 페이지·화면을 2개 이상 새로 만드는 큰 작업에서만 하고, 그 외에는 요청할 때만 합니다.

### 예외

- **작은 수정**(색, 문구, 버튼 하나): 시안·기획 확인 없이 바로 고치고 자체 검사만 합니다.
- **바로 코드로 만들어 달라고 할 때:** 캔버스를 건너뛰고 기획안을 글로 보여 준 뒤 확인을 받고 만듭니다.
- **보기만 할 시안·포스터:** 캔버스가 최종 결과물이라 코드로 만들지 않습니다.
- **사용자가 없는 실행**(예약 작업 등): 확인을 기다리지 않고 가장 잘 맞는 시안으로 진행하고, 보고에 그 사실을 적습니다.

## 필요한 것

이 스킬은 다른 스킬과 기능의 순서를 정하기만 하므로, 아래 항목이 있어야 제대로 작동합니다. 없는 항목이 있으면 그 항목을 쓰는 단계가 동작하지 않습니다.

| 구분 | 이름 | 쓰는 단계 |
|---|---|---|
| 메인 스킬 | design-taste-frontend (tasteskill) | 1, 3~6 |
| 메인 스킬 | impeccable | 1~7 |
| 메인 스킬 | frontend-design | 1, 3~6 |
| 검토·보조 스킬 | Design 플러그인: design-critique, accessibility-review, ux-copy, design-system, design-handoff | 2, 5~7 |
| 검토·보조 스킬 | dataviz, artifact-emulator | 5, 7 |
| Claude 앱 기능 | 아티팩트의 Design, Data, Design System 타입 | 0, 4 |
| 선택 | Figma 커넥터와 Figma 스킬 | 0, 7 |

SKILL.md에 적힌 스킬 이름(예: `anthropic-skills:impeccable`, `design:design-critique`)은 작성자의 Claude 계정 기준입니다. 다른 환경에서는 설치 방식에 따라 이름이 다를 수 있으니, 필요하면 SKILL.md의 이름을 자신의 환경에 맞게 바꿔 주세요.

## 설치

이 저장소 자체가 스킬 폴더입니다. 저장소 맨 위에 SKILL.md가 있습니다.

**Claude 앱 (claude.ai, 데스크톱)**

이 페이지의 **Code → Download ZIP**으로 내려받은 ZIP 파일을 Claude의 스킬 추가 기능으로 업로드합니다. ZIP 안에 SKILL.md가 든 폴더가 하나 있는 구조입니다.

**Claude Code**

저장소를 `~/.claude/skills/` 아래에 내려받습니다.

```
git clone https://github.com/ryukiwon/design-workflow ~/.claude/skills/design-workflow
```

Claude Code에는 Design 캔버스가 없어서 0·4단계의 캔버스 시안을 그대로 쓸 수 없습니다. 이 경우 기획안을 글로 확인받는 방식으로 진행하면 됩니다.

## 함께 쓰면 좋은 개인 지침 (선택)

다른 디자인 스킬이 먼저 불려 나오지 않도록, Claude 설정의 개인 지침에 아래 한 줄을 추가하면 이 스킬이 항상 먼저 작동합니다.

```
- 프론트엔드·UI 디자인 작업은 다른 디자인 스킬보다 design-workflow 스킬을 먼저 불러와 그 순서를 따름.
```

## 폴더 구조

```
.
├── README.md   이 설명서
└── SKILL.md    스킬 본문 (Claude가 읽는 파일)
```
