# Run report — 2026-11-29T06:15Z-local

Last agent success: 2026-11-28T06:25Z. Search window: the 72 h minimum (since 2026-11-26). Today is a Sunday, so there was no weekly retrospective sweep.

## Proposals and validator verdicts

None submitted. No new in-scope document was found and no diff was substantive.

## Task 1: Phase A candidates (first_seen 2026-11-29)

- **huggingface.co/cmhungsteve**: skipped (HF user profile).
- **inclusionAI/LingSante-3.1-air-VL/discussions/3**: skipped (community discussion thread). The model card is already catalogued as `inclusion-ai-lingsante-3-1-air-vl-model-card`.
- Older carried-over candidates were triaged in earlier runs and not revisited.
- **tencent/Hy-Embodied-Apexio-1.0** (pending since 2026-11-27): re-fetched with read_doc.py, HTTP 200. It still shows "No model card". **Re-check on the next runs.**

## Task 2: Targeted web search

Queries:
- "system card November 28 2026"
- November 2026 open-weight model-card releases
- trusted-access programs and vetted researchers (Nov 2026)
- METR, AISI, Apollo and Transluce evals of GPT-6.2 and Fable 5.2
- DeepSeek, Qwen, Kimi, GLM and MiniMax late-November releases
- xAI Grok model card (Nov 2026)
- LSVP, CVP, Rosalind Biodefense and Daybreak expansion news
- Tencent Hy3D 3.6
- The nocode.mba November tracker, read for Nov 26-29

Results: **nothing new and qualifying.**

- **Claude Fable 5.2 / Mythos 5.2**: the system card, access page and electronics-design post are already catalogued.
- **"How good are Fable 5.2 and GPT-6.2 Astra at real work?"**: one search summary attributed this to Apollo, but it is an **Epoch AI** publication and is already catalogued (2026-11-17).
- **Anthropic's response to the "Claude sabotages ML research" claims** (Nov 28): skipped. It is an X post by a comms employee, plus press coverage, not a primary document.
- **Tencent Hy3D 3.6** (Nov 27): skipped. It is an API-only 3D asset generator on Tencent Cloud Token Hub, with no weights, model card or technical report found.
- **FoxBrain v2.1** (Nov 27): not allowlisted, as noted yesterday.
- **Reflection Trusted Access Program** (Nov 17, Laser): Reflection is not in sources.yaml or sources.generated.yaml, so it was not proposed or read. The search snippet describes a pen-testing tool preview.
- **Already catalogued**: Grok 4.7 card, Kimi K3.1 Pro (plus the FAR.AI eval), GLM-5.3, Gemini 4 family, GPT-6.2 card and LSVP.
- No late-November expansion news for LSVP, CVP, Rosalind Biodefense or Daybreak.

## Task 3: Citation mining

No documents have been added since docs 497-500, which were mined on 2026-11-26, so there was nothing new to mine.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

`blocked_escalations`, `phase_a_summary.blocked` and `phase_a_summary.not_found` are all empty.

## Task 6: Document updates

- **Top 5** (v1304, v1056, v773, v1170, v924): earlier runs judged all five noise, and nothing has changed since. Not re-read.
- **New Mistral versions**: v1376 (Mistral Medium 3.5, rank 9), v1355 (Leanstral 1.5), v1363 (Mistral Small 4) and v1356 (Leanstral). I read all four diffs and skipped them as noise: they come from a docs.mistral.ai page redesign.
  - The layout changes are breadcrumbs, license and status badges, the deprecation or retirement notice recast as a sentence, and a new "Features and weights" capability-badge list.
  - Leanstral 1.5 also gained a weights table, but it only restates the license, the 119B / 6.5B-active parameter counts and the 256K context; the "Max output 128k" line dropped.
  - No scores, evals or license changes in any of them.

## Task 7: Friction logged

- `recurrence` (of 2026-11-28T06:24:47Z): the updated_docs top 5 is again stale already-judged entries.
- `diff_noise` (new): the Mistral docs redesign produced layout-only versions that passed the furniture filter.
  - **Correction**: the `--url` on that entry is wrong. I wrote `https://docs.mistral.ai/models/mistral-medium-3-5` without verifying it. The stored canonical URL is `https://docs.mistral.ai/models/model-cards/mistral-medium-3-5-26-04`, and the slug on the entry is correct.

## Task 8: Proposals

None filed.
- The stale-queue problem is already covered by the 2026-10-28 PROPOSALS entry (a way to dismiss a version).
- The Mistral redesign noise is a single new diff_noise instance. It is not a recurring pattern yet.
