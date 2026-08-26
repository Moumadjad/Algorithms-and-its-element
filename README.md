# Sentence Analysis

Pseudocode algorithm ([Algorithms and its element.algo](Algorithms%20and%20its%20element.algo)) that reads a sentence one character at a time and reports its length, word count, and vowel count.

## What it does

The algorithm reads characters one by one until it encounters a `.` (period). While reading, it:

- Counts every character read (`length`)
- Counts the start of each new word — a non-space character immediately following a space, or the first character of the sentence — using an `inWord` flag (`words`)
- Counts every vowel, both lowercase and uppercase (`vowels`)

Once the terminating `.` is reached, it adds 1 to `length` to account for the period itself, then prints all three counts. `words` needs no such correction: because it counts word *starts* rather than the spaces between them, the last word is already included.

### A couple of assumptions to keep in mind

- Words are separated by a single space — no double spaces, tabs, or stray leading/trailing spaces.
- The sentence always ends with a `.`, which is how the algorithm knows to stop reading.
- A word gets counted the moment its first letter shows up (right after a space, or at the very start) — not at the space before it. That's why there's no extra `+1` needed for the last word.

## How to run

This file is pseudocode, not an executable program — it describes the algorithm's logic rather than code in a specific language. To use it:

- Trace it by hand with a sample sentence to verify the logic, or
- Translate it into a programming language (e.g. Python, JavaScript) that implements the same `Read`/`While`/`If`/`Print` steps.

## Expected input format

A sentence made up of characters entered one at a time, ending with a period (`.`). For example:

```
The quick brown fox jumps.
```

The period is required — it is the loop's only exit condition, so input without a trailing `.` never terminates.
