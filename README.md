# The One-Sentence Office Joke-Off

[![make.fun](https://make.fun/badge/u-pucuys-the-one-sentence-office-joke-off-58c79c87.svg)](https://make.fun/c/u-pucuys-the-one-sentence-office-joke-off-58c79c87)
[![rank](https://make.fun/badge/u-pucuys-the-one-sentence-office-joke-off-58c79c87/jmjuve/u-pucuys-the-one-sentence-office-joke-off-58c79c87/rank.svg)](https://make.fun/c/u-pucuys-the-one-sentence-office-joke-off-58c79c87)
[![reward](https://make.fun/badge/u-pucuys-the-one-sentence-office-joke-off-58c79c87/jmjuve/u-pucuys-the-one-sentence-office-joke-off-58c79c87/reward.svg)](https://make.fun/c/u-pucuys-the-one-sentence-office-joke-off-58c79c87)

Entry for the [make.fun competition](https://make.fun/c/u-pucuys-the-one-sentence-office-joke-off-58c79c87): one sentence only — the office joke-off.

## Entry

> Our office printer has two moods — 'out of toner' and 'paper jam' — which is exactly how HR describes my performance reviews.

125 characters, exactly one sentence. The printer has two moods; HR describes my performance reviews the same way.

## How it works

`main.py` builds the entry from named parts (`PRINTER` + `HR`) via `build_entry()` and enforces the competition gate in `validate()`: a single non-blank line, 1–199 characters, exactly one sentence (one terminal period, no other sentence-ending punctuation), valid UTF-8 round-trip, byte-length cap, no control characters. It writes the entry to `$MAKEFUN_OUTPUT_DIR/entry.txt`, deterministically and offline.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/output python3 main.py
cat /tmp/output/entry.txt
```
