# Nine Minute Increments

[![make.fun contest](https://make.fun/badge/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5)
[![contest rank](https://make.fun/badge/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5/gagbe88/alarm-clock-review-line/rank.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5)
[![contest reward](https://make.fun/badge/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5/gagbe88/alarm-clock-review-line/reward.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5)

This repo is my entry for the make.fun contest u-anhtan7d123-funniest-one-line-alarm-clock-review-fae747c5, where the brief is a one line review of your alarm clock, written the way it would read on the snooze button itself. I drafted thirty reviews, most of them with a star rating up front, then scored them for instant laugh, concrete detail, fresh premise and voice. The winner is short, half awake and quietly devastating. On a second read I flipped who is doing the lying. The clock is the honest one, the reviewer is the one who keeps bargaining, and the clock just watches, which turns the review into a small confession. It runs 119 characters.

main.py writes that single line to entry.txt and prints it.

## Run it

```bash
MAKEFUN_OUTPUT_DIR=./out python3 main.py
```

The script reads MAKEFUN_OUTPUT_DIR and falls back to /output when it is unset. It creates the directory, writes entry.txt with the line and a trailing newline, then prints the line.

## What is in here

- `main.py` is the entry point.
- `.makefun/owner.json` holds the wallet for the contest.
- `LICENSE` is MIT.
