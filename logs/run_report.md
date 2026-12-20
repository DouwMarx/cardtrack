# Run report — 2026-12-20T06:19Z-local

The last agent success was 2026-12-19T06:30Z, so the search used the 72 h minimum window (since 2026-12-17). Today is Sunday (UTC), so the weekly retrospective sweep did not run.

Quiet day. One add: **NVIDIA Nemotron-Labs Dory1.0-4B**, a looped LLM. It was released on 2026-10-16 but surfaced only now through a new HF collection link.

## Proposals and validator verdicts

| Action | Target | Verdict |
|---|---|---|
| add | NVIDIA, NVIDIA-Nemotron-Labs-Dory1.0-4B model card (HF, card date 2026-10-16) | **written**: `nvidia-nvidia-nemotron-labs-dory1-0-4b-model-card` (doc 566, v1722) |

**Dory1.0-4B:**
- **What it is.** A 4B looped (latent-recurrent) normalized-GPT general-purpose LLM in the Nemotron Labs line, so it is in NVIDIA's scope.
- **Notability.** Established outside the repo by NVIDIA authors' arXiv paper 2611.03998 (recorded as `paper`) and by independent press coverage.
- **One row for the family.** The BF16 card is the reference card. The MXFP8, NVFP4 and GGUF repos are quantizations of it and were not proposed separately.
- **Safety content.** Only boilerplate ethics text, subcard links, and training-data demographic-skew statistics, so `has_safety_evals: false` and no tags.
- **Openness.** `open_weight_permissive` (OpenMDW-1.1), following the Cascade-3 row.

## Task 1: Phase A candidates (only the 3 first seen 2026-12-20; older ones were triaged in earlier runs)

- **`hf.co/collections/nvidia/nemotron-labs-dory`:** proposed (see above). The collection page itself is a one-line stub; the repos were listed through the HF collections API.
- **`tencent/Qwen4-35B-A3B-DSpine2-b8` discussion #2** (MLX port): a community thread, not documentation. The checkpoint was already skipped yesterday.
- **NVIDIA Cascade-3 Studio HF Space:** a demo app for the already-catalogued Cascade-3 card (doc 564).

## Task 2: Targeted web search

**Queries:**
- "system card" December 2026, and model card / system card releases December 18–20.
- The ai-tldr.dev December release archive.
- Trusted/restricted access programs, December 2026.
- GPT-Rosalind / Daybreak / Glasswing / LSVP / Claude Science.
- Grok 4.8 model card.
- AISI / CAISI / METR / Apollo reports.
- Silent-org spot checks: Xiaomi MiMo, StepFun, poolside, Thinking Machines.
- NVIDIA Dory.

**Findings:**
- **Recent releases are all catalogued.** The archive lists, for Dec 17–19: Muse Glimmer 1.5, Gemini Helium, GPT-Live-1.2, Mistral 5 Flash/Nano previews, Gemini Live / Live Duplex 1 and Gemini Titanium. Nothing is listed for Dec 20.
- **Anthropic "December 2026 Alignment Risk Update" PDF** (`assets.claude.com/3199356b….pdf`): the canonical URL of the existing row `anthropic-anthropic-model-7-internal-other` already redirects to this PDF, which has the same title and date (2026-12-10). No action is needed, since the stable publisher URL is preferred.
- **xAI:** still no Grok 4.8 card. As of 2026-12-18, SpaceXAI's developer documentation still lists Grok 4.7 as the newest text model.
- **Access programs:** nothing new. The only "LSVP opens to labs" hit is the September launch coverage.
- **Silent-org checks:** Xiaomi's latest is still MiMo-V2.6 (September). StepFun Step 5, Inkling 2 Mini Base and poolside Laguna are all catalogued.
- **FLI AI Safety Index Winter 2026:** surfaced in search, but FLI is not on the allowlist. It is a company-practices rating, not a model eval, so it was not filed.

## Task 3: Citation mining

- **Dory card:** it points to the NVIDIA-Nemotron-3.5-Lightning-30B-A3B card for data details; that card is already catalogued. The arXiv paper is recorded as a related URL on the Dory row.
- **Dec 18–19 adds:** these were mined in yesterday's run, and nothing new came up today.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

`blocked_escalations`, `phase_a_summary.blocked` and `phase_a_summary.not_found` are all empty.

## Task 6: Document updates

- **Top 5 (v1304, v1056, v773, v1170, v924):** the same versions judged noise in earlier runs. Today I re-checked the two that yesterday's run did not:
  - v1170 (DeepSeek-V4.1-Flash-1017 card) is the HF code-snippet template swap plus download counters and leaderboard widget rows.
  - v1056 (Fangcun eval PDF) is a table-of-contents page renumbering plus scrambled chart-label extraction.
- **Result:** nothing was annotated.

## Task 7: Friction

One entry (ts 2026-12-20T06:26:49Z): a **recurrence** of 2026-11-30T06:25:47Z, the stale updated_docs queue led by the same five noise versions.

Workaround, not friction: the HF collection HTML page was a stub, but `read_doc.py --raw` on `huggingface.co/api/collections/<org>/<slug>` lists the repo ids.

## Task 8: Proposals

Nothing new filed. The stale-queue dismissal path is already in PROPOSALS.md.
