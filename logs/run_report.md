# Run report — 2026-12-02T06:17Z-local

Last agent success: 2026-12-01T06:26Z. Search window: the 72 h minimum (since 2026-11-29). Today is a Wednesday, so the weekly retrospective sweep did not run.

## Proposals and validator verdicts

| Proposal | Verdict |
|---|---|
| add `uk_aisi` independent_eval: "UK AISI Cyber Testing of GPT-6.2 Astra and GPT-6 Astra" (Zero Energy cyber range technical report PDF, 2026-12-01; blog post as announcement; cyber; closed) | **written**: `uk-aisi-gpt-6-2-astra-independent-eval` (doc 502) |
| annotate_version `nvidia-nemotron-labs-image-30b-a3b-model-card` v1398 (VisualCreation harness released; inference example fixed) | **written** |

## Task 1: Phase A candidates (first_seen 2026-12-02, 31 links)

- **UK AISI "GPT-6 Astra and GPT-6.2 Astra solve Zero Energy"**: added (above). I read both the blog and the linked technical report.
  - Models: GPT-6.2 Astra solved the range in 12/12 runs and GPT-6 Astra in 11/11 completed runs; GPT-5.6 Sol solved none. All were tested with cyber safeguards off.
  - The report supports OpenAI's "Critical" cyber designation for both Astra models.
  - Following the precedent of the Mythos 5 alignment-investigation row, the PDF is canonical and the blog is the announcement.
  - NCSC published a companion commentary for defenders, recorded in notes; it is not a copy of the report.
- **UK AISI letter to PM Andy Burnham (29 Nov, PDF on gov.uk)**: read and skipped. It is a policy briefing that pulls together third-party evidence and does not evaluate a named model.
  - It says further AISI cyber evaluations will be published "in the coming week"; today's report is presumably one of them, so watch for more.
- **CellGemma (model card + blog)**: read and skipped. It is a non-conversational cell-perturbation predictor fine-tuned from Gemma 4 E4B, and its card has no safety evals, so it falls outside `covered_model_class` (domain predictor).
- **DeepMind "scientific data curation with Antigravity" blog**: skipped. It is a product/tool showcase.
- **Mistral "Voxtral Transcribe 3" deep dive**: skipped. Mistral's scope note excludes transcription.
- **Redwood "Preventing AI research sabotage will be very hard"**: read and skipped. It is an essay; its GPT-6 Astra discussion cites OpenAI's own findings, already catalogued.
- **Palisade "impending cryptographic disaster"**: read and skipped. It is an essay, reposted from LessWrong.
- **Remaining links**: HF user profiles, papers, discussions, Tencent Yuanbao rerankers, a Nemotron rerank NVFP4, inclusionAI UBTree/Ming-Image-Layer/dataset, and a Redwood author page. All skipped as noise or auxiliary under the scope notes.

## Task 2: Targeted web search

Queries:
- "system card new AI model December 1 2026"
- OpenAI system card/addendum December 2026
- Gemini model card / FSF report December 2026
- METR/Apollo/CAISI/Epoch pre-deployment reports Nov 30
- Chinese open-weight model cards December 2026
- Meta/Mistral/xAI/Microsoft/Cohere cards Nov 30 to Dec 1
- Trusted-access/verification program December 2026
- Program-name poll (GPT-Rosalind, Daybreak, LSVP, Claude Science, Gemini for Science)
- AI lattice/LWE cryptography (the lead came from the Palisade post)
- Nemotron 4 Super model card
- Amazon Ergo model card

Results:
- **Amazon Ergo 1.0 (2026-12-01)**: a 1.1T/55B-active open-weight frontier model with an HF model card and an AWS AI Service Card.
  - I read the service card. It reports pre-release Frontier Model Safety Framework testing: CBRN and harmful manipulation with Alice.io, offensive cyber with Gray Swan, loss of control, and >90% automated red-team resilience. A Frontier Model Safety Report is "forthcoming".
  - Amazon is not allowlisted, so nothing was proposed. I filed a PROPOSALS.md entry to add `amazon`.
- **Anthropic lattice-cryptography papers (2026-11-30, github.com/anthropics/formal-math)**: skipped.
  - They are four math papers plus Lean proofs whose results were "discovered by an internal research Claude model" that is not named.
  - They are research output, not an evaluation, and anthropic.com has no accompanying post.
  - Anthropic's earlier "Discovering cryptographic weaknesses" post (Mythos Preview) is already catalogued.
- **NVIDIA Nemotron 4 Super (announced 2026-12-01 at GTC DC)**: skipped. There is no model card yet; availability is expected in early 2027. Recheck then.
- **LSVP / Claude Science changelog (2026-12-01)**: the default model switched from Opus 5 to Opus 5.5 for LSVP users. This is a changelog line, not a new policy document, and the LSVP and Claude Science rows already exist.
- **Already catalogued**:
  - METR Nov 30 press coverage, which refers to METR's Nov 5 Anthropic AI R&D acceleration assessment
  - METR OpenAI monitoring red-team (Oct 22)
  - Fable/Mythos 5.2 cards
  - Gemini Omni 1.2 Flash / 4 Argon cards
  - GPT-Rosalind-6 addendum
- **Not new**: Mistral Multimodal Embed (skipped yesterday as auxiliary).

Silent orgs: the same picture as yesterday (Palisade, Poolside and SaferAI were swept 11-30; xAI's newest card is still Grok 4.7).

## Task 3: Citation mining

I mined doc 502's references. Folkerts et al. 2026 (arXiv 2603.11214) corresponds to the existing March AISI multi-step cyber row. The OpenAI Preparedness Framework v2 (Apr 2025) predates the scope floor. No new leads.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- `blocked_escalations` lists tencent/Hy4, tencent/Hy4-flash and baidu/ERNIE-Image (429, streak 3).
- `phase_a_summary.blocked` also lists inclusionAI LingSante-3.1-flash, LingSante-3.1-air-VL and Ling-3.2-air (429, streak 1).
- All six returned HTTP 200 with full model-card content via read_doc.py. They are alive, so no status changes; the 429s are rate limiting.
- `not_found` is empty.

## Task 6: Document updates

- The top 5 (v1304, v1056, v773, v1170, v924) are the same versions judged noise in earlier runs, so nothing was proposed for them.
- Today's one fresh version, nvidia-nemotron-labs-image-30b-a3b-model-card v1398 at rank 13, was read and annotated (written).
  - What changed: the VisualCreation harness went from "will be released upon legal clearance" to released (README, setup guide, demo), and the image-generation example now prefills the size header.
  - I read past the top-5 rule on purpose, because the top 5 were all known noise.

## Task 7: Friction logged

- `recurrence` (of 2026-11-26T06:32:41Z): the HF 429 blocks have now escalated at streak 3, and all pages are alive.
- `recurrence` (of 2026-11-30T06:25:47Z): the update-queue top 5 are stuck on noise, and today a fresh substantive version sat at rank 13. The 2026-10-28 PROPOSALS entry already covers the fix.

## Task 8: Proposals

- Filed: "Amazon releases a frontier open-weight model (Ergo 1.0) with FMSF safety evals but is not an allowlisted publisher".
