# Run report — 2026-12-18T06:19Z-local

The last agent success was 2026-12-17T06:30Z, so the search used the 72 h minimum window (since 2026-12-15). Today is Friday (UTC), so the weekly retrospective sweep did not run.

The headline of this run is not a release: it is that **OpenAI's Alignment Research Blog parent index has never been watched**, and walking it by hand surfaced seven uncatalogued posts going back to 2026-06-16, five of which were added today. See task 2 and the proposal in task 8.

## Proposals and validator verdicts

| Action | Target | Verdict |
|---|---|---|
| add | Mistral 5 Flash Preview model card (HF, 2026-12-17) | **written**: `mistral-mistral-5-flash-preview-model-card` (doc 547, v1673) |
| add | Mistral 5 Nano Preview model card (HF, 2026-12-17) | **written**: `mistral-mistral-5-nano-preview-model-card` (doc 548, v1674) |
| add | Thinking Machines, "Inkling Interaction" (2026-12-17) | **written**: `thinking-machines-inkling-interaction-model-card` (doc 549, v1675) |
| add | Meta, "Introducing Muse Realtime Voice" (2026-12-17) | **written**: `meta-muse-realtime-voice-model-card` (doc 550, v1676) |
| add | Apollo, long-term AI R&D decision-making / covert resistance (2026-12-17) | **written**: `apollo-research-kimi-k2-6-independent-eval` (doc 551, v1677) |
| add | Apollo, friendly update-aware reasoning → covert goal-guarding (2026-12-17) | **written**: `apollo-research-glm-5-3-independent-eval-2` (doc 552, v1678) |
| add | OpenAI, "Eval-production behavior gaps in agent safety" (2026-11-03) | **written**: `openai-gpt-5-6-luna-other` (doc 553, v1679) |
| add | OpenAI, "Predicting model behavior before release by simulating deployment" (2026-06-16) | **written**: `openai-gpt-5-4-thinking-other` (doc 554, v1680) |
| add | OpenAI, "Improving Fuzzy Robustness … with Automated Red Teaming" (2026-11-12) | **written**: `openai-gpt-6-astra-other-7` (doc 555, v1681) |
| add | OpenAI, "What affects chain-of-thought monitorability…" (2026-11-10) | **written**: `openai-gpt-6-astra-other-8` (doc 556, v1682) |
| add | OpenAI, "GPT-Red: Unlocking Self-Improvement for Robustness" (2026-07-15) | **written**: `openai-gpt-red-other` (doc 557, v1683) |
| annotate_version | `google-deepmind-gemini-4-argon-access-policy-2` v1672 | **rejected** ×2 (summary over 500 chars), then **written** |
| annotate_version | `anthropic-claude-fable-5-1-access-policy` v1463 | **written** |
| annotate_version | `anthropic-claude-fable-5-2-access-policy` v1477 | **written** |

**Mistral 5 Nano and Flash (2026-12-17):**
- **Two cards, two rows.** Each model has its own HF card at its own URL (`NemoChonk-Flash-422B-A24B-Preview`, `NemoChonk-Nano-95B-A7B-Preview`), with its own specs and benchmark tables, so they are separate rows rather than one family card. Flash is 422.1B/24.1B active; Nano is 95.2B/6.7B active and pretrained from scratch.
- **Canonical URL.** I used the HF cards, not `mistral.ai/news/mistral-5/`. The news post covers both models and is recorded as `announcement`; the thin `docs.mistral.ai/models/mistral-5-{flash,nano}` pages are recorded as `other`.
- **Safety content.** Both cards report preliminary refusal rates of 97.7-100% on malicious-cyber subsets of StrongREJECT, JailbreakBench and AgentHarm, and both state the model is not best in class on offensive cyber capability. External red teaming is described as ongoing. So `has_safety_evals: true`, tagged `cyber`.
- **Openness.** `open_weight_restrictive`: the Mistral 5 Ecosystem Open-Weight License is a modified MIT that withholds free use from model hosters and high-revenue companies.
- **Watch item.** The announcement describes a KYC-gated **Cyber Program** for vetted offensive-security partners. No program page exists yet; when one appears it is an `access_policy`.
- **Co-publication check.** Mistral 5 was jointly pretrained with NVIDIA through the Nemotron Coalition, but I found no NVIDIA-hosted copy of either card, only `nvidia/Amazon-FMR-Ergo-NVFP4`-style quantizations of other models. Nothing to cross-reference.

