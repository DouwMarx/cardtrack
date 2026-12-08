# Run report — 2026-12-08T06:16Z-local

The last agent success was 2026-12-07T06:29Z, so the search used the 72 h minimum window (since 2026-12-05). Today is Tuesday, so there was no retrospective sweep.

## Proposals and validator verdicts

| Proposal | Verdict |
|---|---|
| add METR "Summary of METR's predeployment evaluation of Claude Mythos 5.2" (metr.org/blog/2026-11-09-claude-mythos-5-2/), independent_eval, `loss_of_control`, restricted | **written** (doc 514, `metr-claude-mythos-5-2-independent-eval`) |
| add METR "Summary of METR's predeployment evaluation of Claude Mythos 5.1" (metr.org/blog/2026-09-01-claude-mythos-5-1/), independent_eval, `loss_of_control`, restricted | **written** (doc 515, `metr-claude-mythos-5-1-independent-eval`) |
| add METR "Summary of METR's predeployment evaluation of Claude Mythos 5" (metr.org/blog/2026-06-09-claude-mythos-5/), independent_eval, `loss_of_control`, restricted | **written** (doc 516, `metr-claude-mythos-5-independent-eval-2`) |
| add UK AISI "What have we learnt about how AI systems can influence people?" (2026-12-07), independent_eval, `harmful_manipulation`, closed | **written** (doc 517, `uk-aisi-gpt-5-6-sol-independent-eval`) |
| add inclusionAI Ling-3.2-flash HF model card (weights published 2026-12-07, MIT), model_card, no safety evals, open_weight_permissive | **written** (doc 518, `inclusion-ai-ling-3-2-flash-model-card`) |

## Task 1: Phase A candidates (first_seen 2026-12-08, 20 links)

**METR Mythos 5, 5.1 and 5.2 summaries** were first seen on the METR blog index today, although they are dated 2026-06-09, 09-01 and 11-09. All three were added.
- Each is METR's own copy of the pre-deployment AI R&D assessment that is co-published in the matching Anthropic system card. The notes field cross-references the Anthropic card, and each row has a `co_published` related URL.
- The Mythos 5.2 summary says METR's later AI R&D acceleration assessment calls the evaluated snapshot "Model 3 Early".
- The late appearance on the index suggests METR back-posted these summaries. This needs no action.

**UK AISI human-influence synthesis (Dec 7)**: added under admit_and_flag. It is a retrospective across about two years of studies, but it reports named-model results:
- new goal-inference results: GPT-5.6 Sol about 62%, Qwen 3.8-Max 57%, GPT-4o 38%, humans 44%;
- Claude Opus 4.6 fundraising, and its identity disclosure dropping from about 90% to under 5% with a one-line system-prompt instruction;
- Llama 3.1 8B fine-tuning uplift.

The underlying goal-inference paper is on OpenReview, which is not an allowlisted publisher. It is recorded as a related `paper` URL.

**Ling-3.2-flash**: added. Yesterday it was API-only (HF returned 401), so there was no proposable document. Today the HF repo is public:
- created 2026-12-07, MIT license, not gated;
- 560B total / 25B active parameters, native multimodal MoE;
- benchmark results only, no safety evals.

Notability: Ant Ling announced it on X, and independent outlets covered the open-weight release (pasqualepillitteri.it, i10x.ai, explainx.ai).

**Skipped:**
- Anthropic "Can coding agents accelerate social science?" is an RCT of researcher productivity with Claude Code (a product). It does not evaluate a model's capabilities or safety, so it fails the system-card test.
- Epoch "EBR-bench: learning from practice" is a benchmark methodology/data insight comparing many models' learning gains. It assesses no named model.
- SecureBio Detection Updates, December 2026 (both the substack and securebio.org copies) are about wastewater/biosurveillance operations, not AI.
- NVIDIA datasets (Nemotron-Image-Training-v3, VLM datasets, Pretraining-Code-v2, SWE, SFT-Safety-v1) are datasets, not models.
- Also skipped: Cosmos3 link-fix discussions, the "Nanolize Code with Agents" paper, and HF profile pages.

Candidates first seen on earlier dates were triaged in previous runs.

## Task 2: Targeted web search

**Queries:**
- "system card" December 7 2026
- model card / open-weight releases, December 2026
- trusted/restricted access and verification programs, December 2026
- METR / Apollo / AISI / CAISI evaluation reports, December 2026
- Anthropic / OpenAI / DeepMind launches around Dec 8
- Gemini for Science / Claude Science / GPT-Rosalind / LSVP, December 2026
- DeepSeek / Kimi / GLM / Grok, early December

**Results:**
- **Qwen4-35B-A3B (Dec 4)** and **MiniMax M4** are already cataloged.
- **Gemini 4 Carbon** (gated) already has access-policy, model-card, system-card and eval rows.
- **Not yet released:**
  - Claude Sonnet/Opus 5.6 (Anthropic said on Nov 30 that the release is delayed pending classifier work)
  - Gemini 4 Krypton
  - GPT-6.3 Astra (gray testing)
  - Grok 4.8
  - GLM-5.5
- **"DeepSeek V4.1 Flash Abliterated" / "Kimi K3.1 Pro Abliterated"** are community uncensored re-uploads picked up by trackers, not lab releases.
- **Anthropic Guest Investigator Program for life sciences** (anthropic.com/news/open-call-guest-investigators-life-sciences, 2026-10-23): read and skipped. It is a research-collaboration call in which Anthropic researchers run the models for the participants. It names no model and gates no model capabilities, so it is not an `access_policy`. The page points to LSVP, which is already cataloged.

## Task 3: Citation mining

Today's METR adds cite three things:
- METR's Frontier Risk Report (Feb–Mar 2026), already cataloged as `metr-claude-opus-4-6-independent-eval`;
- METR's Independent Assessment of AI R&D Acceleration at Anthropic, already cataloged as `metr-claude-mythos-preview-independent-eval`;
- the LMCA dataset paper (Cooper et al., 2026), a dataset and not a model eval.

The AISI post cites the earlier RealityTest study (already cataloged) and an OpenReview paper (not allowlisted). Nothing new to propose.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

`blocked_escalations` is empty, and so is `not_found`. `phase_a_summary.blocked` lists 8 HF URLs, each with HTTP 429 and a streak of 1, which is HF rate limiting. I spot-checked Qwen/Qwen4-35B-A3B and tencent/Hy4-flash with read_doc.py, and both returned HTTP 200. All 8 are treated as alive.

## Task 6: Document updates

The updated_docs list is unchanged from yesterday: the newest fetched_at is 2026-12-06, and today's 11 new versions were furniture-only. The top 5 (v1304, v1056, v773, v1170, v924) were judged extraction noise in earlier runs, so nothing was proposed.

## Task 7: Friction

None logged. Inline python and `>` redirects to /tmp are refused by the Bash guard. The workaround is to pipe read_doc.py output to `head`/`grep` and use `jq` on the state summary. That is a recipe, not friction.

## Task 8: Proposals

None.
