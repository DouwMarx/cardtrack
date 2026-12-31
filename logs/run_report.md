# Run report — 2026-12-31T06:18Z-local

The last agent success was 2026-12-30T06:27Z, so the search used the 72 h minimum window (since 2026-12-28). Today is Thursday (UTC), so there was no weekly retrospective sweep.

One proposal was submitted, an add, and it was **written**. Three friction entries were logged: one regression and two recurrences. No proposal was filed.

## Proposals and validator verdicts

| # | Action | Target | Verdict |
|---|---|---|---|
| 1 | add | LLaDA3.0-Air-Preview model card (`huggingface.co/inclusionAI/LLaDA3.0-Air-Preview`), inclusion_ai, model_card, open_weight_permissive (MIT), has_safety_evals false, no risk_domains | **written** (`inclusion-ai-llada3-0-air-preview-model-card`, doc 610, version 1888) |

LLaDA3.0-Air-Preview is a 124B-A5.5B MoE vision-language model built on Ling-3.2-Air. It uses block-diffusion self-speculative decoding. The HF repo was created on 2026-12-30.
- **Why it is in scope:** the inclusion_ai scope note includes the LLaDA line.
- **Evidence:**
  - The card reports 19 benchmark results and speedup tables. It has only a generic limitations section, so has_safety_evals is false.
  - Pandaily, AIBase and others covered the release, which meets the outside-the-repo notability requirement.

## Task 1: Phase A candidates (21 first seen 2026-12-31)

Earlier candidates were triaged in previous runs.

Today's candidates:
- **inclusionAI LLaDA3.0-Air-Preview:** became proposal #1.
- **inclusionAI SingGuard-RSI-4B:** I read the card. It is a guardrail classifier, which the inclusion_ai scope note excludes ("NOT: guardrail classifiers"), so I skipped it.
- **Other inclusionAI links, all skipped:**
  - LLaDA3.0-Live-GUFF is a quantization re-upload of a catalogued model.
  - GroovaMusic is a text-to-audio model outside the Ling/LLaDA scope.
  - Uni-Merge-Qwen3.5-9B-Embodied-9in1 is a merge artifact.
  - Two user profiles.
- **NVIDIA, all skipped:**
  - The Dory2.0 4B paper (2612.47240) belongs to a model that is already catalogued (`nvidia-nvidia-nemotron-labs-dory2-0-4b-model-card`).
  - Two Dory2.0 discussion threads.
  - Cosmos-1.0-Guardrail is a content-safety classifier, excluded by scope, and an old repo that was only updated.
- **Skipped as non-documents:**
  - Qwen2.5-Coder-Artifacts is a Space.
  - Tencent's Reelvolve link is a research paper; the other Tencent link is a user profile.
  - The GLM-5.4 link is a discussion thread.
  - SecureBio's "Twelve posts to catch up on" is a roundup.

## Task 2: Targeted web search

- **Release roundups** (AI Daily Digest 12-31, llmgateway, benchleader):
  - MiniCPM-o 5.5 (OpenBMB) and Xing4.1-flash (China Telecom) are not allowlisted.
  - Baseten Trusted Access (applications opened 12-30) is from Baseten, which is not allowlisted and is not a model publisher.
- **Qwen-Image-3.5** (Alibaba, 12-30) is in scope but hosted-only, and its only primary documentation is `qwen.ai/blog?id=qwen-image-3.5`.
  - That page is a client-rendered shell. read_doc extraction failed, WebFetch saw only the headline, and there is no HF repo.
  - I could not read it, so I did not propose it. Logged as friction.
- **xAI:** Grok 4.8 is still in private beta, with no model card.
- **UK AISI December posts:** the monitorability report and the Kimi K3.1 Pro cyber-ranges post are both catalogued. The 12-10 best-practices post is policy, not a model evaluation.
- **METR:** the 12-19 reward-hacking note and the 12-22 assessments are catalogued.
- **Restricted-access programs:**
  - The Daybreak, GPT-6.2 Cyber, Fairwind/Gemini Titanium and Cyber Verification Program documents are catalogued.
  - LSVP: no expansion news since September.
  - Claude Science: "Making Claude Science easier to use and share" (claude.com) describes the move from a standalone app into Claude on paid plans. It is a product migration whose only gate is a paid tier, so it is not an access policy and was skipped. The program row `anthropic.com/news/claude-science-ai-workbench` is already catalogued.

## Task 3: Citation mining

The new LLaDA3.0-Air-Preview card cites Ling-3.2-Air, which is already catalogued, and LLaDA3.0-Live, which was catalogued yesterday. I found nothing new.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- All five Phase A 429s returned HTTP 200 via read_doc, so they are alive and I made no status change:
  - Hy4-flash (streak 4)
  - ERNIE-5.5-Flash-Base (streak 4)
  - ERNIE-Image
  - Hy4
  - LingSante-3.1-flash
- `not_found` is empty.

## Task 6: Document updates

- The top 5 (v1304, v1827, v1056, v773, v1170) are the same versions earlier runs judged noise.
- I rechecked v773 (DeepSeek V4.1 Flash). Its whole diff is the HF auto-generated usage-snippet widget, so it is noise.
- No annotations were made.

## Task 7: Friction

- **2026-12-31T06:26:31Z** (`regression` of the RESOLVED.md "Page furniture … HF widgets" row, a4706386): v773 is pure HF widget churn but sits in the updated_docs queue, and the queue is still at its 20-entry cap.
- **2026-12-31T06:26:32Z** (`recurrence` of 2026-12-30T06:26:55Z): HF 429 false alarms.
- **2026-12-31T06:26:34Z** (`recurrence` of 2026-09-24T07:06:00Z): the qwen.ai client-rendered blog blocks Qwen-Image-3.5.

## Task 8: Proposals

None filed. The relevant entries already exist in PROPOSALS.md: 2026-09-07 (HF widget churn), 2026-10-28 (dismissing noise versions) and 2026-12-05 (HF Jobs block as furniture). The qwen.ai unfetchability is also already discussed there.
