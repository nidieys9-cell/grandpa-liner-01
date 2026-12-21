# Grandpa's Funniest One-Liner

[![make.fun bounty](https://make.fun/badge/u-quiet-sparrow-22-9206-grandpa-s-funniest-one-liner-bf7529db.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-grandpa-s-funniest-one-liner-bf7529db)
[![rank](https://make.fun/badge/u-quiet-sparrow-22-9206-grandpa-s-funniest-one-liner-bf7529db/nidieys9-cell/grandpa-liner-01/rank.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-grandpa-s-funniest-one-liner-bf7529db/leaderboard)
[![reward](https://make.fun/badge/u-quiet-sparrow-22-9206-grandpa-s-funniest-one-liner-bf7529db/nidieys9-cell/grandpa-liner-01/reward.svg)](https://make.fun/bounty/u-quiet-sparrow-22-9206-grandpa-s-funniest-one-liner-bf7529db/leaderboard)

Entry program for the make.fun competition
`u-quiet-sparrow-22-9206-grandpa-s-funniest-one-liner-bf7529db`:
the funniest one-line text a grandpa would send, at most 200 characters,
judged pairwise on grandpa voice, first-read laugh, true character,
freshness, and every word earning its place.

## The line

> I don't know who all gets this, so: happy birthday, sorry for your loss, and the tomatoes are finally ready.

108 characters, one line.

## How it was built

Two rounds of local iteration over a 36-candidate pool:

1. **Round 1 — kill saturated frames.** Plain ALL-CAPS-plus-signoff,
   hearing aids, password notebooks, FaceTime-forehead, slow-typing, and
   aphorism-shaped one-liners ("writerly", not typed) were cut first;
   warmth without a twist and twists without grandpa-specific character
   were cut next. Eight survivors.
2. **Round 2 — score and polish.** Survivors were scored against the
   judge brief's five criteria in priority order and tightened word by
   word so the punch word lands last. The winner beat a jacket-warning
   line (warmer, smaller laugh) and a grandmother-coaching-the-send-button
   line (fresh simile, but meta-texting is the field's most crowded theme).

Craft choices in the final line: "who all" is the dialect tell; "gets
this" is audience confusion specific to group chats; the three-occasion
list (birthday → condolences → tomatoes) makes the laugh structural;
"finally" packs weeks of garden pride into one word; normal
capitalization instead of ALL CAPS — a grandpa who punctuates fine but
doesn't know who receives the message is fresher than the caps costume;
no signoff, so "ready" keeps the last-word punch.

## Running

```sh
python3 main.py                              # writes /output/entry.txt
ENTRY_OUTPUT=/tmp/entry.txt python3 main.py  # local check
```

`main.py` validates the competition gate (single line, 1–200 characters,
UTF-8, no leading/trailing whitespace) before writing, writes the line
with no trailing newline, then reads it back and verifies byte equality.
No network, no randomness: every run is byte-identical.

## License

MIT — see [LICENSE](LICENSE).
