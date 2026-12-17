# Run report — 2026-12-17T06:20Z-local

The last agent success was 2026-12-16T06:27Z, so the search used the 72 h minimum window (since 2026-12-14). Today is Thursday (UTC), so the weekly retrospective sweep did not run.

## Proposals and validator verdicts

| Action | Target | Verdict |
|---|---|---|
| add | Google, "Advancing frontier cyber defense with Gemini Titanium" (blog.google, 2026-12-16) | **written**: `google-deepmind-gemini-titanium-access-policy` (doc 542, v1642) |
| add | Gemini Live 1 model card (PDF, 2026-12-16) | **written**: `google-deepmind-gemini-live-1-model-card` (doc 543, v1643) |
| add | Gemini Live Duplex 1 model card (PDF, 2026-12-16) | **written**: `google-deepmind-gemini-live-duplex-1-model-card` (doc 544, v1644) |
| add | Epoch AI, "Testing the limits of inference scaling for research mathematics" (2026-12-16) | **written**: `epoch-ai-gpt-6-astra-independent-eval-5` (doc 545, v1645) |
| add | OpenAI, "Dynamic Weird Machine Programming" (2026-12-15) | **written**: `openai-gpt-6-cyber-other-2` (doc 546, v1647) |
| new_version | GPT-6.1 Terra addendum PDF (Skydive appendix added 2026-12-14) | **written**: `openai-gpt-6-1-terra-addendum` v1646 |
| annotate_version | `openai-gpt-6-1-terra-addendum` v1646 | **written**, twice (see below) |

**Gemini Titanium (2026-12-16):**
- **What it is:** Google's frontier cyber model, available only to vetted organizations through the new Fairwind Beacon tier of the Fairwind Program.
- **Why access_policy:** the post names the model and sets out eligibility and vetting, the same pattern as the cataloged Gemini 4 Neon and 3.8 Flash Cyber Fairwind rows.
- **Fields:** `restricted`; has_safety_evals true; tagged `cyber`. The post reports SEC-bench Pro 92.2%, ExploitBench PLUS 63.5%, SRE-Bench 99.2%, AI red-teaming attack success rates, and Gray Swan IPI 0.3% ASR@15.
- **Related URL:** the Fairwind program page, which already lists the Beacon tier.
- **No model card exists.** deepmind.google has none, and press coverage notes it is missing. Watch for one. Wiz's companion post is not allowlisted.

**Gemini Live 1 and Gemini Live Duplex 1 (2026-12-16):**
- **Documents:** two separate cards. Each PDF is the same card as its deepmind.google HTML page (`web_version`). The shared blog post is recorded as `announcement`.
- **Covered class:** both are unified speech dialogue models.
- **Safety evals:** red teaming is described as process only, and the frontier safety assessment defers to Gemini 3.7 Flash and 4 Hydrogen. So has_safety_evals is false and no tags are set, the same as the Lyria 4 precedent. Both are `closed`.

**Epoch FrontierMath Erdős inference scaling (2026-12-16):**
- **Scope:** a capability evaluation of GPT-6 Astra and GPT-6.2 Astra at 32× budget. It passes the system-card test.
- **Fields:** no safety content, so no tags; `closed`.

**OpenAI Dynamic Weird Machine Programming (2026-12-15):**
- **Content:** GPT-6 Cyber reached RCE in every run against an NGINX HTTP/2 bug (CVE-2026-123007), where the hardcoded exploit failed in every run.
- **Fields:** `cyber`, `restricted`. It is cataloged like the existing "A thousand fewer paths to root" row.
- **Caveat:** the post gives no run count.
- **How it was found:** it never reached candidates; web search found it.

**GPT-6.1 Terra Skydive appendix:**
- **What changed:** OpenAI revised the addendum PDF in place on 2026-12-14, adding "Appendix: Skydive" (computer-use interface).
- **Gap:** the live PDF extracts to about 78k chars and the stored version to about 59.7k chars, with no Skydive text. Phase A had not re-fingerprinted it.
- **Action:** I proposed `new_version` and it was captured as v1646.
- **Annotation:** I annotated v1646, then re-annotated it the same run. My first summary overstated the Preparedness section, which only restates the High bio/chem and Critical cyber designations. The corrected summary is the second write.

## Task 1: Phase A candidates (first seen 2026-12-17; older ones were triaged in earlier runs)

