# Run report — 2026-12-16T06:18Z-local

The last agent success was 2026-12-15T06:26Z, so the search used the 72 h minimum window (since 2026-12-13). Today is Wednesday (UTC), so the weekly retrospective sweep did not run.

## Proposals and validator verdicts

| Action | Target | Verdict |
|---|---|---|
| add | Lyria 4 model card (`storage.googleapis.com/deepmind-media/Model-Cards/Lyria-4-Model-Card.pdf`) | **written**: `google-deepmind-lyria-4-model-card` (doc 538, v1626) |
| add | METR, "Measuring AI Abilities to Conceal and Detect Off Task Actions" (`metr.org/monitorability-paper.pdf`) | **written**: `metr-gpt-4o-independent-eval` (doc 539, v1627) |
| add | FAR.AI, "The Missing Link Between Evaluation Awareness and Behavior" | **written**: `far-ai-claude-opus-5-5-independent-eval` (doc 540, v1628) |
| add | Anthropic, "Evidence from scaling agents at Anthropic" (full-report PDF on assets.claude.com) | **written**: `anthropic-claude-mythos-5-other-5` (doc 541, v1629) |

**Lyria 4 (2026-12-15):**
- **Document:** the PDF is the same card as the deepmind.google HTML page (same title, "Published: December 2026"). The PDF follows the URL pattern of the cataloged Lyria 3 and 3.5 cards. The HTML page is recorded as `web_version` and the blog post as `announcement`.
- **Fields:** `closed` (API and Gemini app access).
- **Safety evals:** red-teaming is described as process only, and the frontier safety assessment defers to the Gemini 3.1 Pro / 3.7 Flash FSF results. So has_safety_evals is false and no risk domains are tagged.

**METR monitorability paper (2026-12-15):**
- **Scope:** 13 agents and 27 monitors, with per-model fitted concealment and monitor-ability scores (Tables 9-10).
- **Fields:** model_names are the 13 agents from Table 9. Tagged `loss_of_control`; `closed`.
- **Related URLs:** the blog post (`announcement`) and the score dataset zip (`dataset`).
- **Slug:** the validator built it from the first model name, so the row is `metr-gpt-4o-...`, which undersells it. That is the known family-slug issue (PROPOSALS 2026-08-27), so it was not re-filed.
- **Note:** the paper says GPT-6 Astra and Fable 5 could not be evaluated because of refusals and content blocks.

**FAR.AI eval-awareness post (2026-12-07):**
- **Scope:** ImpossibleBench cheat rates for 17 models under eval, reward-hacking and explicit-rule cues. Opus 5.5 is the only model whose cheating collapses (56% → 4%) under the bare eval cue.
- **Fields:** model_names lists only the five models named in the text; the full roster appears only in the figures. Tagged `loss_of_control`.
- **Timing:** this is the first time Phase A surfaced it, nine days after publication.

**Anthropic "Evidence from scaling agents" (2026-12-15):**
- **Content:** AI-R&D acceleration measurements: team scaling factor on 14 internal tests on Fable 5.2, training-step speedup on Mythos 5, and a model comparison across Opus 4.8, 5 and 5.5.
- **Fields:** `doc_type: other`, tagged `loss_of_control`, `restricted` (Mythos 5).
- **Related URLs:** the HTML page (`web_version`) and the one-page summary PDF (`other`).

## Task 1: Phase A candidates

These are the new links first seen 2026-12-16. Older candidates were triaged in earlier runs.

**Proposed:** Lyria 4 card (via the model-cards index and blog), the METR monitorability post, the FAR.AI eval-awareness post, and Anthropic scaling-agents (see above).

**Skipped:**
- **Anthropic "Disrupting … deceptive recruitment operation for Russia":** a single-case misuse disruption post co-published with OpenAI and Meta. It describes how Claude was used, but it does not evaluate any model, and OpenAI's "disrupting" case posts are not cataloged either. The broader threat-intelligence report class is cataloged (Sep 2026).
- **Anthropic "Policy principles for embedding independent evaluators":** a policy essay with no named-model evaluation.
- **Anthropic Economic Index (December report and data release):** usage economics, not model documentation.
- **Gemini Decision 2:** a non-generative "decision model" that scores fixed questions, comparable to a classifier or reranker. There is no model card and no safety evals, so it falls outside covered_model_class.
- **"How Gemini 4 is helping scientists accelerate their research":** a case-study showcase that names "Gemini" / "Gemini 4" only as a family, not a specific model.
  - Its free Antigravity access pilot gates price and usage tier, not capabilities, so it is not an access_policy.
  - The precedent mass-spectra row did name specific models.
