# Run report — 2026-11-30T06:18Z-local

Last agent success: 2026-11-29T06:21Z. Search window: the 72 h minimum (since 2026-11-27). Today is a Monday, so the weekly retrospective sweep ran.

## Proposals and validator verdicts

| Proposal | Verdict |
|---|---|
| add: Apollo Research, "Reflections from red-teaming Codex auto-review" (independent_eval, 2026-10-14, model "OpenAI Codex auto-review", openness closed, risk_domains loss_of_control, has_safety_evals true) | **written**: `apollo-research-openai-codex-auto-review-independent-eval` (doc 501, version 1386) |

## Task 1: Phase A candidates (first_seen 2026-11-30)

- **apolloresearch.ai/monitoring/reflections-from-red-teaming-codex-auto-review**: proposed (see above).
  - It covers a September 2026 pilot red-teaming OpenAI's Codex auto-review monitor: attacks inserted into coding-agent transcripts, plus synthetic scenarios.
  - It reports four vulnerability classes. The findings are qualitative, with no numbers.
  - It is the direct sibling of the catalogued Apollo red-team of Anthropic auto mode (2026-07-13).
  - The date (14 Oct 2026) comes from the Apollo research index.
- **Apollo, other pages**: Apollo's research index now lists /governance/ and /monitoring/ paths, so about 20 older pages surfaced at once. All were skipped.
  - **handoff-at-frontier-ai-companies** (2026-11-23): read. It is a governance and policy report on internal deployment, with no named-model evaluation.
  - **what-makes-a-good-monitoring-prompt** (2026-07-23): read. It is prompt-ablation methodology that uses GPT-5.4, Sonnet 4.6 and Gemini 2.5 Flash as tools, so it fails the system-card test.
  - **Remaining pages**: policy positions, RFI responses, threat maps, product pages (Watcher) and governance essays. Skipped by title.
- **Tencent-Yuanbao-Reranker-v1.5 collection**: skipped. It is a reranker, which is auxiliary and excluded by the tencent_hunyuan scope.
- **FiatLux paper (2611.35735)**: skipped. It is a video-relighting research paper.
- **Other new candidates**: HF user profiles (jasongzy, vdayam) and NVIDIA simready dataset discussions. Skipped.
- **tencent/Hy-Embodied-Apexio-1.0** (pending since 2026-11-27): re-fetched, HTTP 200. It still shows "No model card", so it was not proposed. Re-check next run.
- Older carried-over candidates were triaged in earlier runs and not revisited.

## Task 2: Targeted web search

Queries:
- "system card November 29 2026"
- "model card release open weights November 30 2026"
- trusted-access programs for vetted researchers (late Nov 2026)
- METR / AISI / Apollo evaluation reports (Nov 2026)
- Qwen4 model card
- DeepSeek / Moonshot / Zhipu / MiniMax releases around Nov 28
- The local-ai-zone November tracker, which only runs to Nov 19

Results: **nothing new and qualifying.**

- **METR**: the Nov 5 Anthropic reports, the Nov 16 eval-tells note and the Nov 20 Q4 capability update are all catalogued.
- **Other already-catalogued items**: the Daybreak pages, Inkling 2 Mini/Small, DeepSeek-V4-Pro-0813 and MiniMax M3.1 Flash.
- **Qwen 4 Max**: skipped. Multiple sources say there is still no model card, weights or technical report.
- **OpenAI "Broadening access to AI for scientists"** (ChatGPT for Academic Researchers): skipped. The grants give ChatGPT Plus access, which is a paid-tier gate rather than a restricted-access program for a named gated model.
- **Reflection AI trusted access (Laser)**: skipped. Reflection is not allowlisted, as noted yesterday.
- **Cohesity joining the Daybreak Defense Network** (Nov 27): skipped. It is a partner press release, not a primary access-policy document.

## Task 3: Citation mining and weekly retrospective sweep

- **Citation mining**: the only new document is doc 501. It cites the catalogued Apollo/Anthropic auto-mode pilot and Apollo's embedded-evaluations program page, which is not a model evaluation. Nothing new to propose.
- **Retrospective sweep**: the stalest orgs were Palisade (newest 2026-05-07), Poolside (2026-07-13), SaferAI (2026-08-02) and typesafe (no rows at all). Nothing qualifying was found.
  - **Palisade** /research: the only 2026 item is self-replication (2026-05-07), which is already catalogued.
  - **SaferAI** /research: the only 2026 named-model evaluations are the GLM-5.2 report and the DeepMind scheming safety-case review, both catalogued. The rest are workshop, systems-thinking and memo papers.
  - **Poolside** blog: the only post since Laguna S 2.1 (2026-07-21, catalogued) is the Poolside Desktop Assistant (2026-07-28), a product launch.
  - **typesafe**: its only model, Jev (announced 2026-09-15), is a "typed decision model" that returns probabilities over options rather than generating output. Per secondary sources, TypeSafe has published no architecture, weights or technical report. It is not a covered generative or agentic model class and has no primary model document, so it was skipped.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- `blocked_escalations` is empty.
- `phase_a_summary.blocked` had four HF pages returning 429 with streak 1: tencent/Hy4-flash, baidu/ERNIE-5.5-Flash-Base, baidu/ERNIE-Image and tencent/Hy4.
- All four re-fetched with read_doc.py at HTTP 200 with full content. They are alive, and the 429 was transient rate limiting.
- `not_found` is empty.

## Task 6: Document updates

There are no new versions today. All 20 queue entries were judged noise in earlier runs, including the top 5 (v1304, v1056, v773, v1170, v924) and the four Mistral redesign versions judged yesterday. None were re-read and no annotations were proposed.

## Task 7: Friction logged

- `recurrence` (of 2026-11-29T06:20:32Z): the update queue is entirely already-judged noise.

## Task 8: Proposals

None filed. The stale-queue problem is already covered by the 2026-10-28 PROPOSALS entry (a dismissal path).
