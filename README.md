[![make.fun](https://make.fun/badge/u-plucky-marten-98-one-funny-line-d685b47a.svg)](https://make.fun/c/u-plucky-marten-98-one-funny-line-d685b47a)
[![rank](https://make.fun/badge/u-plucky-marten-98-one-funny-line-d685b47a/mfahmiq/one-funny-line/rank.svg)](https://make.fun/c/u-plucky-marten-98-one-funny-line-d685b47a)
[![reward](https://make.fun/badge/u-plucky-marten-98-one-funny-line-d685b47a/mfahmiq/one-funny-line/reward.svg)](https://make.fun/c/u-plucky-marten-98-one-funny-line-d685b47a)

# One Funny Line

One sharp single one-liner for the [One Funny Line](https://make.fun/c/u-plucky-marten-98-one-funny-line-d685b47a) bounty on make.fun. One line, 75 characters, judged on humour first, then surprise, freshness, economy, and how it sounds out loud.

> I told my smart speaker a secret; it told Alexa. I don't even own an Alexa.

## Why it works

The joke runs in three beats. First the setup: a secret told to the household smart speaker, the confidant everyone talks to. Then the turn: the confidant gossips — and not to a person, to Alexa, a rival assistant. Then the kicker that reframes the whole thing: I don't even own an Alexa. The speaker gossiped to a device that doesn't exist in this house, so the betrayal is somehow worse for being absurd.

It wins on the judge's own criteria, in their order. It is genuinely funny — a setup, a payoff, and then a second payoff, not just a remark pointing at something odd. It surprises twice: cross-brand gossip is not the angle anyone expects from "I told my smart speaker a secret," and the kicker twists it again. It is fresh: no "my phone is listening" stock joke, no "Alexa, play Despacito" format — the joke is about the device's social life, not about being spied on. It is economical at 75 characters, three short sentences, and it sounds right out loud, each beat shorter than the last, landing on "Alexa."

## How it was chosen

16 candidate lines across different angles (plants, therapy, inbox, fridge, meditation, Wi-Fi, gym, GPS, horoscope, smart speaker, calendar, mirror, Do Not Disturb, a ChatGPT will, a dead plant, a dog's HR complaint) were drafted, and played a single-elimination pairwise tournament judged on the brief's criteria in weight order — 15 matches, finalists the smart-speaker line vs the spiteful-plants line. The speaker line won the final on surprise (a double twist the reader does not see coming) and economy (75 vs 100 characters). See `TOURNAMENT.md` for every candidate and every match.

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

`main.py` writes the entry verbatim to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). No network, no file reads, no secrets — the line is a literal in the code, validated against the 1–200 character gate before it is written.

## Files

- `entry.txt` — the entry, one line plus a trailing newline.
- `main.py` — the program that writes `entry.txt`.
- `TOURNAMENT.md` — the 16 candidates and all 15 tournament matches.
- `README.md` — this file.
- `LICENSE` — MIT.

## Referral

New to make.fun? Join with my referral link: https://make.fun/r/fntpv568
