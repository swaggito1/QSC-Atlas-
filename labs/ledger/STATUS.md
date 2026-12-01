# Lab trust ledger: status

Written by `scripts/lab/ledger-report.mjs` on 2026-12-01. The rules are in `labs/context/04-trust-ledger.md`; the tiers in `labs/config/autonomy.yaml`. Triage model: `claude-opus-5-5`, pinned since 2026-09-30.

The ledger is still empty: no lab-watch pull request has closed yet.

## Pairs

| Source class | Item type | Tier | Closed | Current run | Accept or minor | Meets the rule |
|---|---|---|---|---|---|---|
| trusted-institutional | new-record | shadow | 0 | 0 | n/a | no |
| trusted-institutional | field-change | shadow | 0 | 0 | n/a | no |
| new-institutional | new-record | shadow | 0 | 0 | n/a | no |
| new-institutional | field-change | shadow | 0 | 0 | n/a | no |
| secondary | new-record | shadow | 0 | 0 | n/a | no |
| secondary | field-change | shadow | 0 | 0 | n/a | no |

Window: not started (set window.started_at after the first weekly watch run).

## Changes applied this run

None.

## Graduation candidates

None this month.

## Waiting for a review label

None.

## Watch pipeline

Last watch run: 2026-11-30, 1 day(s) ago.

No source has failed more than two runs in a row.

## Canonical data

The last commit touching `data/results/` or `data/profiles/` is dated 2026-10-08, 54 days ago. The lab tools read these files at build time, so commit and push the scraper's output (or pull Notion corrections back with `scripts/export-profiles.mjs`) to keep them current.

## Error rates

Not enough labelled items yet to compare error rates between periods.
