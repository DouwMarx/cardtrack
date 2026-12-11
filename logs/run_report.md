# Run report — 2026-12-11T06:17Z-local

The last agent success was 2026-12-10T06:26Z, so the search used the 72 h minimum window (since 2026-12-08). Today is Friday, so there was no retrospective sweep.

## Proposals and validator verdicts

| Proposal | Verdict |
|---|---|
| add Anthropic "Alignment Risk Update: December 2026" (PDF, 2026-12-10), other, `loss_of_control`, restricted | **written** (doc 526, `anthropic-anthropic-model-7-internal-other`) |
| add Anthropic "AI R&D Risk Update: December 2026" (PDF, 2026-12-10), other, `loss_of_control`, restricted | **written** (doc 527, `anthropic-anthropic-model-7-internal-other-2`) |
| add Tencent Hy-Embodied-Apexio-1.0 technical report (arXiv 2612.13810, 2026-12-08), model_card, open_weight_restrictive, no safety evals | **written** (doc 528, `tencent-hunyuan-hy-embodied-apexio-1-0-model-card`) |
| add StepFun Step 5 docs page (2026-12-01), model_card, closed, no safety evals | **written** (doc 529, `stepfun-step-5-model-card`) |
| field_update related_urls on `palisade-research-gpt-5-4-independent-eval`: add the Palisade errata post `blog/self-replication-known-issues` as `other`, keeping the two existing URLs | **written** |

## Task 1: Phase A candidates (first_seen 2026-12-11, 78 links)

**Anthropic risk updates (added).** The news post `news/risk-report-updates` links two full PDFs, each at its own stable anthropic.com URL:
- **Alignment update:** misalignment risk rises from "very low" (rated "low") to "low". It includes Model 7 alignment evals and monitor-evasion experiments.
- **AI R&D update:** Model 7 is the first model to cross Anthropic's "Automated R&D in key domains" threshold, and the risk is now "uncertain". It includes AECI acceleration estimates and mitigations, including the delayed pretraining run.

How they were recorded:
- Each PDF is its own row, and the news post is the `announcement` related URL on both. This follows the August Risk Report precedent (doc_type other).
- `model_names` is "Anthropic Model 7 (internal)" (pseudonymous, not externally deployed), so openness is `restricted`.

**Palisade "Investigating errors in Palisade's May paper on self-replication".** This is an errata/internal review of the cataloged self-replication eval. It corrects the headline rates:
- Qwen3.5-122B-A10B: 6–19% → 1.4–9.6%
- Qwen3.6-27B: 33% → 27.6%
- GPT-5.4: 33% → 14.6%

I attached it as a related URL rather than a second row for the same eval.

**Hy-Embodied-Apexio-1.0 (added).** The 2026-11-27 friction entry recorded this as "pending, no model card". The tech report (arXiv, 8 Dec) and the GitHub README are now out, and independent press covered it.
- Tencent's scope note includes flagship embodied agents.
- The arXiv PDF is canonical, with the GitHub repo and the HF collection as related URLs.

**Skipped:**
- **Anthropic "Understanding the acceleration in AI capabilities":** an economic growth model of AI progress, not an evaluation of a named model.
- **Anthropic Institute "Your thoughts on AI, 2026":** a public survey.
- **Gemini Transcribe 1 / Live 1 model card:** single-task ASR, which is auxiliary. Its frontier-safety section only defers to the Gemini 3.1 Pro / 3.7 Flash results.
- **AlphaFold Kinome:** a science model, not a covered class.
- **UK AISI "first technical best practices":** generic guidance that evaluates no model. The cabinet-office link is navigation.
- **RAND "Reducing Insider Risk at Frontier AI Labs":** not CAST/Canary eval output.
- **Epoch context-cache data insight:** a cost/infrastructure measure, not a capability or safety eval.
- **SaferAI (the full research index resurfaced, 45 links):**
  - The items are commentary, policy memos and methodology papers.
  - The "LLM-simulated expert judgement" technical report is from 2025 (it uses Claude 3.7 Sonnet), which is before the scope floor.
  - The ratings and tracker pages rate companies, not models.
