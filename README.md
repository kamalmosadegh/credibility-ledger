# Credibility Ledger

Every technical claim I make, with the measured proof behind it, its current status, and — where one exists — the person other than me who can vouch for it.

The rule for this page: a number is only listed if it was measured and can be re-run or checked by someone else. Where no independent verifier exists yet, the table says so instead of inventing one. Failures stay on record at the bottom. They are not deleted when something better comes along.

Last updated: 2026-12-09.

## The ledger

| Claim | Measured result | Proof | Independent verifier | Status |
|---|---|---|---|---|
| DriftClean scores real repos for agent drift | Own source 100/100. Large repos: lodash 26, express 0, axios 0, fastapi 0, requests 4, TypeScript 0 (first 10,000 files of 69,666). 74-point lead over lodash, the next-best large repo. | [Repo](https://github.com/kamalmosadegh/driftclean) · [npm driftclean@0.1.0](https://www.npmjs.com/package/driftclean) (`npx driftclean` works in a clean directory) | Self-measured; reproducible — same version, same command, commits recorded in the repo | VERIFIED |
| TokenSlim cuts LLM context tokens without losing facts | Realistic transcript 2,150 → 592 tokens (−72.5%), 55/55 facts kept. 55-fact table 353,523 → 7,522 tokens. Model-answered test 24/24 correct at 33,785 → 7,734 tokens (−77.1%). Four packages on PyPI, all v1.0.0. | [Repo](https://github.com/kamalmosadegh/tokenslim) · [PyPI](https://pypi.org/project/tokenslim-py/) | Self-measured; reproducible from the repo | VERIFIED |
| markitdown table-boundary bug: my report led to a fix | Issue #2992 reported the bug (a table without a trailing blank line swallows the following text). PR #2999 by Ishan Raj Singh implements the fix for the three cases I specified. | [PR #2999](https://github.com/microsoft/markitdown/pull/2999) · [Issue #2992](https://github.com/microsoft/markitdown/issues/2992) | Ishan Raj Singh (PR author); maintainer review still pending | PENDING |
| Sarvar 5+5 test: does the trivial half of the Ergo test cost what was claimed? | Harness + 5 trivial tasks + exact prompts sent to Sarvar Naddaf on 2026-12-09 (email + Dev.to). He runs both halves with the same harness and scoring. | [Dev.to comment](https://dev.to/kamalmosadegh/comment/3of51) | Sarvar Naddaf (runs both halves) | IN PROGRESS |
| Moss playground test: context density at long context | Test protocol posted in Sri Raghu Malireddi's LinkedIn thread on 2026-12-09: real 24-item transcript, 4 checkpoints (~21k–34k tokens), 8 fixed questions, scored by code. Awaiting his trial key / model choice / self-run. | [LinkedIn thread](https://www.linkedin.com/feed/?highlightedUpdateUrn=urn%3Ali%3Aactivity%3A7536172823325839360) | Sri Raghu Malireddi (Moss) | IN PROGRESS |
| Marcos pilot: TokenSlim vs raw vs Headroom on a shared set | Rescore table v2 posted 2026-12-07 (24 rows, fact-present column): raw 23/23 answered, TokenSlim 23/23, Headroom 24/24; avg context tokens raw 1,475.5, TokenSlim 382.4 (−74.1%), Headroom 680.5. The pilot itself has not started. | [Dev.to comment](https://dev.to/kamalmosadegh/comment/3o60j) | Marcos Vinicius (pilot owner) | STALLED |
| agent-done-proof skill: verify an agent actually finished | Benchmark run #1 (2026-12-08, 120 runs, 6 skills, blind): ours 23/30 vs best competitor 28/30 (−17.9%). Publish gate (≥20% ahead after ≥50 tests) failed. Run #2 started 2026-12-09 ~21:28 Tehran; at case C04 of 10 as of 22:52 Tehran — no results yet, nothing claimed. | Benchmark report is local (skill unpublished until the gate passes) | Blind scoring; no independent runner yet | FAILED (run #1) |
| mcpdoctor diagnoses silent MCP connection failures | Listed on mcpservers.org. Benchmark (2026-11-29): 20/20 diagnoses correct, median 0.08s, total 8.64s for 20 cases. 51 real tests. Repo: 0 stars. Install is from source — PyPI package not yet published. | [Listing](https://mcpservers.org/servers/kamalmosadegh/mcpdoctor) · [Repo](https://github.com/kamalmosadegh/mcpdoctor) | Directory listing (independent) | VERIFIED |
| OpenCode quality-fix skill beats the biggest skill repos | Benchmark run #12 (2026-12-06): ours 27/30, tied 1st (four-way). The >28 bar for updating public claims was not cleared. T02 remains unsolved by every skill. | [Repo](https://github.com/kamalmosadegh/opencode-skills) | Blind scoring; reproducible benchmark | VERIFIED |
| Gold Suite MT5 Module 1 (SELL-only, $29) | Backtest: SELL-only +$196.77 net, profit factor 1.93, 48 trades, 3.86:1 realized R:R. Checkout block is live in the README. First buyer still pending. | [Repo README](https://github.com/kamalmosadegh/gold-suite) | Mohsin Raza (MQL developer; per-buyer account-locked build) | VERIFIED (backtest) / PENDING (first buyer) |

## Caveats, stated plainly

- TokenSlim is weak on short Persian chat: five messages measured 153 → 142 tokens (−7.2%), and one compression dropped a time. It is not marketed for that.
- DriftClean's 100 means no pair passed the sequence gate, not zero similar functions. The small clean repos all tie at 100, so that score cannot separate the top; the large repos separate clearly.
- A "VERIFIED" here means the measurement was actually run and is reproducible from the linked source — not that a customer paid for it. Only the Gold Suite row involves money, and there the first buyer is still pending.

## Failures, kept on record

- **agent-done-proof publish gate, run #1 (2026-12-08): FAIL.** Ours 23/30 vs best competitor 28/30 (−17.9%). The gate over-hedges: it returned NOT DONE in 18/18 completed runs and DONE 0 times, passing 5/7 false-done cases but 0/3 true-done cases. Run #2 (with a narrative-evidence rule, a completeness pass, and a DONE-path test) is in progress; its result goes in the table above when it exists.
- **OpenCode T02 unsolved (runs #1–#12).** No skill, including ours, has passed it. The v2.66.0 review-log fix did not surface in any T02 answer.
- **DriftClean first run scored chalk 62.** The parser named every inline lambda "callback", so 27 phantom semantic pairs appeared. I fixed the rule instead of hiding the result and re-measured everything on the same commits (chalk now 100). The fix is documented in the repo's benchmark notes.
- **Marcos pilot stalled since 2026-12-07.** The rescore table was posted and the grading agreed; the pilot itself has not started. No reminder sent — that is the other party's call to answer, and I do not chase it.
- **markitdown PR #2999 unmerged since 2026-12-07.** Open, 0 reviews. A LinkedIn post about it waits for the merge.

## How this page is maintained

Updated when a status changes — a merge, a completed run, a reply from a counterpart — never on a schedule, and never with a number that was not measured. If a row is wrong, the fix is a correction here, not a deletion.
