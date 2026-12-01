# Run report — 2026-12-01T06:18Z-local

Last agent success: 2026-11-30T06:26Z. Search window: the 72 h minimum (since 2026-11-28). Today is a Tuesday, so the weekly retrospective sweep did not run.

## Proposals and validator verdicts

| Proposal | Verdict |
|---|---|
| field_update `related_urls` on `xai-grok-4-7-model-card`: kept announcement x.ai/news/grok-4-7, added web_version spacexsi.com/safety/model-cards/grok-4-7 | **written** (doc 335) |
| field_update `related_urls` on `xai-grok-4-6-model-card`: kept co_published Cursor PDF, added web_version spacexsi.com/safety/model-cards/grok-4-6 | **written** (doc 203) |
| field_update `related_urls` on `xai-grok-4-5-model-card`: added web_version spacexsi.com/safety/model-cards/grok-4-5 | **written** (doc 180) |

No adds today.

## Task 1: Phase A candidates (first_seen 2026-12-01, 102 links)

- **xAI → SpaceXSI rebrand (about 70 links)**: x.ai now redirects to spacexsi.com (confirmed: x.ai/news/biosafety-at-the-frontier ends at spacexsi.com/news/biosafety-at-the-frontier). As a result, the whole site, including the news archive, surfaced as new links.
  - **New safety hub** (spacexsi.com/safety): it hosts HTML editions of the Grok 4.7, 4.6 and 4.5 model cards. All three were read, and each was recorded as a `web_version` on its existing PDF row (above).
  - **Grok 4 / Grok 4 Fast / Grok Code Fast 1 cards** (2025): skipped. They are before the 2026-01-01 scope floor.
  - **"Biosecurity at the frontier"**: already catalogued as `xai-grok-4-6-other` (status moved). The old x.ai URL still redirects there.
  - **Grok 4.7 news post**: already the announcement on the 4.7 row.
  - **Remaining xAI links**: product, legal, funding and partner-distribution posts. Skipped.
  - **Stored media.x.ai PDFs**: still serve (the Grok 4.7 PDF re-read at HTTP 200).
  - **No config change needed yet**: the `xai` index_urls still point at x.ai, which redirects.
- **Mistral Multimodal Embed**: skipped. It is an embedding model, which is auxiliary.
- **MiniMax /h3-family**: skipped. It is a marketing and partner page, and MiniMax H3 is already catalogued.
- **UK AISI "Technical primer: how AI is being used to build AI"**: read and skipped. It is a general explainer on AI R&D automation that cites single data points but does not evaluate a named model, so it fails the system-card test.
- **NVIDIA links**: skipped.
  - CodonFM Encodon 5B: a domain biology model.
  - llama-embed-nemotron-8b, Nemotron-3.5-Embed/Rerank NVFP4: embeddings and rerankers.
  - Also an AutoFA blog post, a dataset and a user profile.
  - All are out of scope under NVIDIA's scope note.
- **inclusionAI SingVL_S1_27B, ZwZ2-27B-Qwen3.8 (+GGUF), Skill-Venus embedding/data**: skipped. They fall outside the inclusionAI scope (Ling/LLaDA lines) and none has outside announcement evidence.
- **baidu/Unlimited-SVG**: read and skipped. It is a task-specific SVG generator with no announcement outside the repo.
- **HF papers (DMTP, LiT, Skill-Venus, Bowerbird) and user profiles**: skipped.
- **Older carried-over candidates**: triaged in earlier runs and not revisited.

## Task 2: Targeted web search

Queries:
- "system card new model December 2026"
- "model card release November 30 2026 AI safety evaluation"
- Trusted-access program phrases
- AISI/CAISI pre-deployment reports Nov 2026
- The Anthropic pause essay
- Gemini model card Dec 2026
- METR/Apollo/Epoch late Nov
- DeepSeek/Qwen/Kimi/GLM late Nov
- Qwen4-Max model card
- OpenAI system card addendum late Nov
- Meta/Mistral late Nov
- Program names (Glasswing, Rosalind, Daybreak, verification program)
- NATO/Daybreak on openai.com

Results:
- **Reflection AI Project Iris (2026-11-30)**: Reflection published a Beam Safety Technical Report (read: OSF assessment across bio, chem, loss of control and cyber, plus ISE refusal results), a Beam model card and tech report, and a release post.
  - Reflection is not allowlisted, so nothing was proposed.
  - Filed a PROPOSALS.md entry to add `reflection_ai`. It is the first such entry; earlier runs had only mentioned this in run reports.
- **Amodei, "We Must Pace the Frontier, Part 2" (darioamodei.com, 2026-11-30)**: skipped. It is a personal policy essay on a non-allowlisted domain that announces a general release pause without naming a gated model. Press coverage only otherwise.
- **OpenAI "Putting frontier cyber models in more trusted hands"** (Daybreak Cyber Partner program): read and skipped. The page names no specific model or family, only "frontier cyber models" via Daybreak Blue/Red, so it fails the named-model gate. The Daybreak help-center overview, which names the models, is already catalogued.
- **Qwen4-Max**: skipped. There is still no official model card or technical report (closed weights).
- **Already-catalogued items**: Gemini 4 Neon/Argon cards, GPT-Rosalind-6 addendum, GPT-6.2 cards, Mistral Large 4, the METR Q4 update, and Kimi K3.1 Pro.

Silent orgs: Palisade, Poolside and SaferAI were swept yesterday. xAI's newest row is still Grok 4.7 (2026-09-21), and its own card index confirms no newer card. Qwen's newest row is 2026-09-22; Qwen4-Max has no doc.

## Task 3: Citation mining

No documents were added in the last run beyond doc 501 (Apollo Codex auto-review), which was mined yesterday. The xAI HTML cards duplicate the stored PDFs, so they gave no new leads. No weekly sweep (not Monday).

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- `blocked_escalations` is empty and `not_found` is empty.
- `phase_a_summary.blocked`: four HF pages returned 429 with streak 2 (tencent/Hy4, tencent/Hy4-flash, baidu/ERNIE-5.5-Flash-Base, baidu/ERNIE-Image).
- I spot-checked tencent/Hy4 and baidu/ERNIE-Image with read_doc.py: both returned HTTP 200 with full content. They are alive, and the 429s are rate limiting.

## Task 6: Document updates

There are no new versions. The 20 queue entries are the same ones judged noise in earlier runs (top 5: v1304, v1056, v773, v1170, v924). No annotations were proposed.

## Task 7: Friction logged

- `recurrence` (of 2026-11-26T06:32:41Z): Phase A HF 429 on four pages that read_doc.py fetches fine.
- `recurrence` (of 2026-11-30T06:25:47Z): the update queue is entirely already-judged noise.

## Task 8: Proposals

- Filed: "Reflection AI publishes a frontier open-weight safety report (Beam) but is not an allowlisted publisher".
