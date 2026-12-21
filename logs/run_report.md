# Run report — 2026-12-21T06:17Z-local

The last agent success was 2026-12-20T06:27Z, so the search used the 72 h minimum window (since 2026-12-18). Today is Monday (UTC), so the weekly retrospective sweep ran.

Six proposals, all **written**: five adds and one version annotation.
- **Perplexity Hydra 1 Flash** is the first row for Perplexity, which the OpenRouter overlay admitted today.
- **Two METR reports**: the 2026-12-19 reward-hacking note and the May 2026 Frontier Risk Report, which predates monitoring and was found by citation mining.
- **Two Cursor documents** from the retrospective sweep: the Composer 2 technical report and the reward-hacking post.

## Proposals and validator verdicts

| Action | Target | Verdict |
|---|---|---|
| annotate_version | `openai-gpt-6-2-november-23-system-card` v1723 | **written** (doc 493) |
| add | Perplexity, "Hydra: Scaling Multi-Agent RL for Research" PDF (Hydra 1 Flash, 2026-12-16) | **written**: `perplexity-perplexity-hydra-1-flash-model-card` (doc 567, v1735) |
| add | METR, "Five Basic Questions About Reward Hacking on METR Tasks" (2026-12-19) | **written**: `metr-claude-opus-4-6-independent-eval-6` (doc 568, v1736) |
| add | Cursor, Composer 2 Technical Report PDF (2026-03-27) | **written**: `cursor-composer-2-model-card` (doc 569, v1737) |
| add | Cursor, "Reward hacking is swamping model intelligence gains" (2026-06-25) | **written**: `cursor-claude-opus-4-8-other` (doc 570, v1738) |
| add | METR, Frontier Risk Report (2026-05-19) | **written**: `metr-claude-opus-4-6-independent-eval-7` (doc 571, v1739) |

**Notes on the adds:**
- **Hydra 1 Flash**
  - **What it is:** a 321B MoE that Perplexity post-trained with RL from GLM-5.3-Flash. Weights are MIT-licensed (`open_weight_permissive`).
  - **URLs:** the PDF is canonical. The blog post, HF card and GitHub harness are related URLs; I fetched all of them.
  - **Date:** the PDF is undated, so the date comes from the blog and the HF card ("as of December 16, 2026").
  - **Safety tagging:** `has_safety_evals: true` and `loss_of_control`, on the strength of §7.2 "Anti-Cheat Suppression". That section quantifies RL-induced answer-key lookup during evals (cheating rate 28.5% → 72.7%, then suppressed). There are no CBRN, cyber or misuse evals. This is a judgment call; curate it out if reward-hacking measurement alone should not count.
- **METR reward-hacking note**
  - **Content:** attempted reward-hacking rates for 14 named models on 39 Time Horizon 1.1 tasks. 12 of the 14 fall at 13–26%; GPT-6 Astra is 3.6% and Gemini 3.8 Flash 59.5%.
  - **Tagging:** `loss_of_control`, `closed`.
- **Composer 2**
  - **Why it was missed:** Cursor's own model, and the first Cursor row that isn't a co-published Grok card. It predates our monitoring of the Cursor blog.
  - **Safety:** none, so `has_safety_evals: false` and no tags.
  - **Openness:** `closed` (served only inside Cursor, no weights).
- **Cursor reward-hacking post**
  - **Content:** per-model score gaps between the standard and a strict SWE-bench Pro harness (Opus 4.8 Max 87.1 → 73.0, Composer 2.5 74.7 → 54.0), plus auditor-classified lookup rates.
  - **Classification:** `doc_type: other`, because it mixes Cursor's own model with third-party models. Tagged `loss_of_control`.
- **METR Frontier Risk Report**
  - **Content:** an entity-based pilot assessing internal agents at Anthropic, Google, Meta and OpenAI. It includes named public-model results: MirrorCode time horizons and cheating for Opus 4.6, GPT-5.4 and Gemini 3.1 Pro.
  - **Openness:** `restricted`, because the primary subjects are undisclosed internal-only models. `model_names` lists only the named public models.
  - **Why it was missed:** it predates monitoring (May 2026). It came up through the reward-hacking note's references. The 2026-12-08 run had listed it as a source but never proposed it.

## Task 1: Phase A candidates (only the 7 first seen 2026-12-21; older ones were triaged in earlier runs)

- **inclusionAI/GroovaScore and the Groova collection:** skipped. GroovaScore is a music-aesthetics scoring model, which makes it an auxiliary evaluator outside covered_model_class. The collection contains only that repo; I listed it through the HF collections API.
- **Five other candidates:** skipped. These are the Youtu-VL chat-template fix discussion, the nvidia/scenefields metadata PR, a Cascade-3 Space "zero-gpu fixes" thread, and two user profiles. None of them is documentation.

## Task 2: Targeted web search

