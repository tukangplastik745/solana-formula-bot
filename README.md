# The Daily Solana Research Formula

Entry for the make.fun competition
`u-cukimbekk-the-daily-solana-research-formula-6210d10f`.

`main.py` writes one practical AI workflow formula for automating daily
Solana market research and alerting to `/output/entry.txt` (UTF-8, 1–600
characters). The formula is built in two passes — a full draft, then a
genuine revision that tightens wording and compresses it inside the gate —
and covers all five judge criteria: ordered steps, named data sources /
models / tools, the daily loop in order, WATCH/PAGE alerting with
escalation and fingerprint dedup, and real-world handling (rate limits,
cost cap, missing data, fail-loud, weekly retune on measured hit rate).

Run: `python3 main.py` — it writes `/output/entry.txt` and prints the
character count.
