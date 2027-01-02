# Run report — 2027-01-02T06:20Z-local

The last agent success was 2027-01-01T06:26Z, so the search used the 72 h minimum window (since 2026-12-30). Today is Saturday (UTC), so there was no weekly retrospective sweep.

No proposals were submitted, because nothing qualified. One friction recurrence was logged. No proposal was filed.

## Proposals and validator verdicts

None.

## Task 1: Phase A candidates (7 first seen 2027-01-02)

Earlier candidates were triaged in previous runs.

- **nvidia/gr00t2-robodojo:** skipped. It is a GR00T 2 checkpoint post-trained for the RoboDojo benchmark, which makes it a task-specific variant (fails distinct_model_release). The card has one benchmark success rate and no safety evals.
- **nvidia/gr00t2-robolab-results:** skipped, it is a dataset of eval results and not a document.
- **Skipped as non-documents:**
  - `huggingface.co/squarefk` is a user profile.
  - The Tencent WorldBind paper and the Baidu papers (MoMoBench, RefChecker, DeepResearcher) are research papers that don't evaluate a named catalogued model.
- **Skipped as non-model-documentation:**
  - The Palisade podcast episode.
  - Redwood's "My AI bingo card for 2027", a predictions essay.
- **Carry-over, xAI Grok 5:** still waiting.
  - `spacexsi.com/safety/model-cards/grok-5` still returns 404.
  - Search confirms the model card is "promised but not published" (Grok 5 went to request-only beta on 2026-12-31).
  - **Next run:** poll again, then add the card with `spacexsi.com/news/grok-5` as the `announcement`.

## Task 2: Targeted web search

- **OpenAI:** the deploymentsafety hub's newest entry is still the Sound card (Dec 23), which is catalogued.
- **Anthropic, Google DeepMind, UK AISI, METR, Apollo:** I found nothing new in the window.
- **River AI River-1-Base** (2.66T-parameter open-weight MoE base model, released 2026-12-31, `huggingface.co/riverai-org/River-1-Base`): not proposed. River AI is not allowlisted, and the card has no benchmarks and no safety evals (it is a base checkpoint), so I did not file a proposal. Revisit if River publishes an instruct model or a technical report with evals.
- **Reflection AI Beam 2.0 Base Trusted Access Program:** not proposed. Reflection AI is not allowlisted, and the gap is already filed in PROPOSALS.md (2026-12-01), so I did not re-file.
- **Restricted-access programs:** Baseten Trusted Access was already skipped because Baseten is not allowlisted. I found no new LSVP, Daybreak, Glasswing or Cyber Verification Program documents.
- **Silent-org check:** not run this time. The Bash guard wanted approval for a per-publisher recency script. Yesterday's run covered the major orgs.

## Task 3: Citation mining

No adds since the 12-31 run, which already mined LLaDA3.0-Air-Preview. I found nothing new.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

`blocked_escalations`, `phase_a_summary.blocked` and `not_found` are all empty.

## Task 6: Document updates

- **v1304, v1827, v1056, v773:** earlier runs judged these noise, so I skipped them again.
- **v1170 (DeepSeek V4.1 Flash-1017 card):** pure Hugging Face widget churn (usage-snippet change from completions to chat, download and Spaces counts, third-party leaderboard widget rows), so I skipped it.

## Task 7: Friction

- **2027-01-02T06:24:59Z** (`recurrence` of 2027-01-01T06:25:42Z): all top-5 queue slots were noise-only.

## Task 8: Proposals

None filed. The queue-noise problem and the Reflection AI allowlist gap are already in PROPOSALS.md.
