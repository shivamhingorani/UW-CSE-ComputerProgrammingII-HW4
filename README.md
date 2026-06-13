# Assignment 4 — Evil Hangman

**Course:** CSE 143: Computer Programming II  
**Institution:** University of Washington  
**Language:** Java

---

## Overview

Implements a "cheating" variant of Hangman in which the program defers its word choice for as long as possible. Rather than picking a target word upfront, the manager groups its remaining candidate words into families keyed by the pattern each would produce given the player's guess — then picks the largest family, maximizing difficulty.

### How It Works

`HangmanManager` maintains a `Set<String>` of candidate words. On each guess:

1. Partition candidates into a `Map<String, Set<String>>` where each key is the pattern produced by the guessed letter (e.g., `"- - e -"` for a 4-letter word with `e` in position 3).
2. Select the pattern whose family is largest. Ties are broken by choosing the pattern with fewer revealed letters (hardest for the player).
3. Update the candidate set to only the words in that winning family.
4. Record the guess as correct or incorrect based on whether the chosen pattern reveals the letter.

The game ends when the player runs out of guesses or the pattern contains no dashes (word fully revealed).

### Key Methods

| Method | Description |
|---|---|
| `HangmanManager(Collection<String> dictionary, int length, int max)` | Filters dictionary to words of given length; sets max wrong guesses |
| `words()` | Returns the current candidate set |
| `guessesLeft()` | Remaining incorrect guesses allowed |
| `guesses()` | Letters guessed so far |
| `pattern()` | Current display pattern (dashes and revealed letters) |
| `record(char guess)` | Updates state by partitioning families and selecting the largest |

---

## Repository Structure

```
(4) Evil Hangman/
├── README.md       ← you are here
└── src/            ← private submodule (source code + test suite + score report)
```

> **Academic integrity:** Source code is kept private to protect UW CSE 143 course materials. Contact me directly for access.