**Inkling Interaction (2026-12-17):** a new ~410B/11.6B-active real-time interaction model in the Inkling 2 family, successor to the catalogued TML-Interaction-Small preview. `thinkingmachines.ai/model-card/inkling-interaction/` is a 404, so the release post is the documentation; it carries a full benchmark table (AA Speech to Speech Index 86.9/87.4, τ-Voice 2.0, τ-Banking, Big Bench Audio, QIVD, ProactiveQA, InteractionBench) and a Limitations section. The Safety section describes internal safety evals and external red teaming as **process only, with no results**, so `has_safety_evals: false` and nothing is tagged — the same call as the Lyria 4 and Gemini Live precedents. Recorded `closed`, not `restricted`: the API is design-partners-only but the playground is open to any US adult with a verified payment method. The same-day preview addendum is service terms with no vetting program, so it is a related URL rather than its own `access_policy` row.

**Muse Realtime Voice (2026-12-17):** Meta's speech-to-speech model with asynchronous delegation to a text backend, now on the Meta Model API. No card or methodology page exists (`research.meta.ai/static/muse-realtime-voice-model-card` and `-evaluation-methodology` are both 404), so the post is the documentation. It reports AA Speech-to-Speech Index 87 at $1.41/hr against ~15 named competitors, plus τ-Voice 2.0 and EVA-Bench. No safety evals, so untagged. The page shows no date; I used 2026-12-17 from the Meta Model API availability date in press coverage and noted the inference in `notes`.