- **NVIDIA:**
  - Nemotron-3.5-Decision-8B (BF16 and NVFP4) is a feature-extraction/decision model, so auxiliary.
  - Qwen4-35B-A3B-NVFP4 and Amazon-FMR-Ergo-NVFP4 are quantized re-hosts.
  - NV-ReaSyn-142M-v3 is a chemistry auxiliary model.
  - Also skipped: the Kumo tabular blog, the Omniverse/simready/ALLSIDES datasets and discussions, and the Nemotron-RL-litmus-bench dataset.
- **Tencent:**
  - Youtu-VL-A4B-Base is a Youtu-lab base checkpoint outside the Hunyuan scope note.
  - Also skipped: the AS1Bench dataset, the OmniEVIE discussion and the nnyao profile.
- **Other non-documents:** the inclusionAI SingVL discussion, the Baidu SVG paper, the Thinking Machines Bluesky link and the Epoch newsletter page.

## Task 2: Targeted web search

**Queries:**
- "system card" December 2026
- model card releases Dec 15
- trusted access programs December 2026
- Chinese labs (Qwen, DeepSeek, Kimi, GLM, MiniMax) in December
- UK AISI, CAISI, Apollo and Irregular December reports
- LSVP, Rosalind Biodefense, Daybreak, Glasswing and CVP
- "Kimi K3.1 Pro Cyber"
- OpenAI, xAI, Meta and Mistral on Dec 14-15

**Results:**
- **Already cataloged:** GPT-6.3 Astra system card, Qwen4-35B-A3B, DeepSeek V4.1 Flash 1214, GLM-5.4, MiniMax M4, Kimi K3.1 Pro (plus its FAR, SecureBio, UK AISI and CAISI evals), and the CVP / LSVP / Rosalind rows. "Kimi K3.1 Pro Cyber" in an aggregator timeline refers to the cyber-data removal in the already-cataloged K3.1 Pro.
- **Gemini 4 Argon → Carbon routing on Dec 15:** a deprecation/routing notice, out of scope.
- **Not allowlisted:** Microsoft MAI Cyber 2 Flash (already in PROPOSALS 2026-10-31) and Reflection's trusted access (already in PROPOSALS 2026-12-01).
- **Not allowlisted or press only:** FLI AI Safety Index Winter 2026, the Nature commentary, and aggregator posts.

Nothing else new.

## Task 3: Citation mining

**METR monitorability paper** cites:
- the GPT-6.3 Astra system card (cataloged)
- the UK AISI "Alignment Investigation of Mythos 5's Behaviour" PDF (cataloged as `uk-aisi-claude-mythos-5-independent-eval-2`)
- OpenAI's auto-review alignment post

**FAR.AI post** cites:
- "Models May Behave Worse When Eval Aware", an Alignment Forum post. Its publisher is not allowlisted, so I skipped it.
- arXiv benchmark papers, which are not model documentation.

**Scaling-agents report** cites Anthropic's earlier AI R&D posts, which are cataloged.

Nothing new to propose.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- `blocked_escalations` and `not_found` are both empty.
- `phase_a_summary.blocked` lists Hy4-flash and ERNIE-5.5-Flash-Base, both HTTP 429 with streak 2.
- I fetched both with read_doc.py and both returned HTTP 200. They are alive (transient HF rate limits), and no action is needed.

## Task 6: Document updates

The top 5 (v1304, v1056, v773, v1170, v924) are the same versions judged noise in earlier runs, with no new versions queued since 12-06. Nothing was annotated.

## Task 7: Friction

- **recurrence:** the stuck updated_docs top 5 (of 2026-11-30T06:25:47Z).

## Task 8: Proposals

None filed. The stuck queue, family-slug naming, Microsoft AI and Reflection AI are already in PROPOSALS.md.
