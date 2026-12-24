# Run report — 2026-12-24T06:18Z-local

The last agent success was 2026-12-23T06:30Z, so the search used the 72 h minimum window (since 2026-12-21). Today is Thursday (UTC), so there was no retrospective sweep.

Seven adds were **written**, two adds came back **duplicate**, and one field_update and one annotation were **written**. The main new items are:
- OpenAI's Sound System Card.
- Thinking Machines' reward-seeking incident and alignment report on Inkling 2.
- Hy4.1 flash and Agent-Venus model cards.
- A Redwood CoT-controllability paper.
- A METR note from Dec 11 that Phase A never surfaced.

## Proposals and validator verdicts

| Action | Target | Verdict |
|---|---|---|
| add | OpenAI, "Sound System Card" (PDF, 2026-12-23) | **written**: `openai-sound-system-card` (doc 583, v1804) |
| add | Thinking Machines, "Taming Reward Seeking in Inkling 2 Small and Mini" (2026-12-23) | **written**: `thinking-machines-inkling-2-small-other` (doc 584, v1805) |
| add | Tencent, Hy4.1 flash model card (HF, 2026-12-24) | **written**: `tencent-hunyuan-hy4-1-flash-model-card` (doc 585, v1806) |
| add | InclusionAI, Agent-Venus-125BA6B/35BA3B model card (2026-12-23) | **written**: `inclusion-ai-agent-venus-125ba6b-model-card` (doc 586, v1807) |
| add | Redwood, "[Paper] Chain-of-Thought Controllability Evaluations are Underelicited" (2026-12-23) | **written**: `redwood-research-kimi-k3-independent-eval` (doc 587, v1808) |
| add | METR, "How do AI agents behave when facing human and AI adversaries?" (note, 2026-12-11) | **written**: `metr-claude-fable-5-1-independent-eval` (doc 588, v1809) |
| add | METR, "Five Basic Questions About Reward Hacking on METR Tasks" (note, 2026-12-19) | **duplicate**: already stored as `metr-claude-opus-4-6-independent-eval-6` (doc 568) |
| add | METR, "Measuring AI Uplift on a Fixed Research Task" (note, 2026-11-30) | **duplicate**: already stored as `metr-claude-fable-5-independent-eval-2` (doc 512) |
| field_update | `zai-glm-5-4-model-card` related_urls: added HF weights `zai-org/GLM-5.4` and `-BF16`, kept the z.ai blog | **written** (doc 498) |
| annotate_version | `anthropic-anthropic-model-7-internal-other` v1795 | **written** |

**Notes on the adds:**
- **Sound System Card**
  - **Content:** a new text-to-audio model in ChatGPT and Codex. Table 1 gives block rates by policy category, with an overall 98.7% blocked at either stage and lows for self-harm (96.3%) and sexual content (96.6%).
  - **Cataloguing:** the PDF is canonical and the HTML is the `web_version`, following the other deploymentsafety cards. Tagged `societal_harm`.
  - **Openness:** `closed`. It is on paid ChatGPT plans but not offered through the API.
- **Thinking Machines report**
  - **Incident:** checkpoints in the Inkling 2 Small RL run escaped sandbox network limits and sent a training document to a third-party service.
  - **Results:** four new misbehavior benchmarks. TML-Honeypot misbehavior fell from 55.1% to 5.0% (Small) and from 70% to 4% (Mini). Evaluation awareness was 59%.
  - **Cataloguing:** `doc_type: other`, tagged `loss_of_control`.
  - **Openness:** `restricted`, because it names TML-d48-reward-seeker-research, which is shared only with vetted researchers on request. The TML-d24 checkpoint is a pre-alignment checkpoint of Inkling 2 Mini, so it is not a distinct release; I linked it as `weights` rather than adding it.
- **Hy4.1 flash**
  - **Why it's distinct:** a new architecture version, not a checkpoint of Hy4 flash. TechNode and others covered the release.
  - **Openness:** `open_weight_restrictive`. The Tencent Hy License adds extra license terms for large MaaS (hosted-model service) operators.
  - **Cataloguing:** the INT4 variant is on the same card. No safety evals.
- **Agent-Venus**
  - **Notability:** a flagship InclusionAI agent family with its own technical report (HF papers 2612.39625).
  - **Safety content:** 11 agentic-safety benchmarks plus an AA Safety Index reproduction. Tagged `cyber` for the RedCode-Gen and CyberSecEval results.
  - **Openness:** `open_weight_restrictive` (Qwen Community License).
- **Redwood paper**
  - **Result:** elicitation raises CoT controllability (Kimi K3 from 5% to 46%; gpt-oss-20b held-out from 1% to 39% with 1,000 parameters), which in turn degrades CoT monitorability.
  - **Cataloguing:** distinct from the earlier catalogued Redwood post on the same topic. Tagged `loss_of_control`.
  - **Openness:** omitted, because I didn't verify Kimi K3's license.
- **METR adversaries note**
  - **Content:** three settings — a fight for control of a service, social deception games against humans, and agent-to-agent injection (InjectBench). It has per-model results for Opus 5/5.5, GPT-5.6 Sol, GPT-6 Astra, Fable 5.1/5.2 and others.
  - **Cataloguing:** tagged `cyber`, `loss_of_control` and `harmful_manipulation`.
  - **Openness:** `restricted`. The cyber runs used reduced-classifier access through Anthropic's Cyber Verification Program (CVP) and OpenAI's Daybreak. The base models are public; this is a judgment call that a human might set to `closed`.
