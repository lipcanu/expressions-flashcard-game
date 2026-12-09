# Spanish Expressions Card Game

A single-file flashcard quiz to memorise Spanish idiomatic expressions. Opens directly in a browser — no build tools, no npm, no framework.

## Deliverable

One file: `index.html`. All data is embedded inline as a JS array (parsed from `expressions.csv` at build time). No runtime fetches.

## Data source

`expressions.csv` — header + one row per card, 11 columns (batch 1 = 62, batch 2 = 28, total 90):

| column | used in game? |
|---|---|
| `batch` | yes — level the card belongs to: `1` = **Nivel B2**, `2` = **Nivel C1**. The player picks Todos / Nivel C1 / Nivel B2 on the start screen. Embedded as a numeric `"batch"` field in each `EXPRESSIONS` entry |
| `type` | yes — `refrán` / `locución` / `frase hecha`, shown in the meta strip after answering. Embedded as `"type"` |
| `register` | yes — `neutro` / `coloquial` / `vulgar` (a card joining variants takes the strongest), shown in the meta strip after answering (`neutro` is not shown). Embedded as `"register"` |
| `expression` | yes — shown as the question |
| `meaning_en` | **no** — never shown to the player |
| `meaning_es` | yes — the correct answer |
| `example_es` | yes — revealed after the player answers |
| `highlight` | yes — the exact substring of `example_es` that is the expression as used in that sentence (e.g. `Metí la pata`); marked in the example. Must occur verbatim in `example_es`. Embedded as `"highlight"` |
| `distractor_1/2/3` | yes — the three wrong options |

Some rows use RFC-4180 quoting (commas inside fields). Use Python's `csv` module (not naïve `split(',')`) if re-embedding. Embedded entry key order: `batch, type, register, expression, correct, example, highlight, distractors`.

## Game mechanics

- Start screen: title **«¿Te sabes las expresiones?»** (no description text), then the **level picker** (Todos / Nivel C1 / Nivel B2 — Todos is first and selected by default), then the three session modes. Selection is kept when returning to the start screen. A level with 0 cards is disabled; session counts update for the selected level. No type filter.

- Deck shuffled at the start of each session (Fisher–Yates).
- One card at a time: expression in large text, four answer buttons (1 correct + 3 distractors, shuffled).
- On answer: correct → green button + confetti burst; wrong → red button, correct button highlighted green.
- Example sentence revealed after every answer **directly under the expression, above the answers**, with the `highlight` span marked, plus the type/register meta strip. If the player had scrolled down to answer and the example would be above the screen, the page smooth-scrolls it back into view.
- "Siguiente →" lives in a **bar fixed to the bottom of the screen** (`#nextBar`, outside `<main>` because the views' fade-in transform would trap a fixed child). It slides up from the bottom at the end of the reveal sequence and hides on the next card / view change. `position: fixed` tracks the visible viewport, so mobile browsers keep it above their own bottom toolbar without per-browser code; `env(safe-area-inset-bottom)` (with `viewport-fit=cover`) clears the iPhone home indicator. During the quiz (`body.in-quiz`) `<main>` gets 96px more bottom padding (the bar's height) so the bar never covers the last answer or the footer. Also triggered by Enter/Space.
- Advancing to the next card scrolls the page back to the top instantly.
- Keyboard: 1–4 to pick an answer, Enter/Space to advance, Enter/Space on the results screen to go back to the start screen. The start screen has **no custom shortcuts** — it is plain keyboard-navigable: Tab moves level picker → mode buttons, arrow keys change the level inside the picker (radiogroup with roving tabindex), Enter/Space activates. Buttons show a 3px blue `:focus-visible` ring. On buttons with a hard shadow (mode buttons, answers, home, `.btn`) the ring is a `::after` drawn around the face **and** its shadow, 2px clear on every side, so it never touches the shadow or the next button.
- Footer (`.site-footer`, last thing in `<main>`): one centred line «Crafted by Diana Lipcanu», the name a link to https://dianalipcanu.com styled like the example highlight (Archivo 700, 3px blue underline). Shown on every screen, at the foot of the page (`<main>` has 24px bottom padding); hidden only when the page is framed (the portfolio's gallery embeds it).
- End screen: final score + %, title and badge icon based on % (< 50% / 50–80% / ≥ 80%), "Jugar de nuevo" reshuffles, list of missed expressions to review.

