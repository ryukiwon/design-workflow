---
name: design-workflow
description: "Load first for any design job: building or redesigning a website, app or UI, design reviews, accessibility checks, UX copy, design systems, handoff. Says which design skill does it and in what order."
---

# Frontend design workflow

Read this before any other design skill. It settles what to deliver, which one skill leads, the one point where the user approves, and when checking is finished.

This file is in English, but the conversation may not be. Ask, explain and report in the language the user writes in, and write page copy in the language its visitors read.

## Ground rules

- **impeccable is the floor under every job.** Three of its parts keep out the habits that give generated pages away. They set limits and never pick a direction, so they fit under any main skill. The next section says how to use them.
- **One main skill sets the direction.** design-taste-frontend deals a layout from a library, impeccable grows one from a concept, and frontend-design starts from a short written plan. Mixing them gives a page with no direction at all.
- **Who wins.** The user's words, then the draft they picked, then the project's own design system, then the floor, then the main skill's defaults.
- **One approval.** The user approves the direction once, in step 3. The main skills have interviews and decision pages of their own. This approval replaces them, so nobody answers the same question twice.
- **One check.** Run the main skill's own finishing check and `detect` together, fix what they find, look once more and stop. A full review by a second skill mostly swaps one taste for another, so bring one in only when the user asks for a second opinion. Treat what it says as comments and fix them within the main skill's rules.

Skill names here are bare. Load them as your skill list spells them, such as `anthropic-skills:impeccable`.

## The floor

impeccable's folder sits beside this skill's folder. When another skill leads the job, use these parts straight from there, because loading the whole skill would start its own process.

1. **Before building,** read `../impeccable/reference/craft-floor.md`. It is one page.
2. **Choose the headline typeface from the subject.** Models reach for the same few faces, and that is the quickest way to spot a generated page. On a website, keep the headline out of Inter, Roboto, Geist, DM Sans, Outfit, Plus Jakarta Sans, Instrument Sans, Space Grotesk, Syne, IBM Plex, Space Mono, Fraunces, Playfair Display, Cormorant, Lora, Crimson, Newsreader and DM Serif, unless the user or the brand asks for one. App screens and long reading pages can use a plain UI face.
3. **After building,** run `sh ../impeccable/scripts/impeccable detect --json` on the HTML and CSS files, and on the page's URL too if it is being served. It catches things the other checks pass, such as an overused typeface or a cream page ground. Only the file run checks typefaces. The URL run reads the rendered page, so believe it when the two disagree about contrast or spacing. One false alarm is common in the files: `gradient-text` on design-taste-frontend's buttons, which is a hover effect.

A small change skips the floor, and a design that stays on the canvas needs only the typeface rule. If impeccable isn't installed, keep the typeface rule and leave out the other two.

## 1. Decide what to deliver

