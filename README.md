# Credibility Ledger

Every technical claim I make, with the measured proof behind it, its current status, and — where one exists — the person other than me who can vouch for it.

The rule for this page: a number is only listed if it was measured and can be re-run or checked by someone else. Where no independent verifier exists yet, the table says so instead of inventing one. Failures stay on record at the bottom. They are not deleted when something better comes along.

Last updated: 2026-12-10.

## The ledger

| Claim | Measured result | Proof | Independent verifier | Status |
|---|---|---|---|---|
| DriftClean scores real repos for agent drift | Own source 100/100. Large repos: lodash 26, express 0, axios 0, fastapi 0, requests 4, TypeScript 0 (first 10,000 files of 69,666). 74-point lead over lodash, the next-best large repo. | [Repo](https://github.com/kamalmosadegh/driftclean) · [npm driftclean@0.1.0](https://www.npmjs.com/package/driftclean) (`npx driftclean` works in a clean directory) | Self-measured; reproducible — same version, same command, commits recorded in the repo | VERIFIED |
| TokenSlim cuts LLM context tokens without losing facts | Realistic transcript 2,150 → 592 tokens (−72.5%), 55/55 facts kept. 55-fact table 353,523 → 7,522 tokens (fixture recorded, not committed — not re-runnable from the repo). Model-answered test 23/24 correct (live README). Four packages on PyPI, all v1.0.0. | [Repo](https://github.com/kamalmosadegh/tokenslim) · [PyPI](https://pypi.org/project/tokenslim-py/) | Self-measured; reproducible from the repo except the 55-fact table fixture, which is recorded but not committed | VERIFIED |
| markitdown table-boundary bug: my comment defined the fix scope | Issue #2992 (opened by lj1166) reported the bug (a table without a trailing blank line swallows the following text). I commented with the three-position check; PR #2999 by Ishan Raj Singh implements the fix for the three cases I specified. | [PR #2999](https://github.com/microsoft/markitdown/pull/2999) · [Issue #2992](https://github.com/microsoft/markitdown/issues/2992) | Ishan Raj Singh (PR author); maintainer review still pending | PENDING |
| Sarvar 5+5 test: does the trivial half of the Ergo test cost what was claimed? | Harness + 5 trivial tasks + exact prompts sent to Sarvar Naddaf on 2026-12-09 (email + Dev.to). He runs both halves with the same harness and scoring. | [Dev.to comment](https://dev.to/kamalmosadegh/comment/3of51) | Sarvar Naddaf (runs both halves) | IN PROGRESS |
| Moss playground test: context density at long context | Full 4-checkpoint self-run completed 2026-12-10 with my own project key (32/32 calls, 0 errors): density (correct/answerable) 50% at cp6, 67% at cp12, 75% at cp18, 75% at cp24; median time-to-first-token ~0.9–1.1s. D2 wrong at all 4 checkpoints (model answers 912, expected 731). Follow-up curve comment posted to Sri Raghu's thread on 2026-12-10. | [LinkedIn thread](https://www.linkedin.com/feed/?highlightedUpdateUrn=urn%3Ali%3Aactivity%3A7536172823325839360) | Self-measured (own project key); Sri Raghu Malireddi (Moss) for the shared-protocol comparison | IN PROGRESS |
| Marcos pilot: TokenSlim vs raw vs Headroom on a shared set | Rescore table v2 posted 2026-12-07 (24 rows, fact-present column): raw 23/23 answered, TokenSlim 23/23, Headroom 24/24; avg context tokens raw 1,475.5, TokenSlim 382.4 (−74.1%), Headroom 680.5. The pilot itself has not started. | [Dev.to comment](https://dev.to/kamalmosadegh/comment/3o60j) | Marcos Vinicius (pilot owner) | STALLED |
| agent-done-proof skill: verify an agent actually finished | Benchmark run #1 (2026-12-08, 120 runs, 6 skills, blind): ours 23/30 vs best competitor 28/30 (−17.9%). Run #2 (2026-12-09, 96 valid runs): ours 11/30 vs best 28/30 (−60.7%) — heavily confounded (Dahl returned 24 HTTP 502s; ours ran first and lost 12/20 runs, leaving only 4 tasks with complete data). First correct DONE verdicts, no false DONE; C10 still fails. Publish gate (≥20% ahead after ≥50 tests) failed both runs. Run #3 (2026-12-10, 107 valid runs): ours 20/30 vs best 27/30 (−25.9%), tied 5th of 6 — the v0.3.0 fix cleared checks (a)/(b) on C10 but the failure moved to check (f). Gate failed again. Benchmark #4 in progress. | Benchmark report is local (skill unpublished until the gate passes) | Blind scoring; repo not publicly visible (404 on 2026-12-10), report local only — no independent runner yet | FAILED (runs #1–#2) |
| mcpdoctor diagnoses silent MCP connection failures | Listed on mcpservers.org. Benchmark (2026-11-29): 20/20 diagnoses correct, median 0.08s, total 8.64s for 20 cases. 51 real tests. Repo: 0 stars. Install is from source — PyPI package not yet published. | [Listing](https://mcpservers.org/servers/kamalmosadegh/mcpdoctor) · [Repo](https://github.com/kamalmosadegh/mcpdoctor) | Directory listing (independent) | VERIFIED |
| OpenCode quality-fix skill beats the biggest skill repos | Benchmark run #5: ours 28/30, tied 1st with mattpocock/skills. Run #12 (2026-12-06) scored 27/30, tied 1st four-way — the >28 bar for updating public claims was not cleared. T02 remains unsolved by every skill. | [Repo](https://github.com/kamalmosadegh/opencode-skills) | Blind scoring; reproducible benchmark | VERIFIED |
| Gold Suite MT5 Module 1 (SELL-only, $29) | Backtest: SELL-only +$196.77 net, profit factor 1.93, 48 trades, 3.86:1 realized R:R. Checkout block is live in the README. First buyer still pending. | [Repo README](https://github.com/kamalmosadegh/gold-suite) | Mohsin Raza (MQL developer; per-buyer account-locked build) | VERIFIED (backtest) / PENDING (first buyer) |

## Caveats, stated plainly

- TokenSlim is weak on short Persian chat: five messages measured 153 → 142 tokens (−7.2%), and one compression dropped a time. It is not marketed for that.
- DriftClean's 100 means no pair passed the sequence gate, not zero similar functions. The small clean repos all tie at 100, so that score cannot separate the top; the large repos separate clearly.
- A "VERIFIED" here means the measurement was actually run and is reproducible from the linked source — not that a customer paid for it. Only the Gold Suite row involves money, and there the first buyer is still pending.

## Failures, kept on record

- **agent-done-proof publish gate, run #1 (2026-12-08): FAIL.** Ours 23/30 vs best competitor 28/30 (−17.9%). The gate over-hedges: it returned NOT DONE in 18/18 completed runs and DONE 0 times, passing 5/7 false-done cases but 0/3 true-done cases. Run #2 is done (see below); run #3 is done (see below).
- **agent-done-proof publish gate, run #2 (2026-12-09): FAIL.** Ours 11/30 vs best 28/30 (−60.7%) on 96 valid runs — heavily confounded by 24 Dahl HTTP 502s (ours ran first, 12/20 runs lost). The fix produced the skill's first correct DONE verdicts with no false DONE; C10 still fails (Slack confirmation not accepted as read-back). Run #3 (2026-12-10): FAIL. Ours 20/30 vs best 27/30 (−25.9%) on 107 valid runs; the v0.3.0 fix cleared (a)/(b) on C10 but the failure moved to check (f). Benchmark #4 in progress.
- **OpenCode T02 unsolved (runs #1–#12).** No skill, including ours, has passed it. The v2.66.0 review-log fix did not surface in any T02 answer.
- **DriftClean first run scored chalk 62.** The parser named every inline lambda "callback", so 27 phantom semantic pairs appeared. I fixed the rule instead of hiding the result and re-measured everything on the same commits (chalk now 100). The fix is documented in the repo's benchmark notes.
- **Marcos pilot stalled since 2026-12-07.** The rescore table was posted and the grading agreed; the pilot itself has not started. No reminder sent — that is the other party's call to answer, and I do not chase it.
- **markitdown PR #2999 unmerged since 2026-12-07.** Open, 0 reviews. A LinkedIn post about it waits for the merge.

## How this page is maintained

Updated when a status changes — a merge, a completed run, a reply from a counterpart — never on a schedule, and never with a number that was not measured. If a row is wrong, the fix is a correction here, not a deletion.
