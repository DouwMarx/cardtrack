# Run report — 2026-12-29T06:16Z-local

The last agent success was 2026-12-28T06:35Z, so the search used the 72 h minimum window (since 2026-12-26). Today is Tuesday (UTC), so there was no weekly retrospective sweep. It was a quiet holiday window.

One proposal was submitted, a related_urls field update, and it was **written**. There were no adds. Two friction recurrences were logged and no proposal was filed.

## Proposals and validator verdicts

| # | Action | Target | Verdict |
|---|---|---|---|
| 1 | field_update `related_urls` | `openai-gpt-5-6-sol-access-policy` (Daybreak Trusted Access overview, help article 20001258): kept the existing announcement and added the companion *OpenAI Daybreak Trusted Access requirements* (help article 20001734) as kind `other` | **written** (doc 271) |

**Judgement call:** I did not catalogue the requirements article as its own `access_policy` row.
- It is the overview's own linked companion page. The overview already holds the Blue/Red tier table and the per-model access matrix.
- The requirements article adds new conditions:
  - KYB verification, and a FIDO2 key for individuals.
  - SOC 2/ISO 27001 for Red.
  - Phishing-resistant MFA, required for Red from 2026-12-14.
  - WIF/IP allowlisting, required for Red API models from 2027-01-30.
  - Validated Private Safety Processing, needed for GPT-6 Cyber and for reduced refusals on GPT-6.2+/GPT-6.3 Astra.
- An operator who prefers a separate row can promote it.
- Separately, the overview row's `model_names` is stale. It lacks GPT-6.1 Sol/Terra, GPT-6.2 Astra/Sol, GPT-6.3 Astra and GPT-6.2 Cyber, which the live tier table now lists. I did not change it.

## Task 1: Phase A candidates (19 first seen 2026-12-29)

All were skipped:
- **Mistral (8):** `chat.mistral.ai` and `console.mistral.ai` navigation links (Work, Code, API, Agents, Audio, Document AI, Workflows, Apps).
- **Tencent:**
  - The `ewrfcas` user profile.
  - The HF paper TerraWeld, a 3D-world research paper with no model card.
  - A metadata discussion on `Qwen4-35B-A3B-DSpine2-b8`.
- **NVIDIA:**
  - `Dory2.0-4B-NVFP4-GGUF` is a quant re-upload. The Dory2.0 row already exists and lists its GGUF sibling.
  - `C-RADIOv5-B` and `-H` are vision backbones, which the scope note excludes.
  - The robotics dataset `yam-bimanual-failuregen-unannotated` is not a model document.
- **inclusionAI:**
  - `Duo-1.2-distill` and `-distill-quant`: I read the card. It is a four-step distilled "Realization overlay" checkpoint of Duo 1.2 that depends on Duo-1.2-causal-base, so it is a variant or distillation artifact.
  - `FRbench` is a dataset.
  - `DT-OCR-1.0` is an OCR model, which the scope note excludes.

## Task 2: Targeted web search

- **Roundups** (newaimodels.org Dec log, Rio Rundown Dec 28, aitoolly Dec 29, explain-ai Dec, AI Evaluation digest):
  - Nothing new from an allowlisted publisher with a qualifying document.
  - **Tencent HyDeNovo-1.0 (2026-12-28):** I read the GitHub MODEL_CARD.md. It is a protein sequence/structure design model, outside the Hy LLM/VLM scope note, and it has no safety evals (only a disclaimer that structural agreement does not establish safety). It is not a covered_model_class, so I skipped it.
  - **Other releases:** LLaVA-OneVision-2.5, Higgsfield MAGI-2.5, SemFence and Context.dev are not allowlisted. Mistral 5 Flash is catalogued.
  - **FLI AI Safety Index Winter 2026:** the publisher is not allowlisted, and the report grades companies rather than models, so it fails the system-card test.
- **xAI Grok 4.8:** still no model card, API ID or benchmarks.
- **Orgs silent for more than 14 days:**
  - **UK AISI:** I read its blog index. Every model evaluation post is catalogued (Kimi K3.1 Pro ranges, Zero Energy, GPT-6 Astra supply-chain, harder-to-monitor, Mythos 5 incident and alignment investigation, rebuild-bio-tools). Skipped:
    - *Pretraining data filtering in open-weight biological models*, methods research on ESM-2 models trained from scratch.
    - The technical best-practices post, which is governance.
  - **US CAISI:** nothing since the GLM-5.3 assessment.
  - **Xiaomi:** nothing after MiMo-V2.6.
- **Restricted-access programs:**
  - **LSVP:** no expansion news. There is still no Pro/Max opening.
  - **OpenAI** (Voyager, GPT-Rosalind-5.5, Rosalind Academic Plan): all catalogued. Daybreak for Cryptography still has only an interest form.
  - **Google** (Fairwind / Gemini 3.8 Flash Cyber): catalogued.
  - **OpenAI researcher-access hub** (`openai.com/science/researcher-access/`): skipped. It is an undated comparison of plans that are already catalogued or are general availability.
  - **OpenAI *Broadening access to AI for scientists*:** skipped. It is a free ChatGPT Plus grant program with no gated model, and its Rosalind Academic Plan mention is already catalogued.
  - **Daybreak requirements article:** became proposal #1.

## Task 3: Citation mining

- **OpenAI Sound system card (12-23):** no third-party evaluations are cited.
- **METR Amazon Ergo:** cites only Amazon-provided evidence. The Ergo model card, system card and SecureBio eval are all catalogued.
- **Anthropic `alignment.anthropic.com/reports/`:** still 3 reports, all catalogued yesterday.
- **OpenAI misalignment-reports hub:** 20 reports and 3 notices. Nothing new since yesterday's comparison.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- `blocked_escalations` and `not_found` are both empty.
- `phase_a_summary.blocked` lists 11 HF repos at HTTP 429 (7 at streak 2, 4 at streak 1).
- I sampled tencent/Hy4, baidu/ERNIE-Image and DeepSeek-V4.1-Flash-1214, and all three returned HTTP 200 via `read_doc`. They are alive, so no status changes were made.

## Task 6: Document updates

- The top 5 (v1304, v1827, v1056, v773, v1170) are the same versions earlier runs judged noise.
- I rechecked v1827 (Gemini Helium safety report). It is a whole-document re-extraction in which every line differs only by zero-width characters.
- No annotations were made.

## Task 7: Friction

- **2026-12-29T06:28:12Z** (`recurrence` of 2026-12-28T06:34:10Z): HF 429 false alarms. The 3 sampled repos are alive.
- **2026-12-29T06:28:14Z** (`recurrence` of 2026-12-28T06:34:12Z): the updated_docs top 5 is still the same noise.

## Task 8: Proposals

None filed. The updated_docs noise problem is already covered by the 2026-10-28 PROPOSALS.md entry, and the index-gap clusters were filed yesterday.
