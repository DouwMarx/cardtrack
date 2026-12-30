# Run report — 2026-12-30T06:19Z-local

The last agent success was 2026-12-29T06:28Z, so the search used the 72 h minimum window (since 2026-12-27). Today is Wednesday (UTC), so there was no weekly retrospective sweep. It was another quiet holiday window.

One proposal was submitted, an add, and it was **written**. Two friction recurrences were logged and no proposal was filed.

## Proposals and validator verdicts

| # | Action | Target | Verdict |
|---|---|---|---|
| 1 | add | LLaDA3.0-Live model card (`huggingface.co/inclusionAI/LLaDA3.0-Live`), inclusion_ai, model_card, open_weight_permissive (Apache-2.0), has_safety_evals false, no risk_domains | **written** (`inclusion-ai-llada3-0-live-model-card`, doc 609) |

LLaDA3.0-Live is a full-duplex speech-to-speech model that can delegate tasks to an agent. It is a 7.9B MoE (1.3B active) and was created on 2026-12-28.
- **Why it is in scope:** it is a unified speech-in/speech-out model, which is a covered class, and the inclusion_ai scope note includes the LLaDA line.
- **Evidence:** the card reports quantitative benchmarks and has a technical report (arXiv 2612.44721).

## Task 1: Phase A candidates (10 first seen 2026-12-30)

Earlier candidates were triaged in previous runs. I confirmed that their qualifying documents (Gemini Live/Helium, GPT-Live-1.2, GPT-Ada, GPT-6.2 Cyber, Sound, Opus/Sonnet 5.6, Kimi K3.2 Flash, GLM-5.4, Hy4.1 flash, Ling 3.3, Agent-Venus and others) are all in the state summary.

Today's 10:
- **inclusionAI LLaDA3.0-Live** (model repo, paper 2612.44721, collection): became proposal #1. The paper and collection are recorded as related_urls.
- **tencent/Joi-C1-Avatar:** I read the card. It is a real-time lip-sync avatar video model built on MiniMax H3. It is outside the Hy LLM/VLM scope note and has no safety evals, so I skipped it.
- **NVIDIA:**
  - The HyperFlare model-cores collection holds inference-engine artifacts, not a model release.
  - Robota-PD is a research paper.
  - `peiranW` is a user profile.
- **Tencent:** the `Xiaopro` user profile.
- **Redwood:** *Could Chinese IP theft destroy the US AI lead?* is a policy essay with no model evaluation. The other Redwood link is a Substack author profile.

## Task 2: Targeted web search

- **Release roundups** (BeevR Dec log, AI Daily Digest #259 for 12-30, newaimodels): no confirmed release from an allowlisted publisher after 12-25 apart from LLaDA3.0-Live.
  - Sand AI MAGI-2 (12-28/29) and World Labs Martel (12-21) are not allowlisted.
  - Moore Threads MTT S6000 is hardware.
- **Anthropic December 2026 AI R&D Risk Update:** the hashed `assets.claude.com` PDF hit corresponds to the catalogued `dec-2026-aird-risk-update` row, so nothing was proposed.
- **Evaluators:**
  - The METR Anthropic alignment and control assessments (12-22) are catalogued.
  - Both Apollo 12-17 science posts are catalogued.
- **xAI Grok 4.8:** still unreleased, with no model card.
- **Restricted-access programs:**
  - The Daybreak, Voyager/GPT-Ada, Fairwind/Gemini Titanium and Cyber Verification Program documents are already catalogued.
  - LSVP: no expansion news since September. There is still no individual Pro/Max opening.

## Task 3: Citation mining

The new row cites only its own technical report and Agent-Venus, which is already catalogued. Earlier recent additions were mined in previous runs, and I found nothing new.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- Both blocked escalations returned HTTP 200 via `read_doc`, so they are alive and I made no status change:
  - `tencent-hunyuan-hy4-flash-model-card`
  - `baidu-ernie-5-5-flash-base-model-card`
- `not_found` is empty.

## Task 6: Document updates

- The top 5 (v1304, v1827, v1056, v773, v1170) are the same versions earlier runs judged noise.
- I rechecked v1056 (Fangcun DeepSeek V4.1 Flash-1017). It contains only PDF figure-label re-extraction and one TOC page number moving from 85 to 84.
- No annotations were made.

## Task 7: Friction

- **2026-12-30T06:26:55Z** (`recurrence` of 2026-12-29T06:28:12Z): HF 429 false alarms. Both escalated repos are alive.
- **2026-12-30T06:26:55Z** (`recurrence` of 2026-12-29T06:28:14Z): the updated_docs top 5 is still the same noise.

## Task 8: Proposals

None filed. The updated_docs noise problem is already covered by the existing 2026-10-28 PROPOSALS.md entry.
