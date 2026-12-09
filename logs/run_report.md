# Run report — 2026-12-09T06:20Z-local

The last agent success was 2026-12-08T06:26Z, so the search used the 72 h minimum window (since 2026-12-06). Today is Wednesday, so there was no retrospective sweep. Amazon was newly added to `sources.generated.yaml` today (origin openrouter) and had no rows, so I gave it a targeted back-search, described under Task 2.

## Proposals and validator verdicts

| Proposal | Verdict |
|---|---|
| add Google DeepMind Nano Banana 3 model card (2026-12-08), model_card, `societal_harm`, closed | **written** (doc 519, `google-deepmind-nano-banana-3-model-card`) |
| add UK AISI "Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges" (2026-12-08), independent_eval, `cyber`, restricted | **written** (doc 520, `uk-aisi-kimi-k3-1-pro-independent-eval`) |
| add Meta Muse Ember 1.1 Evaluation Methodology PDF (2026-12-08), other, no safety evals, closed | **written** (doc 521, `meta-muse-ember-1-1-other`) |
| add Amazon Ergo AWS AI Service Card (2026-12-01), system_card, `cbrn`/`cyber`/`harmful_manipulation`/`loss_of_control`, open_weight_restrictive | **written** (doc 522, `amazon-amazon-ergo-1-0-system-card`) |
| add Amazon Ergo HF model card (2026-12-01), model_card, no safety evals, open_weight_restrictive | **written** (doc 523, `amazon-amazon-ergo-1-0-model-card`) |
| add Amazon "Evaluating Nova 2.0 Lite under Amazon's FMSF" (arXiv, 2026-01-27), system_card, `cbrn`/`cyber`/`loss_of_control`, closed | **written** (doc 524, `amazon-amazon-nova-2-0-lite-system-card`) |
| field_update related_urls on `minimax-minimax-m4-model-card`: add the HF Papers page (2612.11484) as `paper` | **written** |
| field_update related_urls on `google-deepmind-nano-banana-3-model-card`: add the Nano-Banana-3-Model-Card.pdf as `full_document` | **written** |

## Task 1: Phase A candidates (first_seen 2026-12-09, 58 links)

**Added:**

- **Nano Banana 3 model card.** Its safety content is:
  - child-safety human red teaming;
  - a frontier safety assessment deferred to the Gemini 3.1 Pro, 3.7 Flash and 4 Hydrogen results.

  It is tagged `societal_harm` like the Nano Banana 2.1 row. The date (Dec 8) comes from The Keyword post. The card itself says only "December 2026". I recorded the PDF copy as `full_document` for the operator sweep.
- **UK AISI Kimi K3.1 Pro post.** It reports named-model results on three new cyber ranges:
  - Kimi K3.1 Pro solved Doing Life 3/10, against 2/10 for Mythos 5.
  - Kimi solved DL Advanced 1/10.
  - Neither model solved Zero Energy, which GPT-6 Astra and GPT-6.2 Astra solve in every completed run.

  It is marked `restricted` because it names Mythos 5.
- **Muse Ember 1.1.**
  - The launch post links its report at `research.meta.ai/static/muse-ember-1-1-evaluation-methodology`. The `ai.meta.com/static/...` variant returns 404.
  - This mirrors the cataloged Muse Ember 1.0 row, which uses the eval report as canonical and the blog as `announcement`, with doc_type other.
  - The post's safety paragraph (MSSF, below thresholds) reports no results, so `has_safety_evals` is false.
- **Amazon Ergo.** Ergo is a 1.1T/55B-active open-weight model under a custom license with an AUP, launched 2026-12-01. It has two separate primary documents:
  - **AWS AI Service Card:** FMSF results, with Alice.io for CBRN and manipulation, Gray Swan for cyber, a LoC deception probe, and >90% automated red-team resilience.
  - **HF model card:** benchmarks, with only qualitative safety text.

  Amazon says a Frontier Model Safety Report is forthcoming and has not yet published it. It will be watched for.

