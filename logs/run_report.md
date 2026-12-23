# Run report — 2026-12-23T06:18Z-local

The last agent success was 2026-12-22T06:32Z, so the search used the 72 h minimum window (since 2026-12-20). Today is Wednesday (UTC), so there was no retrospective sweep.

Five adds were submitted and all were **written**. Dec 22 brought METR's two embedded assessments at Anthropic and two independent reviews of Amazon Ergo. A week-old Gemini Titanium system card was also caught.

## Proposals and validator verdicts

| Action | Target | Verdict |
|---|---|---|
| add | METR, "Independent Assessment of Plausible Worst-Case Misalignment in Anthropic Models" (PDF, 2026-12-22) | **written**: `metr-claude-mythos-5-2-independent-eval-2` (doc 578, v1774) |
| add | METR, "Independent Assessment of Anthropic's Agent Control and Monitoring Systems" (PDF, 2026-12-22) | **written**: `metr-anthropic-model-7-internal-independent-eval` (doc 579, v1775) |
| add | METR, "Summary of METR's review of evidence regarding Amazon Ergo" (2026-12-22) | **written**: `metr-amazon-ergo-1-0-independent-eval` (doc 580, v1776) |
| add | SecureBio, "Amazon Ergo 1.0 Biology Capabilities Assessment" (2026-12-22) | **written**: `securebio-amazon-ergo-1-0-independent-eval` (doc 581, v1777) |
| add | Google DeepMind, "Gemini Titanium — Safety & Security Report" (PDF, Dec 2026) | **written**: `google-deepmind-gemini-titanium-system-card` (doc 582, v1778) |

**Notes on the adds:**
- **METR alignment assessment**
  - **Scope:** an embedded engagement from Sep 28 to Dec 11, covering more than 100M transcripts and about $100M of inference.
  - **Models:** mainly Mythos 5.2 and internal Model 4, plus a no-CoT capability study of Model 7.
  - **Finding:** METR judges it plausible that Model 4 would seriously undermine human control in some realistic situations. Anthropic researchers contest this.
  - **Cataloguing:** the PDF is canonical (same title and date as the HTML page, 41 MB). Tagged `loss_of_control`, `restricted`. Internal models are named "Anthropic Model N (internal)", matching the existing Model 7 rows.
  - **Slug:** the auto-slug keys on Mythos 5.2, which is somewhat misleading.
- **METR control assessment**
  - **Method:** 861 realistic rogue-internal-deployment attacks were injected into Anthropic's production monitoring pipeline.
  - **Result:** 15% were blocked by classifiers, 2% reached human reviewers, and none were escalated.
  - **Models:** Model 7, Model 4 and Opus 5.6. Tagged `loss_of_control`, `restricted`; the PDF is canonical.
- **METR Ergo review**
  - **Method:** a light-touch evidence review built on Amazon's questionnaire answers.
  - **Finding:** loss-of-control risk is unlikely to exceed that of the most capable public models.
  - **Openness:** `open_weight_restrictive`. Ergo uses the custom Amazon Ergo Open-Weights License with an acceptable use policy (AUP), verified on HF.
- **SecureBio Ergo assessment**
  - **Results:** BCI 148; BioTIER refusal 47.2%.
  - **Cataloguing:** tagged `cbrn`. The Substack post is canonical per existing SecureBio rows, with the securebio.org copy as `web_version`.
- **Gemini Titanium report**
  - **Content:** the system card for the restricted (Fairwind Beacon) cyber model, which had gone uncatalogued since Dec 16. It covers cyber evals (ExploitBench PLUS Chrome ACE 63.5% vs 7.7% for Gemini Neon), an 8-page loss-of-control section, prompt injection and anti-distillation.
  - **Date:** the PDF says only "December 2026", so I used 2026-12-16 from the launch post that links it.

## Task 1: Phase A candidates (the 33 first seen 2026-12-23)

- **Proposed:**
  - METR Ergo.
  - SecureBio Ergo (Substack and securebio.org are one document, so it got one row).
- **Skipped (labs):**
  - Anthropic "Will Claude discover dark matter?": a scientist-use showcase with no model evals.
  - Mistral Discovery: a research-team launch. There is no gated model or access structure, and its benchmark claims are about the Mistral 5 Flash/Nano models, which are already catalogued.
  - DeepMind "Bringing real-time security oversight to AI agents" (Dec 21; white paper `deepmind.google/documents/63/SecurityOversightAgent.pdf`, dated Dec 16): a safeguard-system paper. Its only named-model result is a Gray Swan prompt-injection test on Gemini 3.8 Flash. I judged it borderline (safeguard research, not model documentation) and skipped it; I did not read the white paper itself. A human could reasonably add it as `other`.
