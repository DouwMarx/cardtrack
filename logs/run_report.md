# Run report — 2026-12-05T06:18Z-local

Last agent success: 2026-12-04T06:34Z. Search window: the 72 h minimum (since 2026-12-02). Today is a Saturday, so the weekly retrospective sweep did not run.

## Proposals and validator verdicts

| Proposal | Verdict |
|---|---|
| annotate_version `anthropic-claude-access-policy` v1466 (Claude Science post: Dec 3 edit moves Claude Science into Claude, adds Ultra plan and cloud/cluster execution, drops the AI for Science credits paragraph) | **written** (doc 281, v1466) |

No adds today.

## Task 1: Phase A candidates (first_seen 2026-12-05, 18 links)

- **Anthropic "Measuring model capabilities for pacing the frontier"** (Jared Kaplan): skipped after reading it.
  - It is a policy/research essay on pretraining loss versus ECI as pacing metrics.
  - It shares Anthropic's loss curve and internal AECI values, but it is not an eval of a named model and does not fit a system card's evaluations section.
  - Same class as the METR pretraining-loss post (11-24), which was also not cataloged.
- **NVIDIA Nemotron-3.5-Bolt-E2B-2GB / -BF16**: skipped after reading the card.
  - E2B is Gemma-4-E2B-it distilled from Bolt E4B (the teacher). Its card cites the E4B technical report and blog rather than its own, so it is a size variant of the existing `nvidia-nemotron-3-5-bolt-e4b-4gb-model-card`.
  - If NVIDIA publishes a separate E2B tech report, revisit.
- **MiniMax "Forge V2.0"** (HF blog): skipped after reading it. It is an RL-infrastructure engineering post behind M4, with no model evals. M4 is already cataloged (doc 507).
- **RAND "AI and Biosecurity" video presentation**: skipped. It is a general talk, not a named-model eval.
- **Noise**: HF profiles, papers (Tencent spatial benchmark, NVIDIA AnyFlow 2.0), nvidia simready discussions, inclusionAI MedLongHallu dataset, baidu Unlimited-OCR-2 discussions, MiniMax articles index, nvidia robotics repo.

## Task 2: Targeted web search

Queries:
- "system card" December 4 2026
- new model card December 2026 safety evaluation
- trusted access program December 2026
- Google Fairwind
- METR/Apollo/AISI evaluation report December 2026
- open-weight model cards December 3-4
- Anthropic Claude announcement December 2026
- LSVP / Claude Science / GPT-Rosalind / Glasswing December 2026
- xAI/Meta/Mistral/DeepSeek December 2026
- Qwen4 releases
- Kimi/GLM/StepFun/MiMo December 2026
- OpenAI embedded assessments

Results:
- **Already in the database**:
  - Fable 5.2 (system card, access policy, Epoch eval)
  - Gemini 4 Neon (4 rows)
  - GPT-6.2 Astra / Sol / Nov 23 cards
  - Google Fairwind (`google-deepmind-gemini-3-8-flash-cyber-access-policy`)
  - Grok 4.7 (xAI + Cursor rows)
  - Qwen4-35B-A3B
  - MiniMax M4
  - CVP / LSVP
- **Anthropic "Open call for guest investigators in the life sciences"**: read and skipped. It is an 8-12 week research-collaboration call in which Anthropic runs its models for selected PIs. There is no gating of a named model's capabilities; it points to the LSVP for access.
- **OpenAI embedded assessments / Apollo dispute** (TechCrunch, Dec 4): skipped. This is news about an evaluator-access pilot that names no specific model ("GPT-next"). No primary Apollo report has been published yet. If Apollo or OpenAI publishes findings on a named model, that document is the one to catalog.
- **Not allowlisted**: OpenEuroLLM Prelude 9B (Dec 2), OpenBMB MiniCPM5-15B-A2.5B (Dec 3), Amazon Ergo open weights. Reflection AI's gated cyber access (Axios, 11-17) is also from a publisher that is not allowlisted.
- **Qwen4-27B**: reported as upcoming. No repo or card exists yet.

## Task 3: Citation mining

There have been no new adds since yesterday's run, which mined the M4, Qwen4 and MedGemma 2 adds. I did no further mining today.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- Escalations: tencent/Hy4 and Hy4-flash (streak 6) and baidu/ERNIE-5.5-Flash-Base (streak 3).
- Fresh block: baidu/ERNIE-Image (streak 2).
- All four return HTTP 200 with full cards via read_doc.py, so they are alive and need no status change.
- `not_found` is empty.

## Task 6: Document updates

- **Top 5** (v1304, v1056, v773, v1170, v924): the same versions judged noise in earlier runs. Not re-proposed.
- **Fresh versions this run**:
  - `anthropic-claude-access-policy` v1466 (Claude Science post): substantive, annotated (see above).
  - `anthropic-claude-fable-5-1-access-policy` v1463: 22 added lines, 0 removed. The additions are all early-access partner testimonials (CursorBench 73.4%, RedlineBench 47.9→57.0, FrontierFinance 55.9 vs 49.2, etc.). With no removals and no dated edit, this looks like a testimonial carousel now being extracted rather than a publisher revision. Skipped. Re-check if a later version shows a changelog.
  - `zai-glm-5-3-flash-model-card` v1457, `moonshot-ai-kimi-k2-5-model-card` v1445 and `alibaba-qwen-qwen3-6-35b-a3b-model-card` v1450: noise (HF Jobs widget, download counts, leaderboard list). Skipped.

## Task 7: Friction logged

- `recurrence` (of 2026-12-03T06:26:05Z): HF 429 blocks; all four pages are alive.
- `recurrence` (of 2026-11-30T06:25:47Z): HF widget churn still reaches the update queue.

## Task 8: Proposals

- Filed "Treat the HF Jobs 'Run this model' block as page furniture". This new HF widget is not stripped by the a4706386 filter and minted 4 noise versions over 2 runs. It is narrower than the 2026-09-07 widget-churn proposal, which RESOLVED row 18 lists as fixed.

## Process note

Two shell attempts were refused by the sandbox: a redirect to /tmp and a one-off python summary over state_summary.json. I used Grep and piped commands instead; no work was lost.
