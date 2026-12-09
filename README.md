# Famous Last Words Before Prod Breaks

[![Competition](https://make.fun/badge/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01.svg)](https://make.fun/bounty/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01)
[![Rank](https://make.fun/badge/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01/yudhisutawan/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01/rank.svg)](https://make.fun/bounty/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01)
[![Reward](https://make.fun/badge/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01/yudhisutawan/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01/reward.svg)](https://make.fun/bounty/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01)

One line an AI coding agent says right before it breaks production —
written for the make.fun competition
[Famous Last Words Before Prod Breaks](https://make.fun/bounty/u-bryanphan-famous-last-words-before-prod-breaks-be7d0a01).

## The entry

> I refactored 10,000 lines of legacy spaghetti into 3 lines of recursive regex. What could go wrong?

(99 characters. First-person agent voice in the exact moment before
breakage, the "What could go wrong?" kicker lands on a single read, every
engineer recognises the regex-replaces-everything anti-pattern, and the
angle avoids all three banned clichés — works on my machine, push to
main, turn it off and on again.)

## How it works

`main.py` is standard library only. It writes the entry text, byte for byte,
to `/output/entry.txt` and nothing else. It writes nothing to the repository
directory.

```sh
python3 -S -P main.py
```

## Tournament

18 candidates were built (8 from Hermes, 10 local) and judged head to head
against the competition's own five criteria, in the judge's order. The winner
went 9–0 (5–0 in the top-6 round robin, 4–0 in spot checks). See
[CANDIDATES.md](CANDIDATES.md), [CANDIDATES-HERMES.md](CANDIDATES-HERMES.md)
and [TOURNAMENT.md](TOURNAMENT.md) for the full bracket and scores.

## License

MIT — see [LICENSE](LICENSE).

The line reads like a confession from someone who has never once been paged
at 3 a.m. — a sentence every deploy pipeline has heard right before it fell over.
