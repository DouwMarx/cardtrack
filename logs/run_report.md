# Run report — 2026-12-26T06:16Z-local

The last agent success was 2026-12-25T06:28Z, so the search used the 72 h minimum window (since 2026-12-23). Today is Saturday (UTC), so there was no retrospective sweep.

Two proposals were submitted: one add was **written** and one add came back **duplicate**. No field updates, status changes or annotations were made.

## Proposals and validator verdicts

| Action | Target | Verdict |
|---|---|---|
| add | inclusionAI, Ling-3.3-flash model card (HF, repo created 2026-12-24) | **written**: `inclusion-ai-ling-3-3-flash-model-card` (doc 591, v1834) |
| add | UK AISI, "Evidence & Trends in AI Monitorability" technical report (2026-12-02) | **duplicate** (`fingerprint_already_stored`): already catalogued as `uk-aisi-gpt-6-astra-independent-eval-2`, same URL |

**Notes on the adds:**
- **Ling-3.3-flash**
  - **Content:** a 560B-total, 25B-active native multimodal hybrid-linear MoE with 1M context.
  - **Why it's distinct:** it succeeds the catalogued Ling-3.2-flash with a new architecture (63 KDA + 9 CSA layers, native 1M context) and AA Index 30 → 41.
  - **Notability:** comes from outside the repo. Artificial Analysis lists it independently, and mlq.ai and others covered it on Dec 25–26.
  - **Openness:** `open_weight_permissive` (MIT).
  - **Safety:** the card has capability benchmarks only, so `has_safety_evals: false` and no risk tags.
  - **Date:** the HF `createdAt` (Dec 24). Press says it went public Dec 25.
  - **Not separate rows:** the DSpark draft model (Ling-3.3-flash-dspark) is a speculative-decoding adapter, not proposed separately.
- **UK AISI duplicate**
  - **Content:** I read the report in full. It covers named-model monitorability results for GPT-6 Astra, GPT-6.2 Astra, Mythos 5.x and Gemini 4 Argon.
  - **Why I proposed it:** a Grep over the `logs/` directory missed the existing row. Directory searches skip the gitignored state_summary.json; grepping the file path directly works.
  - **No harm done:** the validator resolved it with no change (friction logged).

## Task 1: Phase A candidates (13 first seen 2026-12-26)

Older entries were triaged in earlier runs.
- **Proposed:** `inclusionAI/Ling-3.3-flash`. The Ling 3.3 collection, empty yesterday, now holds it.
- **Skipped:**
  - HF user profiles: thilakrajs, nisten, YuanLiuuuuuu, yangmingyang040, henrytheking1993.
  - Papers: 3DGameAgentBench, Data Foundations of Multimodal Intelligence.
  - `tencent/DeepSeek-V4.1-Flash-1214-DSpine2-b8`: a speculative-decoding draft adapter for a catalogued model.
  - simready discussion #138.
  - `inclusionAI/SafeRobo`: a robot-manipulation dataset, not model documentation.
  - `spaces/inclusionAI/cyber-jev-bench`: a benchmark Space. It renders as an empty client shell with no report text, and as a benchmark tool it has no named-model eval document to catalogue.

## Task 2: Targeted web search

- **Release logs checked:** I read newaimodels.org (Dec 20–25) and llmgateway.
  - Allowlisted releases there are all catalogued: Hy4.1 flash, GLM-5.4, Kimi K3.2 Flash, Dory2.0, GPT-6.2 Cyber, GPT-Ada.
  - Everything else is non-allowlisted or auxiliary: Minico M1.1, SherryOmni, TRELLIS.2 Turbo, MOBIUS-1, EverWorld-Omni, Caspian OCR, ZONOS3, NeuTTS and others.
- **Already catalogued:**
  - Opus 5.6 / Sonnet 5.6, GPT-Live-1.2, Sound.
  - METR's Dec 22 Ergo, alignment and control assessments.
  - Apollo's two Dec 17 posts.
  - Anthropic's Dec 10 AI R&D and alignment risk updates.
