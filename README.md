# The Daily Solana Research Formula

[![make.fun](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![rank](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/lolsjjj/makefun-solana-formula/rank.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![reward](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/lolsjjj/makefun-solana-formula/reward.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)

Entry for the make.fun bounty
[The Daily Solana Research Formula](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f):
one line, a practical AI workflow formula that automates daily Solana
market research and alerting.

## The entry

> Daily at 07:00 UTC, a cron job pulls SOL price and volume from CoinGecko, on-chain flows from Helius and Solscan, and X/Telegram sentiment via LunarCrush into Postgres; a GPT-4o-mini scorer flags a move only when 24h price change exceeds 3%, a whale transfer passes $1M, or sentiment flips 20 points; alerts go to a deduped Telegram channel with a 30-minute cooldown per signal; Helius calls are batched and cached to stay under rate limits, and if any feed fails twice the run retries with backoff, then pages on-call instead of going silent.

543 characters, one line: a timed daily loop with named sources
(CoinGecko, Helius, Solscan, LunarCrush, Postgres), a named scorer
(GPT-4o-mini), concrete signal thresholds (3% price move, $1M whale
transfer, 20-point sentiment flip), deduped Telegram alerting with a
30-minute cooldown, and failure handling (batched/cached calls,
backoff retries, paging on-call instead of going silent).

## How it works

`main.py` (Python standard library only) copies the bundled
`entry.txt` to `$MAKEFUN_OUTPUT_DIR/entry.txt`, verifying the copy
byte-for-byte against the line's recorded SHA-256 and checking the
entry against the scorer's gate (1–600 characters, not only white
space). The grader runs in a bare python:3.13 image with the repo
mounted read-only, so the program writes nothing next to itself and
imports nothing beyond the stdlib.

## License

MIT — see `LICENSE`.