## UI / style rules — "Bauhaus poster" theme

Editorial Bauhaus look: cream dotted paper, thick black outlines, hard black offset shadows, primary-colour blocks.

### Colour rule

- **Yellow = action.** Primary buttons (`Siguiente`, `Jugar de nuevo`), the home button and the card header strip.
- **Red as composition accent:** besides "wrong", red is used for the card's top-right corner block, the bottom-left circle, and the meta strip's end block on `vulgar` cards.
- **Blue = info / selection.** `¿QUÉ SIGNIFICA?` tag, selected level segment, answer number circles, progress fill, "Ejemplo de uso" header box, highlight underline, meta-strip end block, stats-bar offset shadow, results badge and % box.
- **Green = correct, red = wrong.** Used only for answer states and the stats-bar icons.
- **Vulgar = "spicy".** The `vulgar` register cell is inverted (black bg, white text, no icon), and the meta strip's end block turns from blue to **red** (40px wide) with a white **pepper** icon.
- **Exception:** start-screen mode icons use a Bauhaus shape set — Sesión rápida = blue circle, Sesión media = red square, Sesión completa = yellow square.

### Rules

- **4px grid.** Every spacing and sizing value — padding, margin, gap, offsets, positions, element/icon sizes — is a multiple of 4px. Exempt: border widths (2.5px / 3px), hard shadows (4 / 5 / 7px), text metrics (letter-spacing, underline offset/thickness) and confetti pieces. Where a 5px CTA shadow would make a box look unbalanced, compensate on the grid (e.g. the next bar: 16px above the button, 20px below it, so the gap under the shadow is ~15px).

