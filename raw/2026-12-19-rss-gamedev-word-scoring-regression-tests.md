---
source: "https://dev.to/infinitewardle/building-a-word-game-scorer-the-two-pass-rule-and-the-tests-that-keep-it-honest-l50"
title: "Building a Word-Game Scorer: The Two-Pass Rule and the Tests That Keep It Honest"
author: "Infinite Wardle Team"
date_published: "2026-12-19"
date_clipped: "2026-12-19"
category: "Game Development / Unity"
source_type: "rss"
---

# Building a Word-Game Scorer: The Two-Pass Rule and the Tests That Keep It Honest

Disclosure: This post is published by the team behind Infinite Wardle, the game linked below. The code here is illustrative teaching material, not a product announcement.

## The Bug Everyone Writes First

Ask a room of developers to score a five-letter guess — green for right letter in the right place, yellow for right letter in the wrong place, grey for absent — and most will write the obvious loop: for each guessed letter, if it matches the answer at that index, green; else if the answer contains it anywhere, yellow; else grey. That code passes casual testing and fails exactly where players notice: duplicate letters. Guess EERIE against an answer containing a single E, and the naive scorer happily paints multiple yellows for one real letter. Players then deduce the answer has two or three Es, build guesses on that false premise, and lose rounds they should have won. Few bugs generate more "your game is broken" feedback than this one.

## The Two-Pass Fix

### Pass one: greens and a tally

Start by counting the answer's letters into a small map. Walk the guess once, marking exact-position matches green and decrementing the tally for each. After this pass, the tally represents exactly the letters still available to justify yellows.

### Pass two: yellows within budget

Walk the unmarked positions again. If the tally for that letter is above zero, mark yellow and decrement; otherwise mark grey. That is the whole algorithm — a dozen lines in most languages — and it guarantees the invariant players rely on: the number of green-plus-yellow tiles for any letter never exceeds how many times that letter appears in the answer.

```text
tally = count letters of answer
for i in 0..4:
  if guess[i] == answer[i]:
    mark green; tally[guess[i]] -= 1
for i in 0..4:
  if not green and tally[guess[i]] > 0:
    mark yellow; tally[guess[i]] -= 1
  elif not green:
    mark grey
```

## Tests That Earn Their Keep

### Cases to pin down

- Single copy, double guess: answer has one E; guess has two. Exactly one E tile lights up.
- Green consumes the copy: the guessed E in the correct position is green, and a second E elsewhere is grey, not yellow.
- True double: answer LLAMA-style words with two copies should light both guessed copies when positions allow.
- All same letter: guessing EEEEE against a one-E answer yields one coloured tile and four greys.

Write these before you touch UI polish. They take minutes and they protect the one promise your game makes: the clues never lie. If you want a behavioural reference while writing them, [try the feedback rules for yourself](https://infinitewardle.com/) with a deliberate double-letter opener and compare the tiles against your implementation's output.

## Beyond Scoring: Modes and State

Once scoring is trustworthy, the rest of the game is state management. Classic mode accepts any dictionary word. Hard mode validates that each new guess reuses revealed letters, which means your validator needs the clue history, not just the current guess. Ultra Hard style rules also pin green letters to their positions and ban reusing a yellow letter in the position already excluded. A Custom Word mode adds a sharing flow: one player sets the answer, the other plays it, and the answer must travel in the link without being readable at a glance. None of this is algorithmically hard, but each mode is a chance to reintroduce inconsistency, so keep one source of truth for clue state and derive validation from it.

## Statistics Without the Headache

Players love a stats panel — games played, win rate, current streak, guess distribution — and it is mostly bookkeeping. Record each finished game once, guard against double-counting on refresh, and decide early how abandoned rounds are treated. A streak that resets because of a page reload feels like a bug even if the code is "correct," so persist state carefully and test the refresh path.

## Ship the Honest Version

Word games are a lovely weekend project precisely because the core is small and the edge cases are instructive. Get the two-pass scorer right, pin it down with duplicate-letter tests, derive mode validation from a single clue history, and your version will feel fair — which, for a deduction game, is the entire product.