- **Uncensored DeepSeek V4.1 Flash 1214 (OpenUncensored, heabsy, dealignai):** unaffiliated re-hosts, skipped.
- **Still pending:**
  - xAI Grok 4.8: still no model card or model ID (beta "after Christmas").
  - LSVP: nothing new beyond the catalogued program page.
  - Reflection AI's trusted-access program: not allowlisted, already in PROPOSALS.md.
- **Silent-org spot checks:** UK AISI, xAI, SaferAI, US CAISI and Perplexity.
  - UK AISI's newest posts (Dec 1–10) are all either catalogued or out of scope. The Dec 7 human-influence review and the Dec 2 monitorability report are catalogued. The Dec 2 monitorability primer is a general explainer and the Dec 10 best-practices post is a policy document; both are out of scope.
  - x.ai/news returned 403 to WebFetch, so I relied on search for xAI (nothing new).
  - CAISI/SaferAI: no new reports, only Senate hearing coverage and the FLI index.

## Task 3: Citation mining

- **Ling-3.3-flash card:** cites only the Claude Opus 5 system card (catalogued) and AA benchmarks.
- **Anthropic "Piloting a speed limit" (Dec 21):**
  - It links the AI R&D Risk Update PDF on assets.claude.com. The catalogued `anthropic.com/dec-2026-aird-risk-update` already redirects to that same PDF, so nothing is needed.
  - It links the Model 8 waiting-period policy (already a related URL).
  - It links the Anthropic Institute "recursive self-improvement" essay. That is a trend essay with no new named-model evaluation, so I skipped it.
  - It links a Dario Amodei personal post (not allowlisted).

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- **Alive (HTTP 200 with full cards via read_doc):**
  - Hy4-flash, ERNIE-5.5-Flash-Base and ERNIE-Image (escalations, streak 6).
  - Hy4 (streak 2).
- **No status changes:** this is HF rate-limiting against Phase A.
- **`not_found`:** empty.

## Task 6: Document updates

- **Top 5:** v1304, v1827, v1056, v773, v1170.
  - **v1304, v1056, v773, v1170:** the same long-judged noise versions, skipped.
  - **v1827 (`google-deepmind-gemini-helium-system-card`, new today):** skipped as noise. Its old extraction interleaves U+200B zero-width spaces and the new one drops them; the live text matches the old sentences word for word.
  - **v1827 diff file is truncated:** it stops after 242 removed lines, with no added side and no truncation marker.
- **Outside the window:**
  - v1828 and v1829 (the Helium model card and evaluation doc, same fetch minute) are probably the same artifact.
  - v1814 (`fable-5-1` access policy) is now at rank 13.

## Task 7: Friction

Five entries:
- **2026-12-26T06:29:09Z (`recurrence` of 2026-12-25T06:27:45Z):** HF 429 escalations, all alive.
- **2026-12-26T06:29:10Z (`recurrence` of 2026-11-12T06:27:23Z):** zero-width-only re-extraction (Helium v1827).
- **2026-12-26T06:29:12Z (`recurrence` of 2026-10-21T06:28:26Z):** v1827 diff silently truncated.
- **2026-12-26T06:29:14Z (`recurrence` of 2026-12-25T06:27:46Z):** stale noise versions hold the top 5.
- **2026-12-26T06:29:16Z (`tooling`):** a directory-scoped Grep skips the gitignored state_summary.json, which led to the duplicate proposal.

## Task 8: Proposals

One filed: **"Strip zero-width characters before version fingerprinting so PDF re-extractions stop minting full-document versions"** (2026-12-26).
- It is narrower than, and complementary to, the 2026-10-28 dismissal proposal.
- The 2026-11-04 diff-truncation proposal already covers the truncated diff, so that was not re-filed.

**Recipe for future runs:** check whether a URL is already catalogued by grepping `logs/state_summary.json` by file path, not the `logs/` directory.