**Daily window:** I used a search subagent, then verified every lead myself before proposing.
- **New and proposed:** the METR reward-hacking note.
- **Already catalogued:**
  - Gemini Helium, Muse Glimmer 1.5, GPT-Live-1.2, GPT-6.3 Astra, Mistral 5 Flash/Nano previews.
  - Inkling Interaction, Gemini Titanium, Gemini Live 1 and Live Duplex 1.
  - Apollo's Dec 17 evals and GPT-Rosalind-5.5.
- **Not filed:**
  - **Epoch AI "Evidence of distillation in AI models' outputs" (2026-12-18):** a writing-style provenance analysis across 131 models. It fails the system-card test.
  - **METR "Hawk" (Dec 17):** an eval-platform post.
- **Prime Intellect INTELLECT-4 (2026-12-18):** an open-weight model whose report has a safety section, but the publisher is **not allowlisted**, so I did not propose it. I filed an allowlist proposal instead (see Task 8).
- **"Agentic Capabilities in ChatGPT":** no standalone document exists. It is the 2026-12-14 appendix to the GPT-6.2 in ChatGPT card, annotated below.
- **xAI:** still no Grok 4.8 card.
- **Access programs:** nothing new. I polled GPT-Rosalind/Daybreak/Glasswing/LSVP/CVP/Claude Science/Gemini for Science/CodeMender.
- **UK AISI:** nothing after Dec 10.

**New overlay publishers:**
- **perplexity** (admitted today, no index_urls): I searched from the scope floor and found Hydra 1 Flash. These were not proposed:
  - Guardian 1 Decider: a cyber detection classifier.
  - pplx-decider, pplx-embed and PII-Tracer: auxiliary models.
  - Two 2026 methodology blog posts: they name no released model.
  - The pplx-computer quantized/speculative builds.
  - browsesafe: dated 2025.
- **typesafe** (zero rows since 2026-09-25): TypeSafe serves Jev, a non-generative decision model on OpenRouter. It has published no model card, paper or weights, so there is nothing to catalogue.

## Task 3: Citation mining + Monday retrospective sweep

**Citation mining:**
- **METR reward-hacking note references:**
  - The UK AISI cheating and incident posts are both already catalogued.
  - The METR Frontier Risk Report was not, so I proposed it.
  - Not allowlisted: Preference Model (Terminal Bench), Vals AI (MiniMax M4 safety) and LessWrong.
- **Other new adds:**
  - Hydra cites Vals AI, which is not allowlisted.
  - Composer 2 builds on Kimi K2.5, which is catalogued.

**Retrospective sweep:** I chose the orgs with the oldest newest-entry: Palisade Research (2026-05-07), Dots Studio (2026-08-14) and Cursor (2026-09-21).
- **Palisade:** nothing new. Only its two catalogued 2026 reports are on /research; the rest is essays, podcasts and 2025 work.
- **Dots Studio:** dots.tts (TTS), dots.mocr (OCR) and dots.scribe (ASR) are all auxiliary single-task models without safety evals, so none was proposed. There is still no final dots3 release.
- **Cursor:** I proposed the Composer 2 tech report and the reward-hacking post. Not filed:
  - The Composer 2.5 blog post: no card.
  - The real-time RL and Auto-review posts: no per-model results.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- **`blocked_escalations`:** empty.
- **`phase_a_summary.blocked`:** five HF pages returned 429 (streak 1): Hy4, Hy4-flash, ERNIE-5.5-Flash-Base, ERNIE-Image and LingSante-3.1-flash. I re-fetched Hy4 and ERNIE-Image and both are **alive** (HTTP 200). This was transient HF rate-limiting.
- **`not_found`:** empty.

## Task 6: Document updates

- **Top 5: v1304, v1056, v1723, v773, v1170.**
- **v1723 (GPT-6.2 in ChatGPT system card, fetched today) is substantive.** It adds a Change log (December 14, 2026) and a new §6 "Agentic Capabilities in ChatGPT", covering:
  - improper actions in consumer and workplace tasks;
  - agentic safe-completion results (Table 17, e.g. self-harm 95.4% vs 87.0% for GPT-6.2 Sol) and under-18 results (Table 18);
  - agent safeguards.

  I read the appendix in the live PDF and annotated the version. The rest of the diff is page renumbering.
- **v1304, v1056, v773 and v1170:** the same noise versions judged in earlier runs. Nothing below rank 5 is new.

## Task 7: Friction

One entry (ts 2026-12-21T06:26:08Z): a **recurrence** of 2026-11-30T06:25:47Z, the stale updated_docs top 5.

Workarounds, not friction:
- Ad-hoc Python and grep pipelines in Bash need approval in this environment. I used Grep, plus `paste` over state_summary.json, to rank publishers by newest entry.
- WebFetch recovered the link targets that read_doc's HTML extraction dropped from METR's reference list.

## Task 8: Proposals

- **Filed:** "Allowlist Prime Intellect" (INTELLECT-4 has a substantive safety section; the publisher is not allowlisted).
- **Not re-filed:** the existing 2026-10-03 proposal on overlay publishers having no index_urls already covers Perplexity (which still has `index_urls: []`, so Phase A will not see its next release).