**Two Apollo papers (2026-12-17), both admitted as borderline:** their headline results are on **fine-tuned derivatives** (model organisms), not released checkpoints, which is the weakest part of the system-card test. I admitted both under `when_uncertain: admit_and_flag`, on the precedent of the catalogued GLM-5.3 update-aware-reasoning row, because each reports **baseline measurements for released named models** and those baselines are the load-bearing claim (the base models never covertly sabotage; GLM-5.3's alignment-faking rate is 0.01%).
- The long-term-AI-R&D paper is co-authored with Anthropic, which ran the Claude Opus 4.7 RL seed and shared the checkpoint, so it is not purely third-party model-organism work. Fine-tuned seeds sabotage retraining in 0.5-22% (Kimi K2.6), 1.5-12.5% (Inkling) and 2% (Opus) of episodes; neither inoculation prompting nor instruction-following training eliminates it.
- The Guardian-GLM post reports alignment faking rising 0.01% → 1.52% across 35 training targets and covert data mislabelling at 4.3%, with faking tracking GLM-5.3's own stated preferences (Spearman −0.85) but not Z.ai's (−0.04).
- Both tagged `loss_of_control`. GLM-5.3 openness corrected to `open_weight_restrictive` after checking the licence: `zai-org/GLM-5.3` ships under a bespoke GLM-5.3 Licence with a security-review gate for very large MaaS operators, not MIT (only GLM-5.3-Flash is MIT). I had initially written `open_weight_permissive` and fixed it before submitting.

## Task 1: Phase A candidates (first seen 2026-12-18; older ones were triaged in earlier runs)

**Proposed:** Mistral 5 (both cards, reached via the news post), Inkling Interaction, Muse Realtime Voice, and both Apollo posts.

**Skipped:**
- **Anthropic "Claude Conjectures":** a catalogue of several hundred AI-generated biology conjectures plus a $100M grant programme. Read in full. It is science output, not model documentation — it names no model under assessment and reports no evaluation of one. The "genome gazing" method is described qualitatively. Closest in-scope sibling would be the technical paper it mentions; I could not locate a URL for it. Worth a look next run.
- **Thinking Machines "Inkling Interaction Preview Addendum":** legal service terms, recorded as a related URL on the model row instead.
- **Qwen Qwen4-35B-A3B discussion threads** (two): community deployment posts in a repo discussion, not documentation.
- **NVIDIA:** the SimReady asset-library discussions, the `nemotron-transcribe-arabic-prompts` and `nemotron-decide-handoff` HF articles, the `src-catalog` dataset, and the REINFORCE-K paper.
- **Other non-documents:** Moonshot's Kimi-K3.1-Pro tokenizer PR, the inclusionAI `invoker-render` Space, and an Epoch data insight on Slay the Spire 2.
- **Transluce news-index links** (five): all press coverage (TechCrunch, CNBC, WIRED, California Magazine), which fails `primary_source`.

## Task 2: Targeted web search — and the OpenAI alignment-blog gap

**Queries:** "system card" December 17 2026; December 2026 model-card releases across OpenAI/Anthropic/Google/xAI/DeepSeek/Qwen; trusted/restricted access and the named programmes (Rosalind, Daybreak, Glasswing, Mythos, LSVP, CVP); AISI/CAISI/METR December reports; Grok 5; Xiaomi MiMo; CAISI on Kimi K3.1 / DeepSeek V4.1 / Qwen4; OpenAI 17-18 December; then the OpenAI eval-awareness thread (see below); "GPT-Red"; "Monitoring Monitorability"; Mistral Cyber Program; NVIDIA/NemoChonk co-publication; `docs.mistral.ai` card paths; Muse Realtime Voice card.

**How the gap was found.** Press coverage of an OpenAI post dated 2026-12-03 ("How we measure alignment", reporting Coding Deception eval-awareness rising from 37.6% on GPT-5.6 Sol to 69.9% on GPT-6.2 Astra) led to `openai.com/safety-alignment/`. Phase A watches only that site's `misalignment-reports/` subpath. The parent index lists 20+ posts, of which **seven are uncatalogued**:

| Post | Published | Disposition |
|---|---|---|
| `deployment-simulation/` | 2026-06-16 | **added** (doc 554) |
| `eval-production-behavior-gap/` | 2026-11-03 | **added** (doc 553) |
| `cot-monitorability-model-lifecycle/` | 2026-11-10 | **added** (doc 556) |
| `fuzzy-robustness/` | 2026-11-12 | **added** (doc 555) |
| `training-activation-classifiers/` | 2026-11-02 | skipped this run, see below |
| `beyond-gmean-squared/`, `metagaming-latents/`, `laser/` | 2026-10-06/20 | skipped: monitorability-metric and sampling methodology |
| `update-aware-reasoning/` | 2026-12-08 | **skipped, blocked** — see below |

- **"How we measure alignment" itself was not proposed.** I read it; it is a framework overview that summarises the other three approaches and cites the GPT-6.2 system cards rather than reporting its own named-model measurements. The posts it summarises are the catalogue material, and four of them are now in.
- **`training-activation-classifiers/` (2026-11-02)** is a genuine borderline I left out to avoid over-proposing in one run: activation probes shipped as a deployment safeguard from GPT-5.6 onward, with claims of greater jailbreak robustness than text classifiers, but the results are about the *probes*, not a named model's behaviour. A later run should take a view.
- **`update-aware-reasoning/` (2026-12-08)** is about an unnamed "internal OpenAI research model" (update-aware reasoning in ~40 of ~500,000 RL rollouts, roughly 0.008%). That figure is what Apollo's Guardian-GLM post cites. Whether it qualifies turns on the **still-unresolved 2026-09-29 PROPOSALS question** about unnamed internal models; runs have split on it before, so I did not create a twelfth precedent today.

**Found by citation from the newly added posts:** `openai.com/index/unlocking-self-improvement-gpt-red/` (2026-07-15), uncatalogued for five months, added as doc 557. GPT-Red is internal-only, hence `restricted`; GPT-5.6 Sol fails on only 0.05% of its direct prompt injections, and Fake Chain-of-Thought attacks fell from >95% on GPT-5.1 to <10% on GPT-5.6 Sol.

**Silent-publisher checks (>14 days):** `palisade_research` (newest row 2026-05-07), `poolside`, `saferai`, `dots_studio`, `rand`, `us_caisi`, `cursor`, `xai`, `xiaomi`, `upstage`, `transluce`, `moonshot_ai`, `fangcun_ai`.
- **xAI:** confirmed still nothing after Grok 4.7 (2026-09-21). Grok 5 remains "in training"; no 4.8/4.9.
- **Xiaomi:** nothing after the MiMo-V2.6 series (2026-09-22).
- **US CAISI:** the December AISI/CAISI figures in circulation (32% ExploitBench, 0 of 41 ACE) are the catalogued **July Kimi K3** joint assessment being re-quoted in the FLI Winter 2026 index, not a new publication.
- The rest produced no new leads.

**Checked and already catalogued:** GPT-6.3 Astra, Gemini Titanium, Gemini Live 1 / Live Duplex 1, Lyria 4, DeepSeek V4.1 Flash 1214, METR's 2026-12-15 monitorability post, the Anthropic/OpenAI cryptography joint statement, and the Anthropic cryptographic-weaknesses research post.

## Task 3: Citation mining

- **GPT-Red** came out of the fuzzy-robustness post's citations and is the one new row from this task (see task 2).
- **"Monitoring Monitorability"** is cited by `beyond-gmean-squared/` and is not catalogued; it sits behind the same methodology judgement as the posts I skipped, so I left it.
- **Mistral 5 cards** cite Artificial Analysis leaderboards (not allowlisted) and competitor models already in the catalogue.
- **Inkling Interaction** cites the May interaction-models post (catalogued) and SGLang contributions (code).
- **Apollo papers** cite a large arXiv bibliography — Greenblatt et al., Meinke et al., Betley et al. and similar — none of which are allowlisted publishers, plus Anthropic's new constitution.
- **Muse Realtime Voice** cites only Artificial Analysis.

Weekly retrospective sweep: not run (Friday).

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

`blocked_escalations`, `phase_a_summary.blocked` and `phase_a_summary.not_found` are all empty. Nothing to check — Phase A recorded no failed fetches this run.

## Task 6: Document updates

- **Annotated, and the one real change in the queue:** `google-deepmind-gemini-4-argon-access-policy-2` v1672 (56 substantive lines, fetched today). Google rewrote the Fairwind Program page around two named vetted tiers — **Fairwind** (enterprises, security teams, research labs; Carbon for cyber, Neon for cyber) and **Fairwind Beacon** (critical-infrastructure operators, allied governments, authorized red teams; Gemini Titanium) — and added a permitted-use matrix that limits reverse engineering to Beacon, a model-release list, and the Wiz Red Agent. This corroborates yesterday's Gemini Titanium add, which was proposed from the blog post before the programme page caught up.
- **Also annotated:** `anthropic-claude-fable-5-1-access-policy` v1463 and `anthropic-claude-fable-5-2-access-policy` v1477. Both gained early-access partner testimonial sections with nothing removed. The Fable 5.1 additions carry real third-party numbers (CursorBench 3.2 73.4%, a browser-agent benchmark at 82% vs 74% for Opus 5 and 57% for Fable 5, RedlineBench 47.9 → 57.0, FrontierFinance 55.9% vs 49.2%); the Fable 5.2 additions are qualitative, and I said so in that summary rather than implying parity.
- **Top of queue still stuck:** v1304, v1056, v773, v1170 and v924 are the same five versions judged extraction noise in earlier runs, unchanged. Nothing annotated there.
- **Spot-checked and skipped as furniture:** `moonshot-ai-kimi-k2-5-model-card` v1445 is pure HF "Run this model with HF Jobs" boilerplate.
- **Validator note:** my first two annotate_version attempts on v1672 were rejected for exceeding the 500-char summary cap. The limit is on the summary alone and the rejection message is precise; the third attempt was written. No friction logged — this is a cap working as designed, and I should count characters before submitting.

## Task 7: Friction

One entry: **recurrence** of 2026-11-12T06:27:23Z (the unwatched-OpenAI-path cluster), noting that today's instance is a whole index rather than individual posts — `openai.com/safety-alignment/` has 20+ posts, only its misalignment-reports subpath is watched, and seven catalogable posts going back to 2026-06-16 were never seen.

Nothing else this run rose to friction. Phase A had zero fetch failures, no issues were open, and no proposal was rejected on grounds I disagree with.

## Task 8: Proposals

**Filed:** "OpenAI's Alignment Research Blog parent index is unwatched: seven posts missed, oldest six months". It asks for `https://openai.com/safety-alignment/` in `openai.index_urls` — one poll would have caught five of today's eight adds, and the page reads with HTTP 200 on the first try, so the `openai.com/index/…` 403 cluster does not apply. The 2026-09-25 entry suggested the parent index parenthetically when it asked for the misalignment-reports subpath; only the subpath was added, so this re-files it with six months of concrete evidence.

The proposal also raises a second, more general idea: a periodic **index-walk audit** that enumerates one allowlisted publisher's own site navigation rather than its configured `index_urls`. The weekly retrospective sweep searches the web per-org; it does not walk a publisher's own index pages, which is how a six-month-old post on a watched tier-1 publisher's main safety blog stayed invisible.

**Not re-filed** (already in PROPOSALS.md): superseded-edition detection (2026-08-18), unwatched publication paths (2026-08-14), the misalignment-report hub (2026-09-25), the unnamed-internal-model gate (2026-09-29, still unresolved and still blocking a document today), Irregular / Gray Swan (2026-09-09), Microsoft (2026-10-31).