**Skipped:**
- **MiniMax-M4 HF paper:** this is the arXiv posting of the already-cataloged technical report. It was added as a related `paper` URL, not a new row.
- **Apollo "Rare Events May Dominate Misalignment Risk" (Dec 3):** a statistical analysis of 25,400 pooled Apollo coding-agent sessions. It evaluates no named model, so it fails the system-card test.
- **RAND RRA5277-1 (Dec 8):** an "if-then" governance framework for AI-enabled biotools. It evaluates no named model.
- **Anthropic "A new dwarf planet, hidden in public data":** a science showcase, not model documentation.
- **deepmind.google/models/nano-banana/:** the product page.
- **Meta research blog nav link:** duplicates the Muse Ember 1.1 post.
- **Amazon-FMR navigation and profile links, Ergo-bf16/-mxfp8/-dspark:** precision variants and a draft model.
- **Qwen/Tencent/NVIDIA/MiniMax research papers, NVIDIA datasets and SimReady discussions, Kumo tabular predictor, EgoHand, HF profile pages:** none of these are model documentation.

Candidates with earlier first_seen dates were triaged in previous runs.

## Task 2: Targeted web search

**Queries:**
- "system card" Dec 8 2026
- new model releases Dec 9 2026
- trusted/restricted access programs, December 2026
- LSVP / Cyber Verification Program / GPT-Rosalind / Gemini for Science, December 2026
- METR / Apollo / CAISI / SecureBio reports, December 2026
- GLM-5.5 / DeepSeek V5 / Grok 4.8 / Claude Opus 5.6
- Amazon Nova model cards and FMSF reports

**Results:**
- **Nothing new in the window beyond the Phase A leads.** GPT-6.2 Cyber, the Dec 1 GPT-6.2 Sol card and the SecureBio GPT-6.2 Astra report are already cataloged.
- **Not yet released:** Claude Opus/Sonnet 5.6, Grok 4.8 (predicted for Dec 10), and GLM-5.5. A tracker listing "Devstral 2 / GLM 4.6V" dates from 2025 and is stale.
- **Amazon back-search:**
  - Found and added the Nova 2.0 Lite FMSF report. It is Amazon-authored, describes itself as a "system-card-style disclosure", and dates from 2026-01-27, after the scope floor. arXiv is the only host I found.
  - The Amazon Nova 2 technical report and model card is dated 2025-12-02, before the scope floor, so it was skipped.
  - Press reports that Amazon wound down most Nova models in mid-2026.

## Task 3: Citation mining

- **Nano Banana 3** cites the Gemini 3.6 Flash, 3.7 Flash, 3.1 Pro and 4 Hydrogen cards. All are cataloged.
- **The AISI post** cites:
  - the July open-weight gap post (cataloged as `uk-aisi-glm-5-2-independent-eval`);
  - the Zero Energy report (cataloged);
  - an NCSC blog (not allowlisted);
  - an arXiv open-weight risk-management review, which evaluates no model.
- **The Ergo service card** points to a forthcoming FMSF report that has not been published.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

`blocked_escalations`, `phase_a_summary.blocked` and `not_found` are all empty.

## Task 6: Document updates

The queue is unchanged. The top 5 (v1304, v1056, v773, v1170, v924) are the same entries that earlier runs judged to be extraction noise, so nothing was proposed. This is already recorded in the friction log (recurrences of 2026-10-06T06:29:48Z) and was not re-logged.

## Task 7: Friction

None logged. Recipes:
- **Publication dates:** `curl` is refused by the Bash guard, and read_doc.py's extracted text drops byline dates. WebFetch answered "what is the publication date" reliably for The Keyword, AISI, Meta and aboutamazon.
- **HF repo metadata:** `read_doc.py --raw https://huggingface.co/api/models/<repo>` returns the JSON with createdAt, gated status and license.

## Task 8: Proposals

None.