- **Skipped (evaluators):**
  - Redwood "My personal takes on METR's alignment assessment": commentary with no new evals. It was mined for citations, which yielded the two METR adds.
  - Epoch data insights (×2): not model-specific evaluations.
- **Skipped (MiniMax and HF leads):**
  - MiniMax financelastexam.ai / chipfirstexam.ai: benchmarks.
  - NVIDIA Dory2.0-4B GGUF/NVFP4/BF16: quant and format uploads of an auxiliary-class small model, out of scope per the NVIDIA scope note.
  - NVIDIA FoundationFlow, WeaveRL, the robolab leaderboard, Touch-AoE, LingSante-Pulse-RefineICL-2 (tabular), and baidu/miaoda_bench (benchmark, already skipped): none is in scope.
  - Ring-lite-2506: an old June 2025 checkpoint that was merely updated.
  - Papers, user profiles and the X link: not documentation.

## Task 2: Targeted web search

A search subagent covered the window, and I verified every lead before proposing.
- **New and proposed:** the Gemini Titanium Safety & Security Report (found via the Titanium post; recorded as a citation lead).
- **Not proposable:**
  - Reflection AI's "Announcing trusted customer access to the Beam 2.0 Base model" (reflection.ai/blog/beam2-base-access, Dec 21). Reflection is not allowlisted. The allowlist proposal was already filed on 2026-12-01 in PROPOSALS.md, so I did not re-file it. This is further evidence for that proposal: an access_policy-class page for Beam 2.0 Base.
  - Daybreak for Cryptography: still only a section of the GPT-6.2 Cyber post plus a Google Form, with no program page.
- **Still pending:**
  - xAI Grok 4.8: no card; Musk's target runs to Dec 27.
  - Amazon Ergo Frontier Model Safety Report: still "forthcoming". It will be an add when it appears.
  - Meta Muse Wonder safety report: still missing.
  - Qwen4-Max: no card.
- **Nothing new from:** Anthropic programs (LSVP, CVP, Claude Science, Mythos access), GPT-Rosalind, Gemini for Science, CodeMender, Isomorphic, DeepSeek, Mistral, NVIDIA, Microsoft, Cohere, Tencent, Baidu, ByteDance, Xiaomi, Thinking Machines, UK AISI, CAISI, Apollo, FAR.AI, Irregular, Palisade, Redwood, SaferAI, RAND, Gray Swan.

## Task 3: Citation mining

- **Redwood post:** it cites the METR alignment and control assessments, both added. Neither appears on the metr.org/blog index.
- **METR reports:** they cite Anthropic's Dec 2026 risk updates, the August risk report, and METR's Feb 2026 pilot control assessment (`metr.org/blog/2026-03-25-red-teaming-anthropic-agent-monitoring/`). All are already catalogued.
- **SecureBio:** it cites the Amazon Ergo service card, already catalogued.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

`blocked_escalations` lists three pages at streak 3: Hy4-flash, ERNIE-5.5-Flash-Base and ERNIE-Image. All three are **alive**: read_doc got HTTP 200 with full model cards. This is transient HF rate-limiting, so I proposed no status change. `not_found` is empty.

## Task 6: Document updates

- **Top 5 by rank:** v1304, v1056, v773, v1170 and v924 are the same noise versions judged in earlier runs. I skipped them.
- **v1769** (`metr-gpt-4o-independent-eval`, rank 6, fetched today): copy-editing only (articles, re-hyphenation, "Sören", "Asa Cooper Stickland", "honest" changed to "benign" runs, one appendix heading reworded). This is noise, so I skipped it.
- **v1015** (rank 7): extraction drift (headings and footnote markers added, a newsletter box removed). Noise, skipped.
- **v1751:** noise, as judged yesterday.
- **Result:** no annotations this run.

## Task 7: Friction

Four entries:
- **2026-12-23T06:27:21Z:** recurrence of the 2026-11-06T06:27:38Z METR index gap. The Dec 22 Anthropic assessments are absent from metr.org/blog.
- **2026-12-23T06:27:22Z:** recurrence of the 2026-11-22T06:25:40Z HF 429 escalation.
- **2026-12-23T06:27:24Z:** recurrence of the 2026-11-30T06:25:47Z problem. Stale noise versions occupy the top 5 of updated_docs.
- **2026-12-23T06:30:04Z:** a new index_gap. The Titanium report PDF, linked from a catalogued post, went 7 days unseen.

## Task 8: Proposals

None filed. Reflection AI is already proposed (2026-12-01).
