# 0020. Daily scan in 20 parallel shards

- Status: Accepted
- Date: 2026-12-06
- PR: #

## Context
One job scanned all 500 stocks with news only for BUY candidates and LLM notes for at most 25 stocks (Ollama on CPU,
~13s per note). Most stocks had "news not fetched" in the journal, and a single job could not explain more.

## Decision
`daily-scan.yml` prefetches prices and fundamentals once (shared through the Actions cache), then scans 20 slices of
25 stocks in parallel (`aistock scan --shard I/20 --out`): news for every stock and a note for each of the slice's
BUYs. Each slice uploads its journal tree; the `scan` job merges them (`aistock merge-shards`) and runs the rest as before.

## Consequences
- Every stock has news in the journal; every BUY has a note (up to 25 per slice).
- A failed slice leaves its stocks out of that session (warning in the run); a re-run replaces rows by (session, symbol).
- 20 runners per day instead of one (~6 to 10 min each, within the free minutes only for a public repo).

## Revisit when
Yahoo or Google News rate-limits the slices, or minutes become a cost.
