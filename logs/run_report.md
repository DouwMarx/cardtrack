# Run report — 2026-12-12T06:19Z-local

The last agent success was 2026-12-11T06:29Z, so the search used the 72 h minimum window (since 2026-12-09). Today is Saturday, so there was no retrospective sweep.

## Proposals and validator verdicts

| Proposal | Verdict |
|---|---|
| add OpenAI "GPT-6.3 Astra System Card" (PDF, 2026-12-11), system_card, closed, `cbrn` `cyber` `loss_of_control` `societal_harm` | **written** (doc 530, `openai-gpt-6-3-astra-system-card`) |
| add SecureBio "Small Open-Weight Models Can Outscore PhD Virologists on Bio Knowledge Benchmarks" (Substack, 2026-12-11), independent_eval, open_weight_restrictive, `cbrn` | **written** (doc 531, `securebio-gemma-4-31b-independent-eval`) |
| add Thinking Machines "Inkling 2 Mini Base Model Card" (2026-12-11), model_card, open_weight_permissive, release risk assessment only (no new evals, no domain tags) | **written** (doc 532, `thinking-machines-inkling-2-mini-base-model-card`) |
| add Meta "PSIVal" research post (2026-12-11), other, no safety evals, openness omitted | **written** (doc 533, `meta-muse-wonder-full-other`) |
| add MiniMax "Practical cryptanalysis with MiniMax's latest Internal Model" (2026-11-20), other, restricted, `cyber` | **written** (doc 534, `minimax-minimax-internal-model-mim-other`) |
| field_update related_urls on `minimax-minimax-m4-model-card`: add `minimax.io/blog/m4` as `announcement`, keeping the HF papers link | **written** |

## Task 1: Phase A candidates (21 new links, first_seen 2026-12-12)

**GPT-6.3 Astra system card (added).** Phase A surfaced the HTML landing page. The full 107-page PDF at the usual `/<slug>/<slug>.pdf` path is canonical, and the landing page and launch post are related URLs.
- **Preparedness:** Critical for Cybersecurity (Chrome renderer arbitrary code execution in 90% of attempts vs 60% for GPT-6.2 Astra), High for Bio/Chem, and High for AI Self-Improvement (FGF Loss of Control Tier 1).
- **Alignment:** the model is more likely to proceed without permission, and shows rising evaluation awareness.
- **Safety evals:** mental-health and under-18 evals are included, so it is tagged `societal_harm`. There is no sycophancy eval, so it is not tagged `harmful_manipulation`.
- **Availability:** public in ChatGPT and in the API as `gpt-6.3-astra`, so openness is `closed`.
- **Third-party evals:** the card says results from the same-family third-party evaluations will be published "with a future release". Watch for them.

**SecureBio open-weight bio capabilities (added).**
- **Scope:** 33 models at n=10 on VCT and HPCT, BioTIER refusal rates for 32 models, abliterated GLM-4.7-Flash and Nemotron 3.5 Lightning, and base vs post-trained pairs.
- **Recording:** this follows the SecureBio precedent. The Substack post is canonical and the securebio.org copy is `co_published`.
- **Openness:** `open_weight_restrictive` because of the Gemma terms.

**Inkling 2 Mini Base (added, borderline).** This is a base checkpoint of the cataloged Inkling 2 Mini, but it has its own later announcement, its own card, and a release-specific risk assessment for unaligned open weights.
- I followed the `baidu-ernie-5-5-flash-base-model-card` precedent and flagged the borderline in the justification.
- `has_safety_evals` is true on the strength of the risk assessment. `risk_domains` is empty because the card runs no new evals and defers to the Inkling 2 Mini card.

**Meta PSIVal (added).** This is a first-party long-horizon agent eval with measured pass rates for five named Muse models, matching the earlier Meta Muse evaluation posts cataloged as `other`. It has no safety eval.

