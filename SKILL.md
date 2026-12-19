---
name: "design-workflow"
description: "Load first for any frontend design job (website, landing page, app screen, dashboard, UI, redesign): sets the order of Design canvas drafts, one main design skill, plan approval and checks."
---

# 프론트엔드 디자인 작업 순서

웹사이트, 랜딩 페이지, 앱 화면, 대시보드, UI 디자인이나 리디자인 요청을 받으면 다른 디자인 스킬을 불러오기 전에 이 순서를 먼저 따른다. 디자인 스킬은 아래 단계에서 필요할 때, 필요한 것만 불러온다.

## 핵심 규칙

- 한 작업에 메인 디자인 스킬은 하나만 쓴다. frontend-design, impeccable, design-taste-frontend는 규칙이 서로 부딪친다. 예: frontend-design은 카드마다 호버 효과를 넣지 말라고 하고, design-taste-frontend는 링크 카드가 호버 시 2px 떠오르는 것을 필수로 둔다.
- 메인 스킬의 자체 기획·검사 과정을 그대로 쓰고, 같은 단계를 다른 스킬로 반복하지 않는다.
- 보조·검토 스킬은 문제를 지적하는 역할이다. 고칠 때는 메인 스킬의 규칙 안에서 고친다.
- 사용자가 고른 시안과 사용자가 정한 방향이 모든 스킬의 기본값보다 우선한다.

## 0단계: 결과물 분류

| 요청 | 처리 |
|---|---|
| 새 웹사이트·앱을 실제로 만들기 | 1단계부터 전체 순서 |
| 시안, 목업, 포스터처럼 보고 고르는 시각물만 | Artifact 도구의 Design 타입(캔버스)이 최종 결과물. 코드 단계 없음 |
| 데이터·차트 중심의 대시보드 페이지 | Data 타입 아티팩트 + dataviz 스킬 |
| 브랜드 색·글꼴·컴포넌트 규칙 정리 | Design System 타입 아티팩트 |
| Figma 파일에 디자인 넣기 | Figma 스킬(figma-use, figma-generate-design) |
| 기존 화면의 일부만 수정(색, 문구, 버튼 하나 등) | 1단계에서 메인 스킬을 정한 뒤 바로 5단계 제작과 6단계 자체 검사. 시안과 기획 확인은 생략 |

## 1단계: 메인 스킬 하나 고르기

| 화면 종류 | 메인 스킬 |
|---|---|
| 회사·제품·서비스·가게 웹사이트, 랜딩·마케팅 페이지 | anthropic-skills:design-taste-frontend |
| 앱 화면, 앱 안의 대시보드, 관리 도구, 설정, 문서·블로그 페이지, 포트폴리오, 기존 코드 리디자인 | anthropic-skills:impeccable |
| 작은 화면 하나, 빠른 프로토타입, 아티팩트 안의 간단한 UI | anthropic-skills:frontend-design |

애매하면 사용자에게 한 번만 묻는다. 메인 스킬은 3단계 기획 직전에 불러온다.

## 2단계: 준비 (기존 자료가 있을 때만)

- impeccable 경로: 기존 코드가 있으면 impeccable `document` 명령으로 DESIGN.md를 만든다.
- design-taste-frontend 경로: 기존 브랜드 색이 있으면 스킬의 `start.mjs brand`로 넣는다.
- 사용자의 Design System 아티팩트가 있으면 그것을 우선 따른다.
- design:design-system은 기존 디자인 시스템의 불일치(이름, 하드코딩 값) 점검을 요청받았을 때만 쓴다.

## 3단계: 기획

메인 스킬의 기획 방식을 그대로 쓴다. 아직 코드는 쓰지 않는다.

- design-taste-frontend: 업종 분류 → 문구 먼저 작성 → 화면 단위 계획 → `start.mjs deal`로 팔레트·글꼴 조합 받기
- impeccable: `shape` 명령
- frontend-design: 색 4~6개, 글꼴, ASCII 와이어프레임, 원칙을 정한 뒤 요청과 대조해 흔한 기본값으로 보이는 부분을 고친다

## 4단계: 시안과 기획 확인 (사용자 확인 필수)

- 3단계 기획을 바탕으로 Design 캔버스에 방향이 확실히 다른 시안 2~3개를 만든다. 색, 글꼴, 첫 화면 배치를 서로 다르게 한다.
  - design-taste-frontend 경로는 `start.mjs deal`이 준 조합 중 3개를 시안으로 쓴다. 그러면 고른 시안이 스킬 규칙과 그대로 맞는다.
- 시안과 함께 기획 요약(페이지 구성, 핵심 문구, 메인 버튼)을 짧게 보여 주고, 사용자가 시안을 고르거나 고칠 점을 말할 때까지 기다린다.
- 캔버스를 생략하는 경우: 사용자가 바로 코드로 만들어 달라고 하거나 처음부터 실제 사이트 코드가 필요하다고 하면, 캔버스 없이 기획안을 글로 보여 주고 확인을 받는다.
- 사용자가 없는 실행(예약 작업 등): 기다리지 않고 기획에 가장 잘 맞는 시안으로 진행하고, 보고에 그 사실을 적는다.

## 5단계: 제작 (메인 스킬 규칙만)

- 사용자가 고른 시안이 브리프다. 색, 글꼴, 배치는 시안대로 하고, 시안이 정하지 않은 부분만 메인 스킬 방식으로 정한다.
- 보조 스킬은 메인 스킬에 없는 부분에만 쓴다.
  - 차트·그래프: dataviz
  - 문구: design-taste-frontend는 자체 문구 규칙, impeccable은 `clarify` 명령. design:ux-copy는 문구만 따로 요청받았을 때 쓴다.
  - 모션: 메인 스킬의 자체 규칙(design-taste-frontend의 motion 레이어, impeccable `animate`)
- 결과물 위치: 사용자가 폴더를 지정하면 그 폴더에, 아니면 아티팩트로 게시한다.

## 6단계: 검사

1. 자체 검사 (항상)
   - design-taste-frontend: consistency.mjs, check.mjs, shoot.mjs, perf.mjs를 스킬 지시대로 실행하고 FAIL을 모두 고친다.
   - impeccable: `audit` 명령
   - frontend-design: 스크린샷을 보고 자가 비평
2. 교차 검토 (큰 작업만: 새 웹사이트·앱 전체를 만들거나 페이지·화면 2개 이상을 새로 만들 때. 그 외에는 사용자가 요청할 때만)
   - design-taste-frontend로 만든 것 → impeccable `critique` 명령
   - impeccable로 만든 것 → design:design-critique + design:accessibility-review
   - frontend-design으로 만든 것 → design:design-critique
   - 검토 결과는 지적으로 받는다. 메인 스킬 규칙과 어긋나는 지적은 반영하지 않고 보고에 이유를 적는다.
   - 고친 뒤 자체 검사를 다시 한다. 교차 검토는 최대 2회까지만 한다.

## 7단계: 마무리

- impeccable 경로는 `polish` 명령으로 마지막 다듬기를 한다.
- 아티팩트로 게시했으면 anthropic-skills:artifact-emulator로 실제 화면을 한 번 확인한다. 선택 사항이며 수정할 때마다 반복하지 않는다.
- 개발자에게 넘길 때는 design:design-handoff, Figma로 옮길 때는 Figma 스킬을 쓴다.
- 보고는 짧게: 메인 스킬, 고른 시안, 자체·교차 검사 결과, 반영하지 않은 지적과 이유, 사용자가 채워야 할 것(실제 사진, 가격, 주소 등).
