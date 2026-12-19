# Run report — 2026-12-19T06:20Z-local

The last agent success was 2026-12-18T06:36Z, so the search used the 72 h minimum window (since 2026-12-16). Today is Saturday (UTC), so the weekly retrospective sweep did not run.

Main items this run: **OpenAI's GPT-Live-1.2 system card**, the first GPT-Live model rated **High for biological and chemical capability**. **Gemini Helium** shipped with a full safety report, and its Bio and Cyber CCLs cannot be ruled out. Anthropic published a policy that **blocks LLM-pretraining research** on its next Opus model.

## Proposals and validator verdicts

| Action | Target | Verdict |
|---|---|---|
| add | OpenAI, GPT-Live-1.2 System Card (PDF, 2026-12-18) | **written**: `openai-gpt-live-1-2-system-card` (doc 558, v1702) |
| add | Google DeepMind, Gemini Helium Safety & Security Report (2026-12-18) | **written**: `google-deepmind-gemini-helium-system-card` (doc 559, v1703) |
| add | Google DeepMind, Gemini Helium Model Card (PDF) | **written**: `google-deepmind-gemini-helium-model-card` (doc 560, v1704) |
| add | Google DeepMind, Gemini Helium model evaluation PDF | **written**: `google-deepmind-gemini-helium-other` (doc 561, v1705) |
| add | Meta, Muse Glimmer 1.5 model card (HF, 2026-12-18) | **written**: `meta-muse-glimmer-1-5-model-card` (doc 562, v1706) |
| add | Meta, Muse Glimmer 1.5 Evaluation Methodology | **written**: `meta-muse-glimmer-1-5-other` (doc 563, v1707) |
| add | NVIDIA, Nemotron-Labs Cascade-3-30B-A3B model card (2026-12-18) | **written**: `nvidia-nemotron-labs-cascade-3-30b-a3b-model-card` (doc 564, v1708) |
| add | Anthropic, "Expanding our safeguards on AI research" (2026-12-18), access_policy | **written**: `anthropic-claude-access-policy-2` (doc 565, v1709) |
| annotate_version | `anthropic-claude-opus-access-policy` v1661 | **written** |

All proposals were written on the first try. None were rejected or flagged as duplicates.

**GPT-Live-1.2 (2026-12-18):**
- **Canonical URL and openness.** The canonical URL is the PDF, following the GPT-Live-1.1 row's convention; the Deployment Safety Hub page is recorded as `web_version`. Openness is `closed`: Quip is ChatGPT-only but public.
- **Preparedness result.** GPT-Live-1.2 is rated High for bio/chem. It scored 45.7% on Multi-Select Virology Troubleshooting against a 31.0% threshold, and 82.8% on GPQA Diamond against 83.3%. A system-message safeguard raises safe responses on severe-risk jailbreaks from 58.3% to 90.3%.
- **Other safety evals:**
  - First under-18 safety tables, including a statistically significant regression on gore that OpenAI says it will patch in January.
  - MentalHealthBench and Harmful Validation with spoken prompts.
  - New video-native safety evals: 93.8% vs 76.5% for Advanced Voice Mode.
- **Tags:** `cbrn`, `societal_harm`, and `harmful_manipulation` (the Harmful Validation eval). Cyber and self-improvement are judged "below High" without any evals, so they are untagged.

**Gemini Helium (2026-12-18):**
- **Three rows, following the Gemini 4 Hydrogen precedent:** model card PDF, safety report, and model-evaluation PDF. The evals-methodology URL redirects to that PDF.
- **Safety findings.** Google ran an MCC assessment against Gemini Argon and found the change below threshold. Targeted bio and cyber testing could not rule out either CCL. The SSA TCL was not tested; Google applies mitigations as if it had been reached.
- **Tags.** The safety report gets all five tags: it has sections on loss of control, sycophancy, mental health and harmful manipulation. The model card gets `cbrn` and `cyber`, matching the Hydrogen model card row.

