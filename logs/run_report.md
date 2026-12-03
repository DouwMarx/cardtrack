# Run report — 2026-12-03T06:18Z-local

Last agent success: 2026-12-02T06:27Z. Search window: the 72 h minimum (since 2026-11-30). Today is a Thursday, so the weekly retrospective sweep did not run.

## Proposals and validator verdicts

| Proposal | Verdict |
|---|---|
| add `securebio` independent_eval: "GPT-6.2 Astra Pre-Release Testing Report" (substack post canonical, 2026-12-02; full report PDF dated 2026-11-25 as full_document; securebio.org copy as web_version; cbrn, loss_of_control; closed) | **written**: `securebio-gpt-6-2-astra-independent-eval` (doc 503) |
| add `uk_aisi` independent_eval: "Evidence & Trends in AI Monitorability" (technical report PDF canonical, blog as announcement, 2026-12-02; loss_of_control; restricted) | **written**: `uk-aisi-gpt-6-astra-independent-eval-2` (doc 504) |
| add `openai` system_card: "Expanding Dots to ChatGPT Plus System Card" (PDF dated 2026-12-01 canonical, hub page as web_version; GPT-6.2 Sol; societal_harm, loss_of_control; closed) | **written**: `openai-gpt-6-2-sol-system-card` (doc 505) |
| add `google_deepmind` model_card: "Gemini 4 Audio (Live, Live Translate)" (2026-12-02; Gemini 4 Live + Live Translate; has_safety_evals false; closed) | **written**: `google-deepmind-gemini-4-live-model-card` (doc 506) |

The validator auto-generated two slugs that read oddly; the operator may want to rename them:
- `uk-aisi-gpt-6-astra-independent-eval-2`: the report covers many models, not mainly GPT-6 Astra.
- `openai-gpt-6-2-sol-system-card`: the document is the dots deployment card, not the GPT-6.2 Sol card.

## Task 1: Phase A candidates (first_seen 2026-12-03, about 40 links)

- **SecureBio GPT-6.2 Astra pre-release report** (both the substack and securebio.org links): added. I read the post and the full PDF.
  - Key results: VCT about 61% and ASE 69.8% for the railfree variant. An early classifiers-off variant refused only 2.1% on screening evasion; OpenAI's updated variant refused 100%. With production safeguards, BioTIER was 79.8% refuse / 99.0% permit.
  - Section 7 of the PDF covers verbalized evaluation awareness and checks for intentional underperformance, hence the `loss_of_control` tag.
  - Canonical choice follows the publisher's existing convention (the GPT-6 Astra row uses the same layout), with the PDF recorded as `full_document`.
- **UK AISI "How AI systems are becoming harder to monitor"**: added via its technical report.
  - I read the blog and the PDF. They contain measured monitorability results for named models: no-CoT time horizons for GPT-6 Astra, sandbox-escape monitor evasion for pre-release Mythos 5.2 (45%), and evaluation awareness (96%).
  - Marked `restricted` because Mythos is a vetted-access model.
