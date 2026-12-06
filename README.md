# Spanish Expressions Flashcard Game

A single-file flashcard quiz to memorise Spanish idiomatic expressions (90 so far). Pure HTML/CSS/JS — no build tools, no dependencies.

**Play it:** https://lipcanu.github.io/expressions-flashcard-game/

## How it works

- Pick a level (Todos, Nivel C1 or Nivel B2) and a session length, then the deck is shuffled.
- Each card shows an expression in Spanish; pick the correct meaning from four options.
- Answer with mouse or keyboard (`1`–`4` to choose, `Enter`/`Space` to advance).
- After each answer, an example sentence is revealed with the expression marked, along with its type (refrán, locución, frase hecha) and register (coloquial, vulgar).
- Final score at the end, plus a list of the expressions you missed; play again to reshuffle.

## Files

- `index.html` — the entire game (UI, logic, and embedded expression data).
- `expressions.csv` — source data, used at authoring time to regenerate the embedded array.
- `CLAUDE.md` — design spec and theme tokens.

## Running locally

Just open `index.html` in any modern browser. No server required.