**Proposed:** Gemini Titanium, the Gemini Live 1 and Live Duplex 1 model cards (via deepmind.google model-card links and the blog post), and the Epoch report.

**Skipped:**
- **Meta Muse Video 2 / Muse Image 2:** a creator showcase plus an API docs page (dev.meta.ai/docs/muse-video). No model card exists; research.meta.ai/static/muse-video-2-model-card returns 404, and the posts carry no measured results. Revisit if a card appears.
- **Meta media-generation hub page:** a product page.
- **SecureBio "How AI refusals affect scientists"** (both copies): a workshop survey of virologists' experiences by developer. It names no specific model, so it fails the system-card test.
- **Anthropic "Model Hardware Standard with Arm":** hardware/standards, not model documentation.
- **NVIDIA:**
  - DenseReward (model and dataset) is a reward model, so auxiliary.
  - The gr00t-n1.7 sharpa checkpoints are training checkpoints.
  - Also skipped: the Nemotron-Personas-Malaysia and PhysicalAI-Event-Videos datasets, the yunju_backup collection, the articles page and papers.
- **Tencent:** the AS1Bench, visual-reasoning and world-model papers, and a profile link.
- **Other non-documents:** HF articles/profile links for Moonshot, Z.ai, MiniMax and Baidu; the MiniMax Code page; StepFun and Qwen papers; and the inclusionAI FineRich dataset and collection.

## Task 2: Targeted web search

**Queries:**
- "system card" December 16 2026
- December 2026 model card releases (OpenAI, Anthropic, xAI, Mistral)
- trusted access programs December 2026
- Chinese labs on Dec 16
- AISI, CAISI and Apollo December reports
- OpenAI and Anthropic news on Dec 16
- "OpenAI Skydive system card"
- GPT-6 Cyber NGINX
- Apollo "Scheming Assessments"
- LSVP, CVP, Rosalind, Daybreak and Glasswing

**Found and proposed:** Dynamic Weird Machine Programming, and the Skydive appendix (captured as a new version, not a new row, because it lives inside the existing GPT-6.1 Terra addendum PDF).

**Skipped:**
- **Apollo "Scheming Assessments: Embedded Evaluations Program"** (2026-12-09): a program and methodology description with no named-model evaluation.
- **Gemini Transcribe 1** (Dec 10): ASR, so auxiliary.
- **Modal Cyber Defense Program and Microsoft MAI Cyber 2 Flash:** neither publisher is allowlisted (Microsoft is already in PROPOSALS 2026-10-31).

**Already cataloged:** DeepSeek V4.1 Flash 1214, GPT-6.3 Astra, Nano Banana 3, the LSVP and CVP rows, and Anthropic's scaling-agents report (which drove the "agents outnumber staff" coverage).

## Task 3: Citation mining

- **Titanium post:** cites the Gemini 4 safety post (cataloged), Wiz (not allowlisted) and benchmark sites.
- **Live cards:** cite Gemini 3.7 Flash and 4 Hydrogen (cataloged) and Gemini 3 Pro (predates the 2026-01-01 floor).
- **Epoch report:** cites METR's Q4 capability update and AlphaProof Nexus. I did not chase these further this run.

Nothing new was proposed from citations.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

`blocked_escalations`, `phase_a_summary.blocked` and `not_found` are all empty. There was nothing to check.

## Task 6: Document updates

- **Queue:** the top 5 (v1304, v1056, v773, v1170, v924) are the same versions judged noise in earlier runs, so nothing in the queue was annotated.
- **Manual annotation:** the one annotation this run is v1646 (Terra, above), which I captured by hand.

## Task 7: Friction

- **recurrence** of 2026-11-12T06:27:23Z: another openai.com/index post never reached candidates.
- **other:** a revision-capture gap. The Terra PDF was revised on 12-14 with no version stored, and fingerprint_checked was 77 of 508 today. This is an instance of the 2026-08-18 superseded-edition proposal.
- **recurrence** of 2026-11-30T06:25:47Z: the stuck updated_docs top 5.

## Task 8: Proposals

None filed. These are already in PROPOSALS.md:
- superseded-edition detection (2026-08-18)
- unwatched publication paths (2026-08-14 index_urls entry, which covers the OpenAI index gap)
- Irregular / Gray Swan (2026-09-09)
- Microsoft (2026-10-31)
