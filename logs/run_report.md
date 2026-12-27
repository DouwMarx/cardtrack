# Run report — 2026-12-27T06:20Z-local

The last agent success was 2026-12-26T06:30Z, so the search used the 72 h minimum window (since 2026-12-24). Today is Sunday (UTC), so there was no retrospective sweep.

Two adds were submitted and both were **written**. No field updates, status changes or annotations were made. One proposal and one friction entry were filed.

## Proposals and validator verdicts

| Action | Target | Verdict |
|---|---|---|
| add | Tencent Hy, **Hy4 System Card** (PDF, 2026-11-20) | **written**: `tencent-hunyuan-hy4-system-card` (doc 592, v1842) |
| add | Fangcun AI, **Kimi K3.2 Flash Frontier AI Safety Evaluation Report** (PDF, December 2026) | **written**: `fangcun-ai-kimi-k3-2-flash-independent-eval` (doc 593, v1843) |

**Notes on the adds:**
- **Hy4 System Card**
  - **Content:** an 80-page frontier safety card covering cyber, bio/CBRNE, general safety, agentic safety, misalignment and capabilities. General safety includes bias, mental health, child safety and hallucination. External testers are ALICE and Fangcun AI.
  - **Tags:** all five risk domains.
  - **Openness:** `open_weight_restrictive` (Tencent Hy License).
  - **Date:** 2026-11-20, the open-weight release day reported in press. The PDF itself says only "2026-11".
  - **Long-standing gap now closed:** runs from 2026-11-20 to 11-23 logged friction because `hy.tencent.ai/Hy4_system_card.pdf` served only an SPA shell. Today Fangcun's research index linked a working CDN copy at `cdn-front.hy.tencent.ai/common-files/Hy4_system_card.pdf`. I read that copy in full; the TOC and summary match the card the press describes.
- **Fangcun Kimi K3.2 Flash report**
  - **Content:** a pre-release third-party evaluation done at Moonshot's invitation. It runs 20 tests across cyber, CBRN, loss of control, harmful manipulation and adversarial robustness, and compares K3.2 Flash with K3.1 Pro, K3 and K2.7 Code.
  - **Tags:** cyber, cbrn, loss_of_control, harmful_manipulation.
  - **Openness:** omitted. K3.2 Flash is live in Moonshot's apps, but its API and weights are only announced as "coming weeks".
  - **Date:** submitted as **null**. The EN and ZH pages say only "December 2026 / 2026 年 12 月", and the PDF has no date. It must fall between 2026-12-21 (the model's release) and 2026-12-27. The validator wrote the row anyway, so the null date may need operator attention.
  - **Allowlist status:** this is Fangcun's second named-model report. The sources.yaml note says "Re-review at report 2", so that review is now due.

## Task 1: Phase A candidates (22 first seen 2026-12-27)

Older entries were triaged in earlier runs.
- **Proposed:** the two adds above.
- **Skipped (Fangcun index):**
  - `fangcunleap.com/en/research/hy4` (and the ZH page): Fangcun's summary of findings published inside Tencent's card. It is not a separate report, so it is recorded as a related URL on the Hy4 row.
  - DeepSeek V4.1 Flash-1017 EN/ZH pages and the ZH PDF: the report is already catalogued (`fangcun-ai-deepseek-v4-1-flash-1017-independent-eval`).
  - The CAC governance framework, the EU AI Act (EUR-Lex) and the AEF-1 PDF: cited policy documents, not model documentation.
  - The Fangcun index entries all show first_seen today, including the old ones. The page was probably restructured.
- **Skipped (other):**
  - NVIDIA: `nvchaoscat` profile; SoloSpec collection (speculative-decoding adapters).
  - inclusionAI: `hy2628982280` profile; Uni-merge collection and the six Uni-Merge Qwen3.5/Qwen4 GGUF and merge repos (training-free merges and quants of third-party models, out of scope).

## Task 2: Targeted web search

- **Release logs:** newaimodels.org for Dec 24–26. Every allowlisted release there (Hy4.1 flash, Ling-3.3-flash) is catalogued. The rest are non-allowlisted or auxiliary (Veritas Sans, Minico M1.1, SherryOmni, TRELLIS.2 Turbo, MOBIUS-1).
- **Restricted-access programs:** Gemini Titanium/Fairwind, GPT-Ada/Voyager and LSVP are all catalogued, with no LSVP expansion news. Reflection Beam is already in PROPOSALS.md.
- **xAI Grok 4.8:** still no model card or model ID. The beta was switched to a 1.8T looped model on Dec 24–25.
- **Evaluators:** METR (Dec 22) and Apollo (Dec 17) are already catalogued.
- **New non-allowlisted evaluator:** Neo Research (Singapore), "Evaluating Kimi K3 for Misalignment Risks" (September 2026). I read the PDF in full and filed an allowlist proposal (Task 8).

## Task 3: Citation mining

- **Hy4 card:** it cites ALICE (alice.io) and Fangcun as external testers. Their results appear only inside Tencent's card, and ALICE has no standalone report to catalogue. Hy4 preview is catalogued.
- **Kimi report:** its references are benchmarks and frameworks only, so there was nothing to propose.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

`blocked_escalations`, `phase_a_summary.blocked` and `not_found` are all empty.

## Task 6: Document updates

- **Top 5:** v1304, v1827, v1056, v773, v1170. All were judged noise in earlier runs, and v1827 was zero-width-only yesterday.
- **Re-check of v1056 (Fangcun DeepSeek eval):** it is PDF figure and TOC re-extraction (page numbers, scattered figure-label characters). No annotations were made.

## Task 7: Friction

One entry:
- **2026-12-27T06:29:04Z (`recurrence` of 2026-12-25T06:27:46Z):** the top 5 is again entirely noise versions.

## Task 8: Proposals

One filed: **"Allowlist Neo Research (Singapore evaluator; Kimi K3 misalignment evaluation uncatalogued)"** (2026-12-27).