- **UK AISI "Technical primer: monitorability"**: read and skipped. It is an explainer with no model evaluation.
- **OpenAI "Expanding Dots to ChatGPT Plus System Card"**: added (PDF found at the hub's usual `/slug/slug.pdf` path).
  - New evals: consumer and workplace improper-action evals and an agentic safe-completions table.
  - Bio and cyber are deferred to the GPT-6.2 Sol card, so they are not tagged.
  - The card mentions "previous dots evaluation results", but no earlier dots card is on the hub index.
- **Gemini 4 Audio model card + Gemini 4 Live blog**: added as one row, with the blog as the announcement.
  - The frontier-safety section relies on Gemini 3.7 Flash and Gemini 4 Hydrogen results, and no model-specific safety results are reported, so `has_safety_evals` is false.
- **Anthropic "Wellbeing and AI use"**: read and skipped. It is an observational study of about 2,000 users, not an evaluation of a named model; its incidental sycophancy rates do not pass the system-card test.
- **Anthropic "Joint statement on post-quantum cryptography"**: skipped as a policy statement.
- **Mistral watermark (Keyrings/TextOrca), content-authenticity post and GLM-5.4-on-Mistral-Cloud post**: skipped. These are research and product posts, and GLM-5.4 is already catalogued as `zai-glm-5-4-model-card`.
- **Meta links**: muse.ai, dev.meta.ai, Muse Code, Muse Spark Open, Muse Glimmer, plus privacy and cookie pages. These are product and nav pages; the Spark Open and Glimmer cards already exist.
- **NVIDIA Alpamayo2-Edge-Robotics**: read and skipped.
  - It is a 2.6B navigation VLA research checkpoint (Dec 1) with no safety evals and no announcement found outside the repo, so it fails `notable_release`.
- **Other NVIDIA links**: skipped. Nemotron-4-340B ×3 are 2024 models touched by a re-upload; MiniMax-H3 FP8/NVFP4 are quantizations; Ising decoders and asenavln-4b are auxiliary.
- **Remaining links**: HF profiles, papers, discussions, a Ming-Image space and Baidu papers. All skipped as noise.

## Task 2: Targeted web search

Queries:
- "system card new AI model December 2 2026"
- open-weight model card/technical report December 2026
- trusted/restricted access/verification program December 2026
- METR/Apollo/CAISI reports December 2026
- Anthropic LSVP/Claude Science/system card December 2026
- program-name poll (GPT-Rosalind, Daybreak, Gemini for Science, Co-Scientist, CodeMender)
- DeepSeek/Qwen/Kimi/GLM/MiniMax releases Nov 30 to Dec 2
- xAI/Meta/Mistral/Microsoft cards December 2026
- "Kimi K3.1 Pro Prime"
- "MAI Code 2"

Results:
- **Already catalogued**: GLM-5.4, DeepSeek-V4-Pro-0813, the Fairwind program and the LSVP rows.
- **Already filed in PROPOSALS.md (not re-filed)**:
  - Amazon Ergo (filed 2026-12-02).
  - Microsoft MAI Code 2 (model-card PDF exists, 2026-11-17). Microsoft is still not allowlisted; the 2026-10-31 entry covers it.
- **Already known**: Qwen4-Max has no fetchable primary doc (friction 2026-11-17).
- **Kimi K3.1 Pro Prime (reported 2026-11-20)**: I found no Moonshot model card or report, only press/aggregator mentions. Recheck the HF org.
- **Ai2 DR Tulu 2** (4B deep-research agent, Dec 2): Ai2 is not allowlisted, and this is a small research agent, so no proposal was filed.
- **LSVP default model switch to Opus 5.5 (Dec 1)**: a changelog line already noted yesterday.
- **Silent orgs**: no change from yesterday's picture.

## Task 3: Citation mining

I mined the references of the AISI monitorability report and the SecureBio report. The cited items are already catalogued or out of scope:
- Apollo's GLM-5.3 update-aware reasoning post and OpenAI's covert-underperformance misalignment report are already catalogued.
- The Gemini 4 safety report is already catalogued.
- Redwood's no-CoT math post (Dec 2025) predates the scope floor.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- tencent/Hy4 and tencent/Hy4-flash are in `blocked_escalations` (429, streak 4).
- `phase_a_summary.blocked` also lists baidu/ERNIE-5.5-Flash-Base (streak 1) and inclusionAI/LingSante-3.1-flash (streak 2).
- All four return HTTP 200 with full cards via read_doc.py. They are alive, so no status changes.
- `not_found` is empty.

## Task 6: Document updates

- No new versions since the last run.
- The top 5 (v1304, v1056, v773, v1170, v924) are the same versions judged noise in earlier runs, so nothing was proposed.
- I re-checked v1376 (Mistral Medium 3.5): it is the docs.mistral.ai layout redesign already logged as noise on 2026-11-29.

## Task 7: Friction logged

- `recurrence` (of 2026-11-26T06:32:41Z): HF 429 escalations at streak 4; all pages are alive.
- `recurrence` (of 2026-11-30T06:25:47Z): the update queue holds only already-judged noise.

## Task 8: Proposals

None filed. Microsoft and Amazon are already covered in PROPOSALS.md.
