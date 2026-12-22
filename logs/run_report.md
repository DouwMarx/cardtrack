# Run report — 2026-12-22T06:16Z-local

The last agent success was 2026-12-21T06:33Z, so the search used the 72 h minimum window (since 2026-12-19). Today is Tuesday (UTC), so there was no retrospective sweep.

Nine proposals were submitted (one of them twice), and all were **written**:
- six adds;
- one version annotation, submitted twice, which the validator wrote both times (see the note below the table);
- one related_urls field update.

Dec 21 was a heavy release day: Anthropic shipped Claude Opus 5.6 and Sonnet 5.6, and OpenAI shipped GPT-Ada (via the new Voyager program) and GPT-6.2 Cyber.

## Proposals and validator verdicts

| Action | Target | Verdict |
|---|---|---|
| add | Anthropic, System Card: Claude Opus 5.6 and Sonnet 5.6 (2026-12-21) | **written**: `anthropic-claude-opus-5-6-system-card` (doc 572, v1756) |
| add | OpenAI, Addendum to GPT-6.3 Astra System Card: GPT-Ada (2026-12-21) | **written**: `openai-gpt-ada-addendum` (doc 573, v1757) |
| add | OpenAI, GPT-6.2 Cyber System Card (2026-12-21) | **written**: `openai-gpt-6-2-cyber-system-card` (doc 574, v1758) |
| add | Anthropic, "Piloting a speed limit on AI self-improvement" (Model 8, 2026-12-21) | **written**: `anthropic-anthropic-internal-model-model-8-access-policy` (doc 575, v1759) |
| annotate_version | `openai-gpt-5-6-sol-access-policy` v1743 (Daybreak help page) | **written** ×2 (doc 271) |
| add | OpenAI, "Introducing OpenAI Voyager" (GPT-Ada access program) | **written**: `openai-gpt-ada-access-policy` (doc 576, v1760) |
| add | Moonshot AI, "Meet Kimi K3.2 Flash" blog (2026-12-21) | **written**: `moonshot-ai-kimi-k3-2-flash-model-card` (doc 577, v1761) |
| field_update | `openai-gpt-6-2-cyber-system-card` related_urls: web_version page + announcement `openai.com/index/introducing-gpt-6-2-cyber/` | **written** |

**My error on the v1743 annotation.** The first submission cited an evidence URL I had not verified (`developers.openai.com/codex/daybreak`). I resubmitted the same summary with the row's actual canonical URL, the help.openai.com Daybreak overview article, and the validator wrote it again. The first changelog entry still carries the unverified evidence URL; the operator may want to drop it.

**Notes on the adds:**
- **Opus 5.6 / Sonnet 5.6 system card**
  - **URL:** the stable `anthropic.com/document/...` URL is canonical. It redirects to the hashed assets.claude.com PDF (23.6 MB). The launch post is the announcement.
  - **Safety content:** Opus 5.6 is judged to cross CB-2, which is a judgment call in the card itself. The card also has:
    - a cyber chapter;
    - harmful-request, child-safety, mental-health and bias/election evals;
    - agentic misuse, including malicious agentic influence campaigns, and prompt injection;
    - a long alignment assessment, with UK AISI monitorability findings and METR alignment findings;
    - a welfare assessment.
  - **Tagging:** all 5 risk domains (`harmful_manipulation` rests on the influence-campaign evals). Openness `closed`.
- **GPT-Ada addendum**
  - **URL:** the PDF is canonical; the HTML page is the web_version.
  - **Content:** a full Preparedness assessment (Critical cyber; High bio/chem and AI self-improvement), safeguards and jailbreak red-teaming, mental-health benchmarks, alignment and monitorability.
  - **Openness:** `restricted`, because access is an invitation-only enterprise preview.
- **GPT-6.2 Cyber system card**
  - **URL:** the PDF is canonical, because the HTML page extracts to only a 1.6K-char summary.
  - **Openness:** `restricted` (vetted Daybreak Red, with additional per-model approval).
  - **Content:** cyber evals (ExploitGym 78.3%, Binary ExploitBench 93.3%), external eval by Irregular, bio refusals, and alignment/agent-safety evals. Tagged cyber, cbrn, loss_of_control.
- **Model 8 speed-limit post (access_policy, restricted)**
  - **Why it counts as an access policy:** it gates how a named internal model may be used. Staff had to attest before use, and the model was barred from capabilities research for 14 days, with an adjudication team and agent monitoring.
  - **Measured outcome:** 0.3% of compute went to the paused work, versus 12% for Model 7.
  - **Related URL:** the redacted internal policy PDF, recorded as kind `other` because it is a separately titled document.
  - **Safety tagging:** `has_safety_evals: true` and `loss_of_control`. This rests on the AI R&D capability determination and the measured outcome. It is a judgment call; curate it out if a governance pilot should not count.
- **OpenAI Voyager (access_policy, restricted)**
  - **What it is:** the program page gating GPT-Ada to selected partners, per use case.
  - **Safety tagging:** `has_safety_evals: false`, because its safety section only summarizes the addendum. It does report GPT-Ada capability results (RISC-V 5.0x vs 2.1x for GPT-6.3 Astra; GDPx 37.1).
  - **Date:** taken from the addendum and launch coverage; the page is undated in extraction.
- **Kimi K3.2 Flash**
  - **Why a blog is canonical:** it is Moonshot's only documentation, the same pattern as the K3.1 Pro row.
  - **Safety:** none.
  - **Openness:** omitted. The model is app-only today; the API and weights are promised "in the coming weeks" with no license named, so recheck when an HF card appears.
  - **Date:** 2026-12-21, per Artificial Analysis. The blog is undated and some coverage says Dec 22.

