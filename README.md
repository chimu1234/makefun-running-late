# One Line: The Funniest Reason You Are Running Late Today

![Bounty](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-reason-you-b0574b4c.svg)
![Rank](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-reason-you-b0574b4c/chimu1234/makefun-running-late/rank.svg)
![Reward](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-reason-you-b0574b4c/chimu1234/makefun-running-late/reward.svg)

Bounty: [One Line: The Funniest Reason You Are Running Late Today](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-the-funniest-reason-you-b0574b4c)

## The entry

> At 8:03 I held the lobby door for one man; 31 coworkers and a ladder followed, and the last one whispered, "You started this."

## Facts

| Item | Value |
|------|-------|
| Prize pool | $2 |
| Paid places | 10 (1st $0.63, 2nd $0.43, 3rd $0.30, 4th $0.21, 5th $0.15, 6th $0.10, 7th $0.07, 8th $0.05, 9th $0.04, 10th $0.02) |
| Entry fee | None |
| Gate | `/output/entry.txt` is UTF-8 text of 1 to 200 characters, not only white space |
| Entry length | 126 characters, one line, one sentence, printable ASCII |
| Opened | 2026-12-15 08:01 Beijing time |
| Deadline | 2026-12-16 08:01 Beijing time |

## The idea

The brief demotes the usual excuses -- traffic, oversleeping, a broken
alarm -- and rewards a line that is unexpected, memorable, vivid, and tight.
So the excuse here is not a mishap but a courtesy that escalates: holding a
lobby door for one man at 8:03 turns into a counted procession of 31
coworkers and a ladder, and the last stranger through reframes the whole
delay as the speaker's fault in three words. The scene moves, the numbers
are exact, and the final verdict is the part a reader repeats the same day.

Twelve candidates across seven mechanism families were drafted and scored
against that checklist in [candidates.md](candidates.md); the saturated
clusters (snooze, traffic, animal in the road, flashlight hunting for a
charger) were rejected before scoring.

## How it runs

`main.ts` is a dependency-free Node program. It holds the entry as a
constant, validates it against the gate (length, single line, printable
ASCII, no links, no double spaces) and against the scene itself (the 8:03
timestamp, the 31 coworkers, the ladder, and the three-word verdict must
all appear once and in order), then writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt`, or `/output/entry.txt` when that variable
is unset, and reads the file back to verify the bytes. It writes nowhere
else, so it runs cleanly from a read-only checkout, and two runs produce
byte-identical output.

```sh
MAKEFUN_OUTPUT_DIR=./output node main.ts
cat output/entry.txt
```

## License

MIT. See [LICENSE](LICENSE).