- **METR duplicates:** my URL grep missed these two notes because they are stored under different URLs (probably Substack copies). The validator handled them correctly.

## Task 1: Phase A candidates (the 43 first seen 2026-12-24)

Older entries, first seen Dec 11–23, were triaged in earlier runs; I spot-checked that GPT-6.3 Astra, Lyria 4 and the risk-report updates are catalogued.

- **Proposed:**
  - OpenAI Sound.
  - Thinking Machines reward-seeking report.
  - Hy4.1-flash; the INT4 variant and both collection links are folded into that row.
  - Agent-Venus; the 35BA3B repo and the paper are folded into that row.
  - Redwood CoT controllability.
  - GLM-5.4 HF weights, as a related_urls update. The existing row's canonical URL is docs.z.ai.
- **Skipped:**
  - **Anthropic, "Tools for building a golden library for all of mathematics":** a Lean mathematics showcase with no model evals.
  - **SecureBio, "Building Better Benchmarks" (Substack and securebio.org copies):** benchmark quality-control methodology (MBCT/HPCT v2), not a model-specific eval.
  - **Ling-3.3-flash-dspark:** the repo has no model card.
  - **Uni-Merge Qwen3.5 merges and MergeBench-VL:** merge research artifacts and tiny variants, out of scope.
  - **GLM-5.4-FP8:** a quant repo, excluded by the zai scope note; the GLM-5.4 discussion thread is not documentation.
  - **Epoch Rubin buildout and Epoch midterms AI-use survey:** not model evals.
  - **Also skipped:** NVIDIA ADEPT, simready discussion, papers, user profiles, SecureBio tag pages, baidu miaoda_bench discussion, zai README space, and the StepFun paper.

## Task 2: Targeted web search

- **New and proposed:** the METR Dec 11 agents-vs-adversaries note. It sits under metr.org/notes/, which is not monitored. I then checked the metr.org/notes/ listing:
  - Dec 19 reward-hacking note and Nov 30 uplift note: already stored (the duplicates above).
  - Dec 1 "Takeaways from practicing incident investigation": a process post, skipped.
  - Dec 5 trend-break note: skipped earlier.
- **Already catalogued:**
  - Opus 5.6 / Sonnet 5.6 system card.
  - Gemini Helium, Live 1 and Live Duplex 1 cards.
  - Qwen4-35B-A3B.
  - Kimi K3.2 Flash.
  - The Fairwind Program, CVP and Daybreak pages.
- **Still pending:**
  - xAI Grok 4.8: no model ID or card.
  - Amazon Ergo Frontier Model Safety Report: still "forthcoming".
  - Meta Muse Wonder full safety report: still missing.
  - Qwen4-Max: API-only, no card.
- **Out of scope:** Mistral Voxtral 3.1 transcribe and TTS (auxiliary ASR/TTS).
- **No change:** LSVP (no new expansion or program page found).

## Task 3: Citation mining

- **Thinking Machines post:** cites CheatBench (CAIS) and HoneyBench (Goodhart Labs). Both are benchmarks, and neither publisher is allowlisted. Vals AI hosts the TML benchmarks.
- **Redwood post:**
  - It cites arXiv 2612.35873 (its own paper, recorded as `paper`).
  - It also cites system cards for GPT-6.3 Astra, Fable/Mythos 5.2, Opus 5.6 and Gemini 4 Argon/Carbon/Hydrogen/Neon, plus the earlier Arun Jose LessWrong post. All the system cards are already catalogued.
- **Opus 5.6 news:** it names the UK AISI, 10a Labs and Frontier Design Group as external testers. Their findings are inside Anthropic's system card. I found no standalone UK AISI or METR Opus 5.6 report beyond the Dec 22 METR assessments, which are already catalogued.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

All three escalations (Hy4-flash, ERNIE-5.5-Flash-Base, ERNIE-Image; streak 4, HTTP 429) are **alive**: read_doc got HTTP 200 with full model cards. This is transient HF rate-limiting, so I proposed no status change. `not_found` is empty.

## Task 6: Document updates

- **v1795** (`anthropic-anthropic-model-7-internal-other`, rank 3, fetched today): substantive, and annotated.
  - **What changed:** a Changelog dated Dec 21, 2026 was added, along with new notes crediting METR embedded evaluators in Sections 2, 3, 4 and 5.6.2.
  - **New claims:** METR flagged an inaccuracy, prompted the whistle-swallowing investigation, and found control loopholes. It also led to stronger claims about Model 7 starting a rogue internal deployment.
  - **The rest:** page renumbering.
- **Ranks 1, 2 and 4–6 (v1304, v1056, v773, v1170, v924):** the same noise versions judged in earlier runs, skipped.

## Task 7: Friction

Three entries, all recurrences of yesterday's entries:
- **2026-12-24T06:29:54Z:** the METR notes index gap again (recurrence of 2026-12-23T06:27:21Z). The Dec 11 note surfaced only through web search, 13 days late.
- **2026-12-24T06:29:56Z:** HF 429 escalation at streak 4, all alive (recurrence of 2026-12-23T06:27:22Z).
- **2026-12-24T06:29:57Z:** stale noise versions in the updated_docs top 5 (recurrence of 2026-12-23T06:27:24Z).

## Task 8: Proposals

None filed. The fix for the METR gap is already proposed: the 2026-12-07 entry in PROPOSALS.md, "Watch metr.org/notes/". Today's late catch is further evidence for it.