| The user wants | Do this |
|---|---|
| A working website, app or screen | Steps 2 to 5 |
| A small change to an existing screen: a colour, some wording, one button | Edit it directly in the current style, change only what was asked, and look at the screen once. No main skill, drafts or approval |
| Something to look at or choose from: a mockup, a poster, some options | Make it on the Design artifact type and stop. The canvas is the finished work |
| A stand-alone dashboard or report of charts and numbers | The Data artifact type, with the dataviz skill |
| Brand colours, type and component rules written down | The Design System artifact type |
| A design inside a Figma file | The Figma connector's figma-use and figma-generate-design skills |
| A review, an accessibility check, better wording, a component spec or user research | "Reviews, copy and specs" at the end of this file. No main skill, drafts or approval |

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
   - design-taste-frontend: draw three openings with `style.mjs` and `--count 3 --sheet`. Describe the business to it in English even when the site is Korean. It matches English and German words only, and gives every Korean brief the same generic list. It also deals the same four sans faces to every site (Figtree, Instrument Sans, Public Sans, Familjen Grotesk). Judge the layout with the dealt face, then choose the headline face by the typeface rule and refit its size.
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
- Load typefaces with Hangul. The fonts that ship with design-taste-frontend have none, so Korean text silently falls back to whatever the visitor's device has. For body text and app screens, use Pretendard on pages (`https://cdn.jsdelivr.net/npm/pretendard@1.3.9/dist/web/variable/pretendardvariable-dynamic-subset.css`, family `Pretendard Variable`) and Noto Sans KR on the Design canvas, which loads Google Fonts only.
- Give a website's headline its own Hangul face. Pretendard is built on Inter, and a headline in it or in Noto Sans KR looks like every other generated page. Google Fonts has faces with more character: Gowun Batang is bookish, Hahmlet is a sturdy modern myeongjo, Song Myung is traditional, Black Han Sans and Gasoek One are loud, Do Hyeon and Jua come from shop signs. Choose by the subject and not by this order. A myeongjo headline on a cream ground is a habit too.
- Check every syllable of that headline. Most of these faces cover only about 2,350 to 2,800 of the 11,172 syllables, and a missing one drops to another font.
- Give headings a line height of about 1.2 to 1.3 and body text 1.6 to 1.7. Hangul fills its square, so Latin settings look cramped.
- The CSS that `style.mjs` generates (`opening.css`, `menu.css`, `font.css`) outranks a rule on `body`, so make the changes inside it. Put the Hangul family first in each font stack, raise the heading line height from about 1, and turn `overflow-wrap: anywhere` into `break-word`. Left as it is, a squeezed Korean label stacks one syllable per line.
- Break a headline at a phrase. In a `style.mjs` labels file, write the break as `\n` and set `"lang": "ko"`.
- Show emphasis with weight, size or colour. Hangul has no capitals and no true italic.
- Pick one speech level, 해요체 or 합니다체, and keep it on every label, error and button.

## 5. Check once and report

Run `detect` on every finished page, together with the main skill's own check.

| Main skill | Its check |
|---|---|
| design-taste-frontend | `look.mjs index.html --kind <kind> --full`, then open `overview.jpg` and `page.jpg` in `.taste-skill/look/`. Fix every FIX line and judge each REVIEW line |
| impeccable | One round of screenshots at desktop and phone width. Its reviewer and documenter agents are for a full review the user asked for |
| frontend-design | Screenshots at desktop and phone width, judged against the plan |

Look at the pictures yourself. A script can pass a page whose main button is hard to see. Try the page's main action once, with the keyboard too. For a published artifact, use artifact-emulator for the second look, because the real viewer shows widths and font loading that the script doesn't.

Then report briefly: what was made and where it is, the main skill and the draft it followed, anything the check left open and why, and what the user still has to supply, such as photos, prices or an address.

## Reviews, copy and specs

These jobs look at a design or describe one, so there is no page to build and steps 2 to 5 don't apply. impeccable takes what it can measure in code or edit in place. The Design plugin takes what starts from Figma or a picture, and what impeccable has no playbook for.

| The user wants | impeccable | Design plugin |
|---|---|---|
| A design review | `critique`, for a page, a URL or code | design-critique, for a Figma file, a screenshot or a mockup |
| An accessibility check | `audit`, for a page or code | accessibility-review, for a Figma file or a picture |
| Interface wording | `clarify`, to improve words already on a page | ux-copy, to offer choices for a new label or message |
| A design system | `extract` or `document`, to pull tokens and components out of code | design-system, to document one component or check names across a system |
| A spec for developers | None | design-handoff |
| User research | None | user-research for the plan, research-synthesis for the results |

- **Use one side for each job.** Running both gives the user two lists that disagree.
- **Run `critique` in one pass.** It asks for two separate agents. Use them only when the user wants a deep review. Otherwise read the design first, run `detect` second, and say in one plain sentence that it was a single pass, in place of its DEGRADED banner. End with the few fixes that matter most and offer to make them, in place of its closing questions.
- **Correct one rule in accessibility-review.** It lists a 44px touch target under AA, but that is an AAA rule. AA asks for 24px, from WCAG 2.2 on.
- **If the Design plugin is off,** impeccable takes the first four rows. The last two need no skill.
