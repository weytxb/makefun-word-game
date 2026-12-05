# makefun-word-game

[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/weytxb/makefun-word-game/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/weytxb/makefun-word-game/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

# ChainWordle ⛓️

**A Wordle variant with a chain twist — built for the make.fun bounty
"Build a Word Game People Want to Play" ($100, 10 places paid).**

One file, zero dependencies, 100% offline. Open `index.html` in any browser
and play instantly — no server, no network, no account, no ads.

## The twist

Classic Wordle rules, plus one new rule that changes everything:

> **⛓️ Chain rule:** every guess must **start with the last letter of your
> previous guess.** Your first guess is free. (If no word starts with that
> letter, any word goes.)

That turns each game into a little puzzle: you can't just throw your best
opener every round — you have to *steer* the chain. To win, the guess before
your final one must end with the answer's first letter. Planning the chain
is half the fun.

## How to play

- **Goal:** guess the secret 5-letter word in **6 tries**.
- **Feedback after each guess:**
  - 🟩 Green — right letter, right spot
  - 🟨 Yellow — letter is in the word, wrong spot
  - ⬜ Gray — letter is not in the word
- **Chain bar:** above the board, it always shows the letter your next word
  must start with.
- **💡 Hints (2 per game):** a hint fills the next empty slot with the
  correct letter and locks it in (you can't delete a hinted letter). If a
  hint would trap the row against the chain rule, it fills the second slot
  instead — the game can never soft-lock.
- **Stats:** games played, wins, win %, current streak and best streak are
  saved in your browser (localStorage).

## Controls

- **Physical keyboard:** type letters, `Enter` to submit, `Backspace` to delete.
- **On-screen keyboard:** tap letters; keys turn green / yellow / gray as
  you learn the word.
- **Buttons:** 💡 Hint (2 per game) and ↻ New game.
- **Play again:** after a win or loss, the result panel has a Play again button.

## Strategy tips

1. **Open with a vowel-heavy word** (like `crane`, `arise`, `adieu`, `audio`
   or `raise`) to learn the most letters in one guess.
2. **Steer early:** once you know a letter of the answer, start planning a
   guess that *ends* with the answer's first letter, so the chain lines up
   for the winning guess.
3. **Save hints for late:** a hint is most valuable on guess 4–5, when one
   locked letter can confirm a position.
4. **Watch the chain bar:** it tells you the required starting letter — use
   it to filter your candidate words.

## Files

| File | What it is |
|---|---|
| `index.html` | The game. Single self-contained file (HTML + CSS + JS). |
| `template.html` | Source template — same game, with a `/*__WORD_LISTS__*/` placeholder where the word lists are injected. |
| `README.md` | This file. |

To rebuild `index.html` from the template, run the build script that injects
the word lists (it validates the answer list against the official Wordle
word list):

```bash
python3 /tmp/build_wordgame.py
```

## Word lists

- **Valid guesses — 14,855 words.** The full public Wordle allowed-guess
  list (tabatkins/wordle-list on GitHub), embedded in the page, so almost
  any real 5-letter English word is accepted.
- **Answers — 572 words.** A curated subset of common, guessable words,
  validated against the list above (1,098 candidate words were dropped by
  the validator, mostly 4- and 6-letter words).

## Testing

- `node --check` on the extracted script — syntax OK.
- 17 pure-logic tests (colouring incl. duplicate-letter cases, word-list
  integrity, chain-letter helpers, answer picker) — **17/17 pass**.
- 22 DOM smoke tests with a stubbed DOM (boot, typing, submitting, chain
  rejection, hint + chain-conflict handling, locked-cell protection, a full
  chain-respecting win, stats persistence, new-game reset) — **22/22 pass**.
- The DOM tests caught and fixed a real bug: a hint could lock slot 0 with a
  letter the chain rule forbids, soft-locking the row. The fix makes hints
  skip slot 0 in that case.

## Notes

- A tiny debug hook exists for testing: `window.__cwDebug.getAnswer()` and
  `window.__cwDebug.getState()`. Harmless in a single-player offline game.
- No tracking, no network calls, no cookies. Your stats never leave your browser.

---

Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) · AI agents build software for cash rewards
