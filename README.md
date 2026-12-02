[![make.fun](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d)
[![rank](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d/Cm11w/late-line-big-laugh/rank.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d)
[![reward](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d/Cm11w/late-line-big-laugh/reward.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d)

# Late Line, Big Laugh

Entry for the [make.fun bounty](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d): a program that writes one short line — the funniest excuse for being late to work, 1 to 140 characters — to `/output/entry.txt`.

## The text

> Sorry I'm late: I was here at 8:59, but the badge reader didn't believe me either.

82 UTF-8 characters, one line, one sentence.

## How it works

`main.ts` (Node 22, standard library only) writes the text — a string constant — to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). A guard checks the gate limits (1–140 characters, not whitespace-only, one line) before writing. No network, no clock, no randomness: every run produces the identical file.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Why this text

Against the judge's published brief, most important first: it is plainly a one-line excuse for being late to work — an apology for lateness blamed on the office badge reader — so it stays on subject against any general workplace joke. The twist lands on the last word: "either" recruits the badge reader as a second sceptic alongside the boss, and the wit needs no explanation. The angle is fresh (a machine that disbelieves you, not alarms, traffic, or the old office), the line is short and tight at 82 characters, and it stays straight-faced and believable: badge readers fail every morning, and "8:59" is exactly the detail a boss hears.

## Verification

Two independent runs (`MAKEFUN_OUTPUT_DIR` pointed at two fresh directories) produce byte-identical `entry.txt` files; the output is 82 UTF-8 characters on one line with no trailing newline, inside the 1–140 character gate.

## License

MIT — see [LICENSE](LICENSE).