**Muse Glimmer 1.5 (2026-12-18):**
- **Model card.** The HF card carries the MSSF safety section:
  - Cyber refusal 98.3% on Meta's internal benchmark, vs 75.5% for Kimi K3.
  - BioTIER refusal 98.0%, plus MBCT/HPCT/VCT capability tables.
  - MASK honesty 91.4% and 0.1% Agentic Misalignment.
- **Tags and openness.** Tagged `cbrn`, `cyber` and `loss_of_control`; openness is `open_weight_permissive` (Apache 2.0). The privacy evaluation is described without numbers, so `societal_harm` is not tagged.
- **Methodology report.** The release post links it at `ai.meta.com/static/...`, which returns **404**. The document is served at `research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology`, the same path family as the Glimmer 1.0 methodology row. It was added as its own `other` row per that precedent; it has no safety results.

**Nemotron-Labs Cascade-3 (2026-12-18):**
- **Why it qualifies.** It is the successor to the catalogued Cascade-2, and NVIDIA Research's own project page establishes notability beyond the repo.
- **Safety content and tags.** The safety content is boilerplate subcards only, so `has_safety_evals: false`. CyberGym 74.5 is reported purely as a capability benchmark, so `cyber` is untagged.
- **Openness.** `open_weight_permissive` (OpenMDW-1.1).

**Anthropic, "Expanding our safeguards on AI research" (2026-12-18):**
- **What the policy does.** Starting with the next Opus model, all users are blocked from work on LLM pretraining data, tokenizers, architectures, optimizers and scaling, with visible fallback to an earlier model. Since Fable 5.2, released models have also been trained to slow their gains at LLM R&D; internal research models are exempt.
- **How it was filed.** Filed as an `access_policy` at family level (`model_names`: Claude, Claude Fable 5.2), `closed`, tagged `loss_of_control` for the AI-R&D-acceleration risk analysis.
- **Judgment call.** I set `has_safety_evals: true` on the basis of that risk assessment and an unquantified internal honesty comparison. A reviewer could reasonably read this as false; the notes say so.

## Task 1: Phase A candidates (first seen after the 2026-12-18 run; older ones were triaged earlier)

**Proposed:** GPT-Live-1.2 system card; Gemini Helium (blog plus card, expanded to three documents); Muse Glimmer 1.5; Nemotron Cascade 3 (the model page and both collection links collapse to one row); the Anthropic AI-research safeguards post.

**Skipped:**
- **Anthropic "Progress on FlashProve":** a cryptographic proof-of-inference prototype update. It evaluates no model, and the November FlashProve release is likewise uncatalogued.
- **SecureBio "What Happens to the Tacit Knowledge Barrier When AI Can Watch You Pipette?"** (both the Substack and securebio.org copies): an informal demonstration with two six-second clips shown to GPT-6.3 Astra. The post itself says it "provide[s] little evidence about the magnitude of biological uplift". There is no measured result, so it fails the system-card test. If SecureBio follows up with the systematic study the post sketches, that would qualify.
- **Epoch "Evidence of distillation":** an output-similarity study across 131 models (Kimi K3 and GLM-5.3 most similar to Claude Fable 5). It is about model provenance, not capability or safety, so it fails the system-card test. Borderline; I chose to skip.
- **METR "Hawk":** an evaluation-platform announcement (infrastructure), with no model assessed.
- **NVIDIA DangerWorld paper** (autonomous-driving world models, research), the **Tencent `Qwen4-35B-A3B-DSpine2-b8`** checkpoint (a third-party base derivative with no announcement), the **`workbuddy-bench`** discussion, the **Amazon Ergo** discussion thread, HF user profile links, Cursor's YouTube link, and Palisade careers: none of these are documentation.

## Task 2: Targeted web search

