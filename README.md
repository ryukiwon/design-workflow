# design-workflow

Claude가 프론트엔드 디자인 작업을 할 때 **어떤 결과물로, 어떤 스킬로, 어떤 순서로** 만들지 정해 주는 스킬입니다.

> **2026-12-26 업데이트:** 디자인 검토, 접근성 점검, 화면 문구, 디자인 시스템, 개발자 전달 문서도 어느 스킬이 맡을지 정해 줍니다. 자세한 내용은 [바뀐 점](#바뀐-점)에 있습니다.

직접 디자인을 하는 스킬이 아니라, 여러 디자인 스킬을 언제 어떤 순서로 쓸지 정리한 작업 순서표입니다. 웹사이트, 랜딩 페이지, 앱 화면, 대시보드를 만들거나 고쳐 달라는 요청은 물론, 디자인 검토나 화면 문구 같은 요청에도 이 스킬이 먼저 작동합니다. 다른 디자인 스킬은 정해진 단계에서 필요한 것만 불러옵니다.

SKILL.md 본문은 영어입니다. 대화는 사용자가 쓰는 언어로 하고, 페이지 문구는 방문자가 읽는 언어로 쓰도록 적혀 있습니다.

## 왜 만들었나

- **디자인 스킬끼리 규칙이 부딪칩니다.** 예를 들어 impeccable은 Instrument Sans 글꼴을 피하라고 하는데, design-taste-frontend에는 그 글꼴이 기본으로 들어 있습니다. 그래서 AI로 만든 티를 막는 기준은 impeccable 하나로 맞추고, 디자인 방향은 메인 스킬 하나에 맡깁니다.
- **같은 일을 여러 번 하게 됩니다.** 메인 디자인 스킬마다 기획부터 검사까지 자체 과정이 있어서, 다른 스킬로 같은 단계를 반복하면 시간과 사용량만 늘어납니다.

## 핵심 규칙

- 어떤 스킬로 만들든 impeccable에서 가져온 바탕 규칙을 지킵니다.
- 디자인 방향은 메인 스킬 하나가 정합니다.
- 디자인 검토나 화면 문구처럼 impeccable과 Design 플러그인이 모두 할 수 있는 일은 한쪽에만 맡깁니다.
- 우선순위는 사용자의 말, 고른 시안, 프로젝트의 디자인 시스템, 바탕 규칙, 메인 스킬의 기본값 순서입니다.
- 사용자 확인은 시안을 고를 때 한 번만 받습니다.
- 메인 스킬의 검사와 impeccable 검사기를 함께 돌리고, 고친 뒤 한 번 더 보고 끝냅니다. 다른 스킬의 전체 검토는 요청할 때만 합니다.

### 바탕 규칙

AI로 만든 티가 나는 습관을 막는 규칙입니다. 피할 것만 정하고 디자인 방향은 정하지 않아서 어떤 메인 스킬과도 함께 쓸 수 있습니다. 다른 스킬이 메인일 때는 impeccable 전체를 불러오지 않고 아래 세 가지만 가져다 씁니다.

| 언제 | 하는 일 |
|---|---|
| 만들기 전 | 한 쪽짜리 기본 규칙(`craft-floor.md`)을 읽음 |
| 제목 글꼴을 고를 때 | 웹사이트 제목에는 AI가 습관처럼 고르는 글꼴(Inter, Instrument Sans, Playfair Display 등)을 피하고, 주제에 맞는 글꼴을 고름. 사용자나 브랜드가 정한 글꼴은 그대로 씀 |
| 만든 뒤 | 검사기(`detect`)로 HTML과 CSS 파일을 검사하고, 페이지를 주소로 열 수 있으면 그 주소도 검사함. 흔한 글꼴이나 크림색 배경처럼 다른 검사가 놓치는 것을 잡아냄 |

흔한 글꼴은 파일을 검사할 때만 잡힙니다. 색 대비와 간격은 실제 화면을 읽는 주소 검사가 더 정확합니다.

앱 화면과 긴 글을 읽는 페이지에는 평범한 UI 글꼴을 써도 됩니다.

## 작동 순서

| 단계 | 하는 일 | 쓰는 스킬·기능 |
|---|---|---|
| 1. 결과물 정하기 | 실제 사이트·앱인지, 작은 수정인지, 보기만 할 시안인지, 대시보드·디자인 시스템·Figma 작업인지, 검토·문구·사양인지 나눔 | Design·Data·Design System 아티팩트, dataviz, Figma |
| 2. 메인 스킬 고르기 | 새 웹사이트·랜딩·포트폴리오 → design-taste-frontend / 앱 화면·앱 안 대시보드·문서·기존 코드 리디자인 → impeccable / 작은 화면 하나 → frontend-design | 셋 중 하나 |
| 3. 기획과 시안 | 있는 자료를 모으고, 꼭 필요한 것만 묻고, Design 캔버스에 시안 2~3개를 올린 뒤 선택을 기다림 | 메인 스킬, Design 캔버스 |
| 4. 제작 | 기본 규칙을 읽고 고른 시안대로 코드 제작. 모르는 가격·주소·사진은 지어내지 않고 자리만 표시 | 메인 스킬, impeccable, dataviz |
| 5. 검사와 보고 | 메인 스킬의 검사와 impeccable 검사기를 함께 돌리고 짧게 보고 | 메인 스킬, impeccable, artifact-emulator |

### 예외

- **작은 수정**(색, 문구, 버튼 하나): 메인 스킬, 바탕 규칙, 시안, 확인 없이 바로 고치고 화면을 한 번 봅니다.
- **작은 화면 하나**(frontend-design): 시안 없이 바로 만듭니다. 첫 결과물이 곧 시안입니다.
- **보기만 할 시안·포스터:** 캔버스가 최종 결과물이라 코드로 만들지 않습니다. 바탕 규칙 중에서는 제목 글꼴 규칙만 지킵니다.
- **바로 코드로 만들어 달라고 할 때:** 캔버스를 건너뛰고 방향을 글로 보여 준 뒤 확인을 받습니다.
- **묻지 말라고 했거나 사용자가 없을 때**(예약 작업 등): 가장 잘 맞는 시안으로 진행하고, 보고에 그 사실을 적습니다.
- **메인 스킬이 없거나 스크립트가 두 번 실패할 때:** 다음 메인 스킬로 넘어가고, 보고에 그 사실을 적습니다.
- **impeccable이 없을 때:** 바탕 규칙 중에서 제목 글꼴 규칙만 지킵니다.
- **검토, 문구, 사양:** 만들 페이지가 없으므로 2~5단계를 건너뛰고 아래 표를 따릅니다.

### 검토, 문구, 사양

impeccable과 Design 플러그인은 검토, 접근성 점검, 문구, 디자인 시스템에서 하는 일이 겹칩니다. 둘 다 돌리면 서로 다른 지적이 두 벌 나오므로 한쪽에만 맡깁니다. 코드에서 재거나 바로 고칠 수 있는 일은 impeccable이, Figma나 그림에서 시작하는 일과 impeccable에 없는 일은 Design 플러그인이 맡습니다.

| 요청 | impeccable | Design 플러그인 |
|---|---|---|
| 디자인 검토 | 웹페이지, 주소, 코드 (`critique`) | Figma 파일, 스크린샷, 목업 (design-critique) |
| 접근성 점검 | 웹페이지, 코드 (`audit`) | Figma 파일, 그림 (accessibility-review) |
| 화면 문구 | 이미 있는 문구 다듬기 (`clarify`) | 새 버튼이나 안내 문구의 후보 뽑기 (ux-copy) |
| 디자인 시스템 | 코드에서 색, 글꼴, 부품을 뽑아 정리하기 (`extract`, `document`) | 부품 하나의 설명서, 이름 점검 (design-system) |
| 개발자 전달 문서 | 없음 | design-handoff |
| 사용자 조사 | 없음 | 계획은 user-research, 결과 정리는 research-synthesis |

- impeccable의 `critique`는 에이전트 둘이 따로 검토하게 되어 있습니다. 깊은 검토를 요청할 때만 그렇게 하고, 평소에는 한 번에 끝냅니다.
- Design 플러그인의 accessibility-review는 터치 영역 44px를 AA 기준으로 적어 두었지만, 44px는 AAA 기준입니다. AA 기준인 24px(WCAG 2.2)로 바로잡아 씁니다.
- Design 플러그인이 꺼져 있으면 표의 위쪽 네 가지는 impeccable이 맡고, 나머지 두 가지는 스킬 없이 합니다.

### 한국어 페이지

메인 스킬은 모두 영문 기준이라 한국어 규칙을 따로 넣었습니다.

- `word-break: keep-all`로 단어 중간에서 줄이 끊기지 않게 합니다.
- 본문과 앱 화면에는 한글이 들어 있는 Pretendard를 불러오고, Design 캔버스에서는 Noto Sans KR을 씁니다. design-taste-frontend에 들어 있는 글꼴에는 한글이 없습니다.
- 웹사이트 제목에는 주제에 맞는 한글 글꼴(Gowun Batang, Hahmlet, Black Han Sans, Do Hyeon 등)을 따로 고릅니다. Pretendard는 Inter와 본고딕을 바탕으로 만든 글꼴이라 제목까지 맡기면 흔한 인상이 됩니다.
- 제목의 글자가 그 글꼴에 모두 있는지 확인합니다. 이런 글꼴은 대부분 한글 11,172자 가운데 2,350~2,800자만 들어 있습니다.
- 제목과 본문의 줄 간격을 한글에 맞게 넓힙니다.
- 말투(해요체·합니다체)를 페이지 전체에서 하나로 맞춥니다.

## 바뀐 점

### 2026-12-26

- 디자인 검토, 접근성 점검, 화면 문구, 디자인 시스템, 개발자 전달 문서, 사용자 조사를 impeccable과 Design 플러그인 중 어느 쪽이 맡을지 정했습니다. 전에는 페이지와 화면을 만드는 일만 다뤘습니다.
- impeccable 4.13.21에 맞췄습니다. 검사기(`detect`)를 파일뿐 아니라 페이지 주소로도 돌리고, 새 버전에서 사라진 `cramped-padding` 오탐 안내를 뺐습니다.
- impeccable의 `critique`는 깊은 검토를 요청할 때만 에이전트 둘로 나눠 돌립니다.

### 2026-12-24

- impeccable을 모든 작업의 바탕으로 삼았습니다. 기본 규칙, 제목 글꼴 규칙, 검사기를 어떤 메인 스킬과도 함께 씁니다.
- design-taste-frontend만으로는 AI로 만든 티를 다 막지 못해서 바꿨습니다. 이 스킬은 모든 사이트에 같은 글꼴 4가지를 돌려 쓰고, 자체 검사도 시험 페이지의 Instrument Sans와 크림색 배경을 잡아내지 못했습니다.
- 한국어 웹사이트의 제목은 Pretendard나 Noto Sans KR 대신 주제에 맞는 한글 글꼴로 만듭니다.

### 2026-12-22

- SKILL.md를 영어로 다시 썼습니다.
- 0~7단계를 5단계로 줄였습니다.
- 큰 작업마다 하던 교차 검토(최대 2회)는 요청할 때만 합니다.
- 작은 수정과 작은 화면 하나는 시안과 확인을 건너뜁니다.
- design-taste-frontend 2.6.0에 맞췄습니다. 2.5의 `start.mjs`, `consistency.mjs` 같은 명령은 더 이상 쓰지 않습니다.
- 포트폴리오 사이트는 impeccable 대신 design-taste-frontend가 맡습니다.
- 한국어 페이지 규칙을 추가했습니다.
- Design 플러그인 없이도 작동합니다.

## 필요한 것

이 스킬은 다른 스킬과 기능의 순서를 정하기만 하므로, 아래 항목이 있어야 제대로 작동합니다.

| 구분 | 이름 | 쓰는 단계 |
|---|---|---|
| 메인 스킬 | design-taste-frontend 2.6.0 ([taste-skill](https://github.com/Leonxlnx/taste-skill)) | 3~5 |
| 바탕 규칙, 메인 스킬 | impeccable 4.13.21 ([pbakaus/impeccable](https://github.com/pbakaus/impeccable)) | 3~5, 검토와 문구 |
| 메인 스킬 | frontend-design | 3~5 |
| 보조 스킬 | dataviz, artifact-emulator | 1, 4, 5 |
| Claude 앱 기능 | 아티팩트의 Design, Data, Design System 타입 | 1, 3 |
| 선택 | Figma 커넥터와 Figma 스킬 | 1 |
| 선택 | Design 플러그인 ([anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins/tree/main/design)) | 검토, 문구, 사양 |

impeccable은 다른 스킬이 메인일 때도 필요합니다. 이 스킬이 바로 옆의 `../impeccable/` 폴더에서 파일을 찾기 때문에 두 스킬 폴더가 나란히 있어야 합니다. claude.ai에 올린 스킬은 저절로 나란히 놓입니다. Claude Code에서는 impeccable을 플러그인으로 설치하면 위치가 달라지므로, impeccable 저장소의 `.claude/skills/impeccable` 폴더를 `~/.claude/skills/`에 직접 복사합니다.

SKILL.md에는 스킬 이름을 접두어 없이 적었습니다(예: `impeccable`). 환경에 따라 `anthropic-skills:impeccable`이나 `design:ux-copy`처럼 앞에 접두어가 붙어 있으면 Claude가 그 이름으로 불러옵니다.

### claude.ai에 design-taste-frontend 2.6.0 올리기

공식 압축 파일에는 SKILL.md가 11개 들어 있는데, claude.ai는 스킬 하나에 SKILL.md를 하나만 허용합니다. 안내 파일 10개의 이름을 GUIDE.md로 바꾸고, 그 이름을 부르는 코드 한 줄을 고치면 올릴 수 있는 파일이 됩니다.

```bash
curl -LO https://github.com/Leonxlnx/taste-skill/releases/download/v2.6.0/design-taste-frontend-2.6.0.zip
unzip design-taste-frontend-2.6.0.zip && cd design-taste-frontend
for d in subskills/*/; do mv "$d/SKILL.md" "$d/GUIDE.md"; done
sed -i "s#/SKILL.md'#/GUIDE.md'#" scripts/lib/style-catalogue.mjs
cd .. && zip -rD design-taste-frontend.skill design-taste-frontend
```

Linux 기준이며, Windows에서는 WSL에서 실행하면 됩니다. macOS에서는 `sed -i`를 `sed -i ''`로 바꿔 주세요.

taste-skill 저장소를 통째로 올리는 방법은 쓸 수 없습니다. 파일이 3,500개가 넘는데 claude.ai는 스킬당 200개까지만 받습니다.

## 설치

이 저장소 자체가 스킬 폴더입니다. 저장소 맨 위에 SKILL.md가 있습니다.

**Claude 앱 (claude.ai, 데스크톱)**

이 페이지의 **Code → Download ZIP**으로 내려받은 ZIP 파일을 Claude의 스킬 추가 기능으로 업로드합니다. ZIP 안에 SKILL.md가 든 폴더가 하나 있는 구조입니다.

**Claude Code**

저장소를 `~/.claude/skills/` 아래에 내려받습니다.

```
git clone https://github.com/ryukiwon/design-workflow ~/.claude/skills/design-workflow
```

Design 캔버스를 쓸 수 없는 환경에서는 방향을 글로 확인받고 만듭니다.

## 함께 쓰면 좋은 개인 지침 (선택)

Claude 설정의 개인 지침에 넣어 두면 좋은 문구입니다.

```
- 프론트엔드·UI 디자인 작업은 다른 디자인 스킬보다 design-workflow 스킬을 먼저 불러와 그 순서를 따름.
- 한글 문서(.hwp, .hwpx)는 kordoc으로 처리. 스킬에 적힌 버전이 4.26.3보다 낮으면 kordoc@4.26.3으로 실행.
```

- **첫째 줄:** 다른 디자인 스킬이 먼저 불려 나오지 않게 합니다.
- **둘째 줄:** 디자인과는 별개로, [kordoc](https://github.com/chrisryugj/kordoc) 플러그인을 쓸 때 필요합니다. 플러그인에 적힌 4.22.13은 보고서 서식으로 만든 문서에서 표 안의 글자 수정을 건너뜁니다. 같은 수정을 4.26.3으로 하면 정상으로 반영됩니다(2026-12-22 확인).

## 폴더 구조

```
.
├── README.md   이 설명서
└── SKILL.md    스킬 본문 (Claude가 읽는 파일)
```