## Task 1: Phase A candidates (the 35 first seen 2026-12-22; older ones were triaged in earlier runs)

- **Proposed:** Opus/Sonnet 5.6 (via the launch post → system card), GPT-Ada, GPT-6.2 Cyber, and the speed-limit post.
- **Skipped (Anthropic):**
  - `research/aligning-claude`: an overview post linking two alignment.anthropic.com reports.
    - The "alignment evaluations" report (Dec 21) is mostly methodology. Its per-model results (Mythos Preview/5/5.2, internal Models 1/2/4/7) are only in figures I could not verify from the text extraction.
    - The "training interventions" report is methods.
    - I skipped both as borderline. A human could reasonably add the evaluations report as `other` / `loss_of_control`.
  - `news/updating-claudes-constitution`: names no model and has no evals.
  - `research/ai-changing-ai-research`: internal productivity metrics with no named model.
- **Skipped (OpenAI-tier and HF leads):**
  - `nvidia/Alpamayo2-Edge`: a 2.65B size variant of the Alpamayo 2 family; `nvidia-alpamayo-2-super-model-card` already exists.
  - `nvidia/Qwen4-35B-A3B-FP4-Local`: a quant re-upload.
  - `inclusionAI/finerich_4B/8B/27B`: text-rich-image/OCR VLMs, out of scope per the inclusion_ai scope note.
  - Baidu MiaodaBench paper and dataset: a benchmark.
  - Two Tencent papers, Qwen README, the NVIDIA blog, the simready discussion, the Alpamayo GitHub/collection links, the Ergo-NVFP4 discussion, and user profiles: none of them is documentation.

## Task 2: Targeted web search

**Daily window:** a search subagent covered the window, and I verified every lead myself before proposing.
- **New and proposed:** OpenAI Voyager and Kimi K3.2 Flash. I also recorded the GPT-6.2 Cyber announcement as a related URL.
- **Not filed:**
  - "The next generation of game development" (OpenAI, Dec 21): a capability showcase.
  - Epoch AI GPT-Ada model page: a database entry, not a report.
  - Artificial Analysis Opus 5.6 article and Vals Index: capability leaderboards from non-allowlisted publishers.
  - Daybreak for Cryptography pilot: only a Google Form, with no program page yet; watch for one.
- **Nothing new from:**
  - Google DeepMind (Gemini Helium, Dec 18, is catalogued).
  - xAI (no Grok 4.8 card yet, though Musk said the week of Dec 21).
  - Meta, Mistral, DeepSeek, Qwen, Z.ai, MiniMax, Tencent, Baidu, ByteDance, Cohere, Amazon, Microsoft, NVIDIA, Thinking Machines.
  - UK AISI, US CAISI, METR (beyond Dec 19), Apollo, FAR.AI, Irregular, Palisade, Redwood, SaferAI, RAND.
- **Access programs:** the CVP, LSVP and EFS pages linked from the Opus 5.6 launch are all catalogued and monitored. Nothing new on Mythos access, GPT-Rosalind, Gemini for Science or CodeMender.

## Task 3: Citation mining

- **Opus 5.6 card:** its external testers (UK AISI, METR, 10a Labs, Frontier Design Group) have no standalone reports. Their findings appear only inside the card.
- **GPT-6.2 Cyber post:** it cites UK AISI Zero Energy, which is already catalogued (`uk-aisi-gpt-6-2-astra-independent-eval`). Irregular has no standalone report.
- **Voyager:** it cites SemiAnalysis GDPx and Diode PCB Gym, which are not allowlisted.
- **Anthropic posts:** they cite the Dec 2026 risk updates and `expanding-safeguards-ai-research`, both catalogued.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- **`blocked_escalations`:** empty.
- **`phase_a_summary.blocked`:** 10 HF pages returned 429.
  - Streak 2: Hy4-flash, ERNIE-5.5-Flash-Base, ERNIE-Image, Hy4, LingSante-3.1-flash.
  - Streak 1: LingSante-3.1-air-VL, Ling-3.2-air/flash, Nemotron-Labs-Image, Qwen4-35B-A3B.
  - I re-fetched Hy4-flash and Qwen4-35B-A3B and both are **alive** (HTTP 200, full cards). This is transient HF rate-limiting.
- **`not_found`:** empty.

## Task 6: Document updates

- **Top 5 by rank:** v1304, v1056, v773, v1170 and v924 are the same noise versions judged in earlier runs. I re-checked v924: it only removes a newsletter box and adds headings.
- **v1743 (rank 6, fetched today) is substantive, so I annotated it.**
  - **Added:** a GPT-6.2 Cyber row that needs additional approval; the Blue-in-Red exception extended to GPT-6.2 Astra/Sol; a validated-PSP requirement for ZDR.
  - **Announced:** a Codex Daybreak lock-on from 2027-01-04, and a Responses API default change on 2027-01-19.
- **v1751** (`anthropic-claude-opus-4-6-other-3`, rank 8): typography, section renumbering, "Sonnet 4.0" changed to "Claude Sonnet 4", and the removed author line and code link. This is noise, so I skipped it.

## Task 7: Friction

One entry (ts 2026-12-22T06:27:36Z): a **recurrence** of 2026-11-30T06:25:47Z. The stale noise versions occupy the top 5, pushing today's real change to rank 6.

Workarounds, not friction:
- Compound Bash commands need approval, so I ran `read_doc.py` as plain single invocations.
- WebFetch recovered link targets (system card, policy PDF, alignment reports) that read_doc's HTML extraction dropped.

## Task 8: Proposals

None filed. Nothing new in kind; the allowlist gaps (Vals AI, Artificial Analysis, SemiAnalysis) came up only as capability leaderboards, which would not qualify anyway.