- **No emojis anywhere.** Use [Lucide](https://lucide.dev) icons inlined as SVG (no CDN script tag — paste raw SVG markup so the file works fully offline). Only exception: the `pepper` icon from [Tabler Icons](https://tabler.io/icons) (MIT, same 24px outline style), because Lucide has none.
- **No app title/header.** Quiz views start directly with the progress bar.
- **No page-corner/background decorations** (no floating shapes on the page). The dotted paper is the only background texture. The only decoration is the card's red circle (see Card).
- Fonts (Google Fonts): **Fraunces 900** for headings, the expression and mode names (sentence case, never uppercase); **Archivo** 400/600/700 for body and answers; **JetBrains Mono** 400/700 for small labels, counts, score, stats and buttons. Body paragraphs are never uppercase.
- Page background: `--paper` with a 14px dot grid (`radial-gradient` dots only — no lighting gradients).
- Card: `--sheet`, 3px black border, `border-radius: 6px`, `7px 7px 0 0` black shadow, and a **12px yellow strip** across the top ending in a **64px red block in the top-right corner**, separated by a 3px black line (`.card::before`). A **red circle** (120px, 96px on mobile, black border) peeks out from behind the bottom-left corner (`.card::after`, `z-index: -1`) to balance the red corner diagonally.
- Level picker: one **joined segmented bar** (white, 2.5px black border, `border-radius: 4px`, `4px 4px 0 0` shadow on the whole bar; segments divided by black lines). Each segment: Fraunces name + mono count — `90 expresiones` on wide screens, `90 expr.` at ≤420px. Selected = blue bg, white text. Hover on unselected = `--paper` bg. Disabled = hatched, faded.
- Raised elements (answers, mode buttons): white, 2.5px black border, `border-radius: 4px`, `4px 4px 0 0` black shadow. Hover lifts 1px; press translates onto the shadow (shadow collapses to 0).
- Answer numbers: all identical — **blue circle** (32px), black border, white mono digit.
- Answer layout: flex row, `align-items: flex-start`, padding `12px 20px 12px 12px` (`12px 16px 12px 12px` at ≤420px), gap 16px (12px at ≤420px). The text has `margin-top: calc((32px - 1.35em) / 2)` so its first line is centred on the number: one-line answers have equal space above and below. Answers that wrap get `.multi` (set by a `ResizeObserver` on each `.text`, so it follows resizes and font loading): the text drops its margin and the circle gets `margin-top: 5px`, so the circle's top lines up with the first line's cap height.
- Answers are spaced **20px apart** so the reveal marks (~12px outside the top-right corner) don't overlap the answer above.
- Correct reveal: `--green` bg, white text. Wrong reveal: `--red` bg, white text. The number circle turns white. Unchosen answers fade to 45% and drop onto their shadow.
- Reveal mark: white circle with black border pinned ~12px outside the top-right corner; check icon green, x icon red.
- Primary CTA (`.btn`): yellow bg, black text, mono uppercase, `5px 5px 0 0` black shadow, fixed `height: 56px` (padding `0 24px`). Full width inside the results card; in the quiz it is full width (max 480px, centred) inside the fixed bottom bar.
- Next bar: plain off-white (`--sheet`, same as the card) background, 3px black top border, `16px 20px 20px` padding (`16px 16px 20px` at ≤420px), bottom plus the safe-area inset — 16px above the button, 20px below its face so the space under its 5px shadow matches the top.
- Home button (`#homeBtn`, left of the progress bar): 56×56 yellow square (same height as the CTA, finger-sized), 2.5px black border, `border-radius: 4px`, `4px 4px 0 0` shadow, 24px Lucide `house` icon, `aria-label="Volver al inicio"`. Goes straight back to the start screen (no confirmation — sessions are short), scrolled to the top; the level selection is kept.
- Top row (`.topbar`, padding `4px 0 16px`): flush with the card — the home button's left edge and the progress box's right edge line up with the card's (and the Siguiente button's) faces; shadows hang outside. Gap 20px = 16px clear after the home button's 4px shadow; the progress box is centred on the home button's face.
- Progress bar + score: **one joined 32px-tall box** (`.progress-group`, black border, no shadow) — white progress track on the left, black score box on the right, split by a single black line. Fill is **diagonal blue stripes** with a black right edge; the fill is `content-box` so at 100% its edge line is clipped and never doubles the divider.
- Score: mono text, white on **black** (`--ink`, like the stats bar), `0 12px` padding.
- Stats bar: black rectangle with white mono text and a blue offset shadow, overlapping the card top edge (negative `margin-bottom`, `z-index`). Green circle around the check, red circle around the X.
- Prompt `¿QUÉ SIGNIFICA?`: small blue mono tag, left-aligned.
- Expression: Fraunces 900, left-aligned, `clamp(1.4rem, 4.8vw, 1.9rem)` so long multi-variant expressions stay compact on small phones. Wrapped in large blue Spanish comillas `« »` (CSS `::before`/`::after`, 1.45em, `line-height: 0` so they don't push line spacing).
- Reveal block (shown after answering, one Mondrian-style stack of joined boxes sharing borders, no shadow):
  - **Header row**: small blue box, white mono uppercase `Ejemplo de uso`, followed by an empty white box filling the rest of the width (`.example-top-fill`), so the top row spans the full block. Sits on top of the example box (no bottom border).
  - **Example box**: white, black border, `16px` padding. No blue left bar and no inline label. The `highlight` span is a `<mark class="hl">`: Archivo 700, 3px blue underline (offset 3px), no background. It is a button (`role="button"`, `tabindex=0`, `aria-label="Ver la respuesta correcta"`, pointer cursor, underline thickens on hover): tap / Enter / Space → if the correct answer is not fully visible above the Siguiente bar, it smooth-scrolls to 16px from the top of the screen (as far as the page allows); once scrolling stops, the correct answer **nudges** — lifts to `translate(-4px,-4px)` with an `8px 8px` shadow and back, twice (360ms each). Enter/Space on it does not advance to the next card.
  - **Meta strip** directly under it (no top border): white cells with mono uppercase values — type (wider cell), then register (omitted for `neutro`; `vulgar` = black cell with white text) — closed by a 16px blue block on the right (on `vulgar` cards: 40px red block with a 20px white pepper icon). No "Tipo/Registro" labels.
- Results screen (left-aligned): badge circle + title on one row; then a joined **score block** — white box with the big serif `n / N` and a blue box with the `%` — sharing one black border and shadow; then the full-width "Jugar de nuevo" button and the missed-expressions list, headed «Repasa estas expresiones» in Fraunces 900, 1.25rem, sentence case (a title, not a mono eyebrow). Missed cards are **flat Mondrian blocks** — not clickable, so no shadow and square corners: white, black border; expression row (Fraunces 900, `12px 16px`) separated by a black line from a definition row made of a blue `DEF.` cell (white mono uppercase, black right border, label sharing the definition's first-line height) and the definition text (`12px 16px`). No motivational description text.
- Confetti colours: blue, yellow, red, green, black.
- All transitions 150–250 ms ease-out.
- **Reveal sequence** after answering (delays from the click, each step ≤250 ms):
  1. 0 ms — answers turn green / red (reveal marks pop).
  2. 150 ms — the reveal block opens (height).
  3. Each box is **painted in** with a `clip-path` wipe (`.paint`, 250 ms, `cubic-bezier(.6,0,.2,1)`, delay via `--d`): 250 ms example box (from left) → 450 ms type cell (from left) → 550 ms register cell (from right) → 700 ms blue header (from left) + end block (from right) → 850 ms white header filler (from right).
  4. 900 ms — the Siguiente bar slides up from the bottom (hiding is instant).
  `prefers-reduced-motion` drops all durations and delays. Because each box is clipped separately, every box in the stack owns its full border and neighbours overlap by `-2.5px`.
- Mobile-friendly: max-width 520px container, large tap targets.

### Theme tokens (CSS vars in `:root`)

| Var | Value | Use |
|---|---|---|
| `--paper` | `#F2EBDA` | page bg (with dot grid) |
| `--sheet` | `#FFFBF1` | card bg |
| `--surface` | `#ffffff` | answers, buttons, example, progress track |
| `--ink` | `#141414` | text, all borders, all hard shadows |
| `--muted-ink` | `#555` | secondary text |
| `--blue` / `--blue-light` | `#2447B8` / `#3b5fd6` | info colour / progress stripe |
| `--yellow` | `#F2C230` | action colour |
| `--green` | `#1E9E55` | correct |
| `--red` | `#D8392B` | wrong |
| `--border` | `2.5px solid var(--ink)` | standard border |
| `--shadow` | `4px 4px 0 0 var(--ink)` | raised elements |
| `--shadow-lg` | `7px 7px 0 0 var(--ink)` | card |
| `--serif` / `--sans` / `--mono` | Fraunces / Archivo / JetBrains Mono | font stacks |

## Current quiz UI layout (top → bottom)

```
[home] [progress bar (blue stripes on white track) ←——|score: n / N]   ← one joined box
                  [black bar: ✓ count | ✗ count]   ← overlaps card top
[card (yellow strip on top, red top-right block, red circle behind bottom-left):
  [¿QUÉ SIGNIFICA?]   ← blue tag
  <expression text>   ← Fraunces serif
  [EJEMPLO DE USO|          ]              ← blue header box + empty box, hidden until answered
  <example sentence, highlight underlined>
  [LOCUCIÓN | COLOQUIAL |▌]                ← meta strip, blue end block
  [btn 1] [btn 2] [btn 3] [btn 4]   ← white, black border, blue number circles
]
[fixed bottom bar: SIGUIENTE →]   ← yellow, shown after answering
```

## Score / progress semantics

- N = session deck size (5, 10, or all cards in the selected level; capped by the deck size).
- Progress bar fills by 1/N **as soon as the player answers** (correct or not).
- Score counter shows `(correct + wrong) / N` — total **answered**, matching the progress bar.
- Stats bar shows running correct and wrong counts with check/x Lucide icons inside coloured circles.

## Tech constraints

- Vanilla HTML + CSS + JS only. No libraries (Google Fonts CSS link is fine).
- All data hardcoded in the `<script>` block as a `const EXPRESSIONS = [...]` array.
- Single `index.html` — no other output files.

## Repository & deployment

- Remote: `https://github.com/lipcanu/expressions-flashcard-game.git` (default branch: `main`)
- Live URL: https://dianalipcanu.com/expresiones — hosted by the portfolio repo (`diana-portfolio-v2`), which serves a copy of `index.html` from `static/expresiones/`. After changing the game here, run `pnpm sync:expresiones` in the portfolio repo and commit there. GitHub Pages is turned off.
- `<head>` has a description and a canonical link to the live URL.
- **Never push to GitHub without explicit confirmation from Diana.**
- Tracked files: `index.html`, `expressions.csv`, `CLAUDE.md`, `README.md`.