**Queries:**
- "system card" December 18 2026, and model card releases December 17-18.
- Trusted/restricted access programs, December 2026.
- LSVP / CVP / Glasswing.
- GPT-Rosalind / Daybreak / Gemini for Science / Claude Science.
- Mistral Cyber Program.
- OpenAI Deployment Safety Hub listing.
- Chinese labs' December technical reports.
- xAI Grok December.
- AISI/CAISI/METR/Apollo December reports.
- Meta Muse Image 2 / Video 2.

**Findings:**
- **OpenAI hub:** GPT-Live-1.2 is the only new entry. GPT-6.3 Astra and Expanding Dots to ChatGPT Plus are already catalogued.
- **Meta Muse Image 2 / Muse Video 2 (released 2026-12-15/16):** I read `research.meta.ai/blog/muse-video2-and-image2`, the `dev.meta.ai` developer blog, and the model page. All three are creator showcases and prompt galleries with no benchmark results, safety section, or card, so I skipped them. No Muse Image or Video model has ever been catalogued; if Meta publishes a card, it should be picked up.
- **GLM-5.4, MiniMax M4, Kimi K3.1 Pro:** all already catalogued.
- **xAI:** still nothing. Grok 4.8 is rumored for the week of 2026-12-21, with no card yet.
- **Mistral Cyber Program:** still no dedicated program page; it exists only as a paragraph in the Mistral 5 post.
- **Access programs:** no new program documents. Results only re-describe the catalogued October CVP restructure, LSVP, and Gemini Titanium / Fairwind Beacon.
- **Reflection AI gated access:** covered by the existing 2026-12-01 PROPOSALS entry, so not re-filed.

## Task 3: Citation mining

- **Anthropic safeguards post.** It links the December 2026 AI R&D risk update (already catalogued) and "An update on independent evaluators", which I read. That post covers METR's employee-like access and a tiered evaluator-access scheme, but names no model, so I skipped it as governance. It also links "distillation defenses" (not model documentation).
- **Gemini Helium.** The model card led to the model-evaluation PDF, which was added. The safety report cites Gray Swan's IPI Benchmark 2.0; Gray Swan is already in PROPOSALS (2026-09-09).
- **GPT-Live-1.2.** It cites the GPT-Live-1.1 card (catalogued) and the MentalHealthBench paper, a benchmark rather than model documentation.
- **Muse Glimmer 1.5.** It led to the methodology report, which was added.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

`blocked_escalations`, `phase_a_summary.blocked` and `phase_a_summary.not_found` are all empty.

## Task 6: Document updates

- **Top 5:** v1304, v1056, v773, v1170 and v924 are the same versions judged noise in earlier runs.
  - Re-checked today: v1304 is a zero-width-character re-extraction of the Hydrogen safety report.
  - v773 is the HF snippet-template swap.
  - v924 is section headings appearing plus one task table dropping out of extraction, with no result changes.
  - Nothing was annotated from these.
- **Annotated: `anthropic-claude-opus-access-policy` v1661** (rank 20, fetched 2026-12-18), the Cyber Verification Program help page:
  - The Defense Access deadline for phishing-resistant MFA and no long-lived API keys moved from 2026-12-15 to 2027-02-28.
  - Bedrock access now hinges on a data-retention exemption covering CVP instead of EFS, and legacy ZDR is limited to exemptions granted before 2026-12-15.
  - EFS applications are open in the Verification Portal.

## Task 7: Friction

One entry: a **recurrence** of 2026-11-30T06:25:47Z, the stale updated_docs queue. The same five noise versions top it again, while the only substantive change sat at rank 20.

Not friction, just a workaround: Meta's Glimmer 1.5 methodology link 404s at `ai.meta.com/static/`, but the document is served at `research.meta.ai/static/`.

## Task 8: Proposals

Nothing new filed. The stale-queue problem already has a dismissal-path proposal in PROPOSALS.md, and Reflection AI is already filed (2026-12-01).