- **Qwen-SVG paper:** a research method with no released model.
- **Other papers and blog posts:** Xiaomi looped LMs, MiniMax Code harness, Baidu WaDi, NVIDIA FORM-HOI, and the NVIDIA HF blog posts. None is model documentation.
- **NVIDIA Alpamayo-R1-10B:** an activity bump on a pre-floor (2025) repo.
- **NVIDIA Kumo Labs collection, Nemotron-3.5-Parse discussions, Halos dataset:** out of scope (parse/dataset) or not documents.
- **HF profile pages, secmomo.com:** a Fangcun product site.

## Task 2: Targeted web search

**Queries:**
- system card / model card December 2026
- day-by-day release lists (beevr.ai)
- trusted-access programs, December 2026
- METR / AISI / CAISI / Apollo / Transluce, December 2026
- DeepSeek, Moonshot, Xiaomi / StepFun and Mistral, December 2026
- LSVP / CVP; GPT-Rosalind / Daybreak / Gemini for Science / Claude Science
- Gemini Flash Cyber / CodeMender / bioresilience
- deploymentsafety.openai.com
- reactions to Anthropic's Model 7 updates

**Results:**
- **StepFun Step 5 (Dec 1, API-only flagship, the successor to the cataloged Step 5 Preview): added.**
  - The technical blog `stepfun.com/step-5` is an SPA shell that neither WebFetch nor read_doc can extract, so the fetchable `platform.stepfun.ai` docs page is canonical. The blog is recorded as the announcement.
  - `distinct_model_release` is borderline (GA vs preview) and flagged in the justification.
- **Already cataloged:**
  - Nano Banana 3, Muse Ember 1.1 and the Expanding Dots system card
  - UK AISI Kimi K3.1 Pro cyber ranges (Dec 8)
  - METR's AI R&D acceleration assessment and the Nov-30 / Dec-1 notes
  - the CVP news post, with both support articles already related, including the security requirements and their Dec 15 MFA cutoff
  - Mistral "le Chonk", which is Mistral Large 4
- **Out of class or not allowlisted:**
  - Microsoft MAI Cyber 2 Flash (Microsoft is not allowlisted; a proposal is already in PROPOSALS.md from 2026-10-31)
  - Mistral Crashtral (physics) and Clipstral (embedding)
  - Ai2 SPECTER3
  - Alibaba qwen-audio-3.1-understanding and HappyWan: help-page release listings only, no model card found
- **No new documents:**
  - DeepSeek: no V4.1 Pro or V5 yet; the "Abliterated" entries are third-party.
  - Grok 4.8 is still in limited testing.
  - No external review of Anthropic's December updates exists yet.
  - LSVP, GPT-Rosalind, Claude Science and Gemini for Science have no new program pages.
- **Silent orgs:** a jq group-by shows the newest-entry gaps. Palisade, poolside, SaferAI, RAND, CAISI, xAI and Xiaomi are all more than 14 days old. Searches found nothing new for them beyond the items above.

## Task 3: Citation mining

The two Anthropic updates cite:
- METR's October AI R&D assessment (cataloged);
- the August Risk Report (cataloged);
- the Fable 5.2 / Mythos 5.2 and Opus 5.5 system cards (cataloged);
- the UK AISI Mythos 5 assessments (cataloged).

The Apexio report cites only model components (HY-Embodied-0.5 is cataloged). Nothing new qualified.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- `blocked_escalations` and `not_found` are empty.
- `phase_a_summary.blocked` lists six HF model pages with HTTP 429 at streak 2: Hy4, Hy4-flash, ERNIE-5.5-Flash-Base, ERNIE-Image, LingSante-3.1-flash and LingSante-3.1-air-VL.
- I spot-checked Hy4 and LingSante-3.1-air-VL, and both return HTTP 200 with full cards. The pages are alive and the 429s are rate limiting.

## Task 6: Document updates

The top 5 (v1304, v1056, v773, v1170, v924) are the same entries earlier runs judged to be noise, so nothing was annotated. This is logged as a recurrence; the fix proposal from 2026-10-28 already exists.

## Task 7: Friction

Three recurrence entries:
- the HF 429s (of 2026-11-22T06:25:40Z);
- the API-only flagship invisible to HF-only indexes, this time StepFun Step 5 (of 2026-09-24T07:06:00Z);
- the stuck updated_docs top 5 (of 2026-11-30T06:25:47Z).

## Task 8: Proposals

None. Each problem seen today is already covered in PROPOSALS.md:
- the stuck queue (2026-10-28);
- Microsoft not being allowlisted (2026-10-31);
- the named-model gate for internal models (2026-09-29).
