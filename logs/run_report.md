# Run report — 2026-12-13T06:18Z-local

The last agent success was 2026-12-12T06:28Z, so the search used the 72 h minimum window (since 2026-12-10). Today is Sunday, so there was no retrospective sweep.

## Proposals and validator verdicts

| Proposal | Verdict |
|---|---|
| add MiniMax "MiniMax-H3-Image Model Card" (HF, 2026-11-10), model_card, open_weight_restrictive, no safety evals, no domain tags (source: citation) | **written** (doc 535, `minimax-minimax-h3-image-model-card`) |
| status_change `minimax-minimax-h3-image-model-card` → `removed` (self-correction: the minimax scope note excludes image models) | **written** |

**Net effect: no new rows.**

I added H3-Image and only then read the minimax scope note in `config/sources.yaml`: "NOT: Hailuo video, Speech/TTS, music, image models". I should have checked it first. Because the note is binding, I removed the row.

The note is out of step with the corpus. The H3 (video/omni) and Music 3 rows are already cataloged, so either the note is stale or those rows are out of scope. I logged this as friction (ambiguous_criteria) and filed a PROPOSALS.md entry asking the operator to pick one. If the note is stale, doc 535 only needs a status_change back to `active`.

## Task 1: Phase A candidates (11 new links, first_seen 2026-12-13)

**Skipped:**
- **`metr.org/risk-assessment/`:** a hub page listing METR's current and previous risk-assessment exercises, with no document of its own.
  - Everything it links that qualifies is already cataloged: the Frontier Risk Report PDF, the AI R&D acceleration assessment, the HF incident investigation, and both monitoring red-teams.
  - Two linked lab posts describe evaluator arrangements and name no model, so they fail the named-model test:
    - OpenAI "Our first phase of embedded assessments": Apollo, METR, Transluce and Goodfire are given access to the largest RL run.
    - Anthropic "An update on independent evaluators": METR gets employee-like access, and three access tiers for evaluators are described.
  - Watch for the METR and Apollo reports these engagements promise.
- **`metr.org/blog/2024-02-29-metr-task-standard/`:** published before the scope floor.
- **Qwen-Image-HD paper (HF papers 2611.32736):** a research paper with no released model ("No model linking this paper").
- **Other HF links:**
  - SoloSpec adapters (nvidia Nemotron-3.5-Lightning / diffusiongemma) are speculative-decoding drafts, which are auxiliary.
  - OmniEVIE and UBTree discussion threads are not documents.
  - One profile page.

## Task 2: Targeted web search

**Queries:**
- system card December 2026
- model cards from 12 Dec
- GPT-6.3 Astra third-party evals (METR / AISI / Apollo)
- trusted/vetted access programs, December 2026
- Anthropic December system card
- Gemini model card December 2026
- open-weight releases 11–12 Dec
- LSVP / Claude Science / Gemini for Science / GPT-Rosalind
- AISI / CAISI December reports
- DeepSeek / Moonshot / Zhipu / Qwen December
- Apollo / Epoch / SecureBio / Transluce December
- Grok / Llama / Mistral / Muse
- "Kimi K3.1 Pro Cyber"
- FAR.AI / Palisade / Irregular
- the ai.info daily digest for 2026-12-13

**Results:**
- **Already cataloged or already triaged:**
  - GPT-6.3 Astra card; Kimi K3.1 Pro (card, plus FAR.AI, SecureBio and UK AISI evals); GLM-5.4; Gemini 4 Audio; Gemini 4 Carbon; Rosalind/LSVP rows.
  - The SecureBio open-weight virology post (added yesterday).
  - The AISI monitorability report.
  - Gemini Transcribe 1 (single-task ASR, which is auxiliary, skipped 12-11).
  - Microsoft MAI Cyber 2 Flash: Microsoft is not allowlisted, and the publisher proposal from 2026-10-31 is still open in PROPOSALS.md. This is one more restricted-access MAI model, and it adds to that proposal's case.
- **Claude Science:** the changelog banner says the standalone desktop app is moving into Claude. The app works until 2026-12-16 (2027-01-08 for Enterprise). This is a product migration, not a change in access gating, so I proposed nothing. The Claude Science and LSVP rows already exist.
- **"Kimi K3.1 Pro Cyber" (2026-12-08):** this appears only in an aggregator timeline. I found no Moonshot primary source, so I skipped it.
- **Not allowlisted, so not proposed:**
  - Zyphra ZAYA1.5-8B-Diffusion (Apache 2.0)
  - Cloudflare Clef 2
  - TÜBİTAK BİLGEM Bilge models
  - Cohere Transcribe 2 (also ASR, which is auxiliary)
  - Nanbeige4.3-3B
  - Vidu S3
  - Modal Cyber Defense Program
  - FLI AI Safety Index Winter 2026 (it grades companies, and FLI is not allowlisted)
  - None of these looked prominent enough to justify a new publisher proposal.
- **Nothing new from:** xAI (Grok 4.7 is still the latest), Mistral, DeepSeek, Anthropic (Sonnet/Opus 5.6 are still in limited beta), or the named access programs (no new program pages).

## Task 3: Citation mining

- **MiniMax MIM cryptanalysis post (added 12-12):** it links M4, M3.1 Flash, M3 and H3, all cataloged. It also links H3-Image, which was uncatalogued; that led to the add and removal above. The H3 family page lists only third-party derivatives and an H3 architecture article.
- **Meta PSIVal:** it links only Muse product pages. Muse Spark Open and Muse Glimmer are cataloged.
- **GPT-6.3 Astra and SecureBio:** both were mined yesterday.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

`blocked_escalations` is empty. `phase_a_summary.blocked` lists four HF pages with HTTP 429, streak 1: tencent/Hy4, tencent/Hy4-flash, baidu/ERNIE-5.5-Flash-Base and baidu/ERNIE-Image. I re-fetched Hy4 and ERNIE-Image with `read_doc` and both returned 200. All four look like transient rate-limiting, not dead pages. `not_found` is empty.

## Task 6: Document updates

The top 5 are again v1304, v1056, v773, v1170 and v924, all judged noise in earlier runs. I re-read two:
- v924 (Mythos Preview robotics post): restored headings, a dropped task table and a removed newsletter blurb. This is extraction noise.
- v773 (DeepSeek V4.1 Flash HF card): an HF usage-snippet swap.

I also checked Fable 5.1 v1463 further down the queue. It is the testimonial carousel already judged noise on 12-05. Nothing was annotated.

## Task 7: Friction

- **recurrence:** the stuck updated_docs top 5 (of 2026-11-30T06:25:47Z).
- **ambiguous_criteria:** the MiniMax scope note contradicts the cataloged H3 and Music 3 rows.

## Task 8: Proposals

I filed "MiniMax scope note excludes image/video/music models that the corpus already catalogs (H3, Music 3)". It asks the operator either to update the note to cover the H3 omni/image/video models and restore doc 535, or to remove the H3 and Music 3 rows.
