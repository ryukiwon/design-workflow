---
name: design-workflow
description: "Load first for any frontend design job (website, landing page, app screen, dashboard, UI, redesign): sets the order of Design canvas drafts, one main design skill, plan approval and checks."
---

# Frontend design workflow

Read this before any other design skill. It settles what to deliver, which one skill leads, the one point where the user approves, and when checking is finished.

This file is in English, but the conversation may not be. Ask, explain and report in the language the user writes in, and write page copy in the language its visitors read.

## Ground rules

- **One main skill per job.** The three main design skills contradict each other. impeccable, for example, says to avoid Instrument Sans, and design-taste-frontend ships it. A page that follows both satisfies neither.
- **Who wins.** The user's words, then the draft they picked, then the project's own design system, then the main skill's defaults.
- **One approval.** The user approves the direction once, in step 3. The main skills have interviews and decision pages of their own. This approval replaces them, so nobody answers the same question twice.
- **One check.** Run the main skill's own finishing check, fix what it finds, look once more and stop. A second skill reviewing the page mostly swaps one taste for another, so bring one in only when the user asks for a second opinion. Treat what it says as comments and fix them within the main skill's rules.

Skill names here are bare. Load them as your skill list spells them, such as `anthropic-skills:impeccable`.

## 1. Decide what to deliver

| The user wants | Do this |
|---|---|
| A working website, app or screen | Steps 2 to 5 |
| A small change to an existing screen: a colour, some wording, one button | Edit it directly in the current style, change only what was asked, and look at the screen once. No main skill, drafts or approval |
| Something to look at or choose from: a mockup, a poster, some options | Make it on the Design artifact type and stop. The canvas is the finished work |
| A stand-alone dashboard or report of charts and numbers | The Data artifact type, with the dataviz skill |
| Brand colours, type and component rules written down | The Design System artifact type |
| A design inside a Figma file | The Figma connector's figma-use and figma-generate-design skills |

## 2. Pick the main skill

| Surface | Main skill |
|---|---|
| A new website: company, product, shop, landing page, portfolio | design-taste-frontend |
| App screens, dashboards inside an app, admin tools, settings, docs and blogs, or any redesign of existing code | impeccable |
| One small screen, a quick prototype, simple UI inside an artifact | frontend-design |

If it could be either of the first two, look at what the visitor came to do. Deciding whether to buy, book or trust points to design-taste-frontend. Getting a task done points to impeccable. Settle this yourself, because the user cares about the page and not about which skill made it.

If a main skill is missing, or its scripts fail twice, move to the next one down the table and say so in the report. Rebuilding a broken skill's files by hand costs more than switching. frontend-design needs no scripts, so it always works.

## 3. Plan, draft and get the approval

1. **Collect what exists.** Look for current code, brand colours, a logo, photos, copy or a Design System artifact, and use them before inventing anything.
2. **Ask only what changes the design** and can't be found, with three questions at most in one message. Skip this when the request already answers them.
3. **Load the main skill and plan its way.** No page code yet.
   - design-taste-frontend: draw three openings with `style.mjs` and `--count 3 --sheet`. Describe the business to it in English even when the site is Korean. It matches English and German words only, and gives every Korean brief the same generic list.
   - impeccable: run its `context` script. If there is code but no DESIGN.md, follow its document playbook first so new screens match the old ones. For a new surface, write PRODUCT.md from the answers above and plan from its mode file that fits (mode-persuade, mode-operate or mode-read). Leave out `concept-seed`, the decision page and the image comps, because the drafts below do that job.
   - frontend-design: write its short plan of colours, type, layout and principles.
4. **Put two or three drafts on the Design canvas.** Give them different colours, type and first-screen layouts, and add a few lines on the page's sections, its headline and its main button.
5. **Wait for the user to pick one or correct it.** Building in the wrong direction is the expensive mistake, which is why this one stop is worth it.

A frontend-design job skips 4 and 5. One small screen is quicker to build than to choose from drafts, so the first version is the draft.

When the user wants code straight away, or there is no Design type, describe the direction in a few lines and get a yes to that. When the user said not to ask, or nobody is there to answer, take the draft that fits best, carry on, and say so in the report.

## 4. Build

- Match the picked draft's colours, type and layout. The main skill decides only what the draft leaves open. In impeccable's terms the draft is a user-pinned direction, built code-led.
- Use the dataviz skill for charts. Take everything else from the main skill.
- Use real content. Mark a missing price, address or photo as a placeholder and list it for the user instead of inventing one.
- Put the result in the folder the user named. Otherwise publish it as an artifact. Leave out the `.taste-skill/` folder, which holds working drafts and screenshots.

### Korean pages

The main skills are written for Latin text, so add these yourself.

- Put `lang="ko"` on the page and set `:lang(ko) { word-break: keep-all; }`. Without it the browser breaks lines inside words, such as 처/음.
- Load a typeface with Hangul. The fonts that ship with design-taste-frontend have none, so Korean text silently falls back to whatever the visitor's device has. Pretendard works on pages (`https://cdn.jsdelivr.net/npm/pretendard@1.3.9/dist/web/variable/pretendardvariable-dynamic-subset.css`, family `Pretendard Variable`). The Design canvas loads Google Fonts only, so use Noto Sans KR there.
- Give headings a line height of about 1.2 to 1.3 and body text 1.6 to 1.7. Hangul fills its square, so Latin settings look cramped.
- The CSS that `style.mjs` generates (`opening.css`, `menu.css`, `font.css`) outranks a rule on `body`, so make the changes inside it. Add the Hangul family to each font stack, raise the heading line height from about 1, and turn `overflow-wrap: anywhere` into `break-word`. Left as it is, a squeezed Korean label stacks one syllable per line.
- Break a headline at a phrase. In a `style.mjs` labels file, write the break as `\n` and set `"lang": "ko"`.
- Show emphasis with weight, size or colour. Hangul has no capitals and no true italic.
- Pick one speech level, 해요체 or 합니다체, and keep it on every label, error and button.

## 5. Check once and report

| Main skill | Its check |
|---|---|
| design-taste-frontend | `look.mjs index.html --kind <kind> --full`, then open `overview.jpg` and `page.jpg` in `.taste-skill/look/`. Fix every FIX line and judge each REVIEW line |
| impeccable | Its `detect --json` script on the changed files, and one round of screenshots at desktop and phone width. Its reviewer and documenter agents are for a full review the user asked for |
| frontend-design | Screenshots at desktop and phone width, judged against the plan |

Look at the pictures yourself. A script can pass a page whose main button is hard to see. Try the page's main action once, with the keyboard too. For a published artifact, use artifact-emulator for the second look, because the real viewer shows widths and font loading that the script doesn't.

Then report briefly: what was made and where it is, the main skill and the draft it followed, anything the check left open and why, and what the user still has to supply, such as photos, prices or an address.