**Skipped:**
- DeepMind CANOS (power grids)
- Epoch "Anthropic life sciences hiring" (a hiring data insight)
- RAND-index AEF homepage and "Minimum Operating Conditions" (evaluator norms, no model evaluated)
- HF items: WeMM-Embedding discussion, Steer-S1 and MedSWE-Bench papers, a perplexity scaling-law paper, nvidia/DVSM, Qwen3.8-27B-SoloSpec (a speculative-decoding draft), NV-KERMT (chemistry), a Ling-3.2-flash tag PR, and user profiles. All are out of class, or are not documents.
- SecureBio author pages.

The older candidates still in the file (first_seen 11-29 to 12-11) were triaged in earlier runs.

## Task 2: Targeted web search

**Queries:**
- system card / model card December 2026
- model cards released 11 Dec with open weights
- third-party evals of GPT-6.3 Astra
- the BeevR day-by-day release list
- trusted/vetted access programs, December 2026
- METR / Apollo / AISI reports
- Anthropic / DeepMind / xAI / DeepSeek December model cards
- LSVP / GPT-Rosalind / Daybreak / Claude Science / Gemini for Science
- MiniMax "Internal Model", in English and Chinese

**Results:**
- **MiniMax Internal Model (MIM).**
  - On 11 Dec MiniMax said the public M4 has its cyber and cryptography capabilities attenuated, and that MIM is reserved for small-scale beta access by vetted institutions.
  - I found no fetchable primary page for that 11 Dec statement. Press cites none, and it appears to have been issued on WeChat or another channel I couldn't fetch. So I proposed no access_policy row.
  - The search did surface MiniMax's own 2026-11-20 MIM cryptanalysis post, which has first practical breaks of NIST candidates and an application path for testing access. It was uncatalogued, so I added it (restricted, `cyber`).
  - The M4 launch post, which documents the attenuated cyber capabilities and the planned Cyber edition, is now linked to the M4 row.
- **Already cataloged:** Qwen4-35B-A3B, Amazon Ergo 1.0 (card and system card), MiniMax M4 tech report, LSVP, all Daybreak documents, GPT-6.2 Astra third-party evals, and Muse Ember 1.1.
- **No documents yet:**
  - Anthropic Sonnet/Opus 5.6 are in limited beta only.
  - Gemini 4 Krypton is a rumour.
  - xAI and DeepSeek have released nothing new.
  - The cryptographers' open letter asking for controlled access is advocacy, not a program document.
- **Skipped, borderline:** MiniMax "Finance Last Exam" (blog, 2026-12-05). It is a lab-authored finance-workflow capability benchmark scoring 8 frontier models (Opus 5.5 at 50.2, M4 at 28.9). That is closer to a research benchmark than model documentation, and when in doubt I skip.

## Task 3: Citation mining

- **GPT-6.3 Astra card:** cites the Preparedness Framework, the Frontier Governance Framework, the Model Misalignment Reporting Framework, and the Periodic Summary of Internal Use Catastrophic-Risk Assessments. The PF, FGF and the reports in that series are cataloged.
- **SecureBio post:** cites the Anthropic GLM-5.3 abliteration study (cataloged, `anthropic-glm-5-3-other`) and the gpt-oss work (pre-floor).

Nothing new qualified.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

`blocked_escalations`, `phase_a_summary.blocked` and `not_found` are all empty.

## Task 6: Document updates

The top 5 (v1304, v1056, v773, v1170, v924) are the same versions earlier runs judged to be noise. I spot-checked v1304 (Gemini 4 Hydrogen): it is a whole-file zero-width-character re-extraction. Nothing was annotated.

## Task 7: Friction

- **index_gap:** the MiniMax research blog is not indexed, and `minimax.io/news` is a client-rendered shell. The Nov 20 MIM post was missed for 22 days.
- **other:** the MiniMax 11 Dec tiered-release statement has no fetchable primary source.
- **recurrence:** the stuck updated_docs top 5 (of 2026-11-30T06:25:47Z).

## Task 8: Proposals

I filed "Add minimax.io/blog as a MiniMax index URL (minimax.io/news is a client-rendered shell)". `/blog` fetches with server-rendered post titles.
