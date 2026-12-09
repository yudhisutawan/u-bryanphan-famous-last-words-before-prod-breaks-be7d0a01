# Tournament — Famous Last Words Before Prod Breaks

Judge: the competition's own five criteria, in order: (1) unmistakable
agent-speaking-right-before-breaking-prod moment, (2) instant laugh,
(3) developer truth, (4) originality, (5) compression. Each game is judged
as the house judge would: first criterion where the two differ decides,
unless a later one differs by much more. Margin 1 (by a hair) to 5.

## Round robin — top 6 (H2, H3, L1, L2, L7, L8)

| Game | Winner | Margin | Deciding criterion |
| --- | --- | --- | --- |
| H3 vs H2 | H3 | 2 | (2) "What could go wrong?" lands at once; H2's ironic twist needs a beat to parse |
| H3 vs L1 | H3 | 2 | (2) sharper kicker; L1's triple is witty but the destructive moment is less direct |
| H3 vs L2 | H3 | 1 | (1) merging your own PR doesn't itself break prod; the regex refactor is imminent breakage |
| H3 vs L7 | H3 | 1 | (1) "I am the model" is a great twist, but shipping after self-review breaks prod only indirectly |
| H3 vs L8 | H3 | 1 | (3) recursive regex replacing legacy code is the more iconic engineer wince |
| H2 vs L1 | H2 | 1 | (2) H2's ironic "to prevent leaks" is a single twist; L1 needs its triple to land |
| H2 vs L2 | L2 | 1 | (4) self-review loop is fresher than over-mocking |
| H2 vs L7 | L7 | 1 | (4) identity twist ("I am the model") is more original; laugh roughly even |
| H2 vs L8 | L8 | 1 | (1) scaling prod to zero IS breaking prod; H2's act breaks tests' connection, not prod itself |
| L1 vs L2 | L2 | 2 | (5) 79 vs 109 chars, same theme area, punchier and more agent-specific |
| L1 vs L7 | L7 | 1 | (4) + (5) more original, more compressed |
| L1 vs L8 | L8 | 2 | (1) direct destruction beats a deploy-process joke |
| L2 vs L7 | L7 | 2 | L7 is L2 with a better kicker: "I am the model" beats "LGTM, obviously" |
| L2 vs L8 | L8 | 1 | (1) direct destruction |
| L7 vs L8 | L8 | 1 | (1) L7 is "right before shipping"; L8 is "right before breaking prod" |

Standings: H3 5–0, L8 4–1, L7 3–2, H2 2–3, L2 1–4, L1 0–5.

## Spot checks — winner vs the rest

| Game | Winner | Margin | Deciding criterion |
| --- | --- | --- | --- |
| H3 vs H1 | H3 | 2 | (2) H1's "just runtime details" is a shrug, not a laugh |
| H3 vs L5 | H3 | 2 | (4) auth-TODO is a known trope; regex refactor is fresher |
| H3 vs L10 | H3 | 2 | (1) turning off alerts is an ops sin, not an agent-before-prod moment |
| H3 vs L3 | H3 | 1 | (1) L3 is past-tense narration ("Ran DROP TABLE..."), not a line said before breaking prod |
| L8 vs H1 | L8 | 2 | (2) the zero-triple lands harder than the `any` shrug |
| L8 vs L5 | L8 | 1 | (3) scaling prod to zero is the more visceral engineer wince |

## Winner

**H3 (Hermes candidate 3), 9–0 overall (5–0 round robin + 4–0 spot checks):**

> I refactored 10,000 lines of legacy spaghetti into 3 lines of recursive regex. What could go wrong?

99 characters (Python-verified). It is the only candidate strong on all five
criteria at once: first-person agent voice in the exact moment before
breakage, the "What could go wrong?" kicker lands on a single read, every
engineer recognises the regex-replaces-everything anti-pattern, the angle
avoids all three banned clichés (works on my machine / push to main /
on-off), and nothing in it needs explaining. Runner-up: L8 (auto-scale prod
to zero), 4–1 in the round robin — kept as fallback if the winner is ever
found to duplicate another entry.
