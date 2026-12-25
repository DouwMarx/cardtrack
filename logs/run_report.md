# Run report — 2026-12-25T06:18Z-local

The last agent success was 2026-12-24T06:31Z, so the search used the 72 h minimum window (since 2026-12-22). Today is Friday (UTC), so there was no retrospective sweep.

Two adds were proposed and both were **written**. No field updates, status changes or annotations were made.

## Proposals and validator verdicts

| Action | Target | Verdict |
|---|---|---|
| add | NVIDIA, NVIDIA-Nemotron-Labs-Dory2.0-4B model card (HF BF16 repo, 2026-12-22) | **written**: `nvidia-nvidia-nemotron-labs-dory2-0-4b-model-card` (doc 589, v1823) |
| add | Upstage, "Inside Solar Mini 4.5: Hybrid Attention for Efficient Long-Context Inference" (2026-12-08) | **written**: `upstage-solar-mini-4-5-model-card` (doc 590, v1824) |

**Notes on the adds:**
- **Dory2.0-4B**
  - **Why it's distinct:** it succeeds the catalogued Dory1.0 with a new architecture (GDP/attention hybrid, adaptive-delta loop update, loop conditioning, depth distillation), so it is not a checkpoint of Dory1.0.
  - **Notability:** NVIDIA Research has its own Dory2.0 page, recorded as the `announcement`.
  - **Cataloguing:** the NVFP4 and GGUF repos are format variants, folded in as `weights`. The BF16 repo is canonical, following the Dory1.0 row.
  - **Openness:** `open_weight_permissive` (OpenMDW-1.1).
  - **Safety:** no safety evals, no risk tags.
  - **How it was missed:** the three Dory2.0 repos were Phase A candidates first seen Dec 23, but no earlier run proposed them.
- **Solar Mini 4.5**
  - **Content:** a 34B-total, 3B-active MoE agent model. API-only, so openness is `closed`.
  - **Cataloguing:** the Dec 8 technical post carries the architecture and a 26-benchmark table, so it is canonical. The Dec 3 launch post is the `announcement`, which keeps the release to one row.
  - **Safety:** `has_safety_evals: false` and no risk tags. The post reports CyberGym and SEC Bench Pro scores, but only as capability results, not as a risk assessment. A human might decide those warrant a `cyber` tag.
  - **How it was missed:** Upstage is an overlay publisher with `index_urls: []`, so only web search could find it, 22 days late.

## Task 1: Phase A candidates (11 first seen 2026-12-25)

Older entries, first seen Dec 11–24, were triaged in earlier runs. The exception is the Dec 23 Dory2.0 repos, which I picked up today through web search (see above).

- **Ling 3.3 collection (`inclusionAI`):** the collection exists but has no items yet, so there was nothing to read. I'll check again next run.
- **Skipped:**
  - HF user profiles: YuchiWang, kazukifujii, carmelog, Wangyuane.
  - Papers: CADFlow benchmark, async-RL paper.
  - NVIDIA PhysicsNeMo collection: physics surrogate models, out of scope.
  - Uni-Merge Qwen3.5 0.8B merges: tiny merge artifacts, out of scope.
  - AReaL-1.5B-Preview-Stage-1: an old repo re-surfaced by an update.

## Task 2: Targeted web search

- **New and proposed:** Dory2.0-4B and Solar Mini 4.5.
- **Already catalogued:**
  - GPT-Ada (addendum and access policy) and GPT-6.2 Cyber.
  - Opus 5.6 / Sonnet 5.6.
  - Kimi K3.2 Flash, GLM-5.4, Hy4.1 flash.
  - Gemini Titanium (system card and access policy), the Fairwind Program, CVP and Daybreak.
  - Amazon Ergo (model card and system card), plus the METR and SecureBio Ergo evals.
- **Skipped earlier:** Apollo's Dec 9 "Scheming Assessments" post (judged in the 12-17 run: it names no evaluated model).
- **Still pending:**
  - xAI Grok 4.8: no model ID or card.
  - Amazon's Ergo Frontier Model Safety Report: still "forthcoming".
  - LSVP: no expansion or dedicated program page found.
- **Out of scope or not allowlisted:**
  - Mistral Voxtral 3.1: auxiliary STT/TTS.
  - EverWorld-Omni, TRELLIS.2 Turbo, MOBIUS-1, Zyphra ZONOS3 and other tracker items: publishers not allowlisted, or auxiliary models.
  - Reflection AI's trusted-access program: Reflection is not allowlisted. This is already proposed in PROPOSALS.md (2026-12-01).
- **Silent-org check:** I couldn't compute newest-entry dates per publisher with the allowed tools. Instead I spot-checked the small publishers: Apollo, Upstage, Poolside, Cursor, Palisade, FAR.AI and Transluce. That check found Solar Mini 4.5. Cursor is now branded Grok Build, with no new model card found.

## Task 3: Citation mining

- **METR Dec 11 agents-vs-adversaries note:**
  - It cites CVP, Daybreak and the METR HF-incident post, all already catalogued.
  - It also cites METR's Sep 27 "basic blocking action monitor" note. That note is about METR's own eval-safety tooling with no named-model evaluation, so I skipped it.
  - It cites a Dwarkesh Patel post and Calif. Neither publisher is allowlisted.
- **Dory2.0 and Solar Mini 4.5:**
  - Dory2.0 cites the "One Model to Loop Them All" recipe (a paper, not a card).
  - Solar Mini 4.5 cites the SDA kernel paper (Kim et al.).
  - Neither cites a new card or third-party eval.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- **Escalations, streak 5:** Hy4-flash, ERNIE-5.5-Flash-Base and ERNIE-Image are all **alive**. read_doc got HTTP 200 with full model cards.
- **Hy4, streak 1:** also alive (HTTP 200).
- **No status changes:** this is HF rate-limiting against Phase A.
- **`not_found`:** empty.

## Task 6: Document updates

- **Ranks 1–5 (v1304, v1056, v773, v1170, v924):** the same already-judged noise versions, skipped.
- **v1814 (`anthropic-claude-fable-5-1-access-policy`, fetched today):** this is the only fresh version, but it sits at rank 11, outside the top-5 window, so it is left for a later run. This is the subject of the 2026-10-28 proposal.

## Task 7: Friction

Three entries:
- **2026-12-25T06:27:31Z (`index_gap`):** Upstage Solar Mini 4.5 missed because the overlay entry has no index_urls.
- **2026-12-25T06:27:45Z (`recurrence` of 2026-12-24T06:29:56Z):** HF 429 escalations, all alive.
- **2026-12-25T06:27:46Z (`recurrence` of 2026-12-24T06:29:57Z):** stale noise versions hold the updated_docs top 5. A fresh version is stuck at rank 11.

## Task 8: Proposals

None filed. Both root causes are already in PROPOSALS.md, and today's misses add evidence to them:
- **2026-10-03:** overlay publishers get no index_urls.
- **2026-10-28:** the agent cannot dismiss noise versions.
