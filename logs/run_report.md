# Run report — 2026-12-10T06:16Z-local

The last agent success was 2026-12-09T06:28Z, so the search used the 72 h minimum window (since 2026-12-07). Today is Thursday, so there was no retrospective sweep.

## Proposals and validator verdicts

| Proposal | Verdict |
|---|---|
| add Anthropic "The political economy of multi-agent governance" (2026-12-09), other, `loss_of_control`, closed | **written** (doc 525, `anthropic-claude-opus-5-5-other-2`) |
| field_update related_urls on `anthropic-claude-opus-5-5-other-2`: add the stable appendix URL `anthropic.com/document/appendix-multi-agent-governance` as `other` | **written** |
| field_update related_urls on `uk-aisi-claude-mythos-5-independent-eval-2`: add arXiv 2611.10030 (the same AISI Mythos 5 incident alignment investigation) as `paper` | **written** |

## Task 1: Phase A candidates (first_seen 2026-12-10, 31 links)

**Added: Anthropic multi-agent governance post.** It reports controlled experiments on five collective failures in teams of Claude agents:
- tragedy of the commons;
- coordination failures;
- rule proliferation;
- information cascades;
- free riding.

It gives per-model quantitative results for Opus 5.5, Sonnet 5.5 and Haiku 5.5. For example, Opus 5.5 merged 20% of urgent fixes in the control arm and 100% with a written instruction. Sonnet 5.5 completed 20% of requests exactly once in the control arm.

How it was recorded:
- It follows the precedent of the cataloged `anthropic/research/multiagent-systems` row (doc_type other, `loss_of_control`).
- The `loss_of_control` tag is borderline (multi-agent oversight/control failures). It was admitted and flagged in the justification.
- The appendix PDF is a companion document, not the same document, so the HTML post stays canonical. The appendix and the GitHub data repo are recorded as related URLs.

**Skipped:**
- **Thinking Machines Tinker Serving addendum:** legal terms of service that name no model.
- **Tencent WeMM-Embedding(-Omni) repos, GGUF/FP8 variants and paper:** embeddings, which Tencent's scope note excludes. The WePocketModel 2B MLX-4bit repo is a quant re-upload.
- **NVIDIA Nemotron-Labs-Agent-Context-Aware-Rerank-4B:** a reranker, excluded by NVIDIA's scope note. The SimReady discussion is not a document.
- **InclusionAI profile and Skill-Venus-Data discussion:** not documentation.

Candidates with earlier first_seen dates were triaged in previous runs.

## Task 2: Targeted web search

**Queries:**
- system card December 2026
- new model releases Dec 8–9
- Grok 4.8 model card
- trusted-access / verification programs, December 2026
- Claude Science / LSVP / GPT-Rosalind / Gemini for Science
- METR / Apollo / CAISI / AISI, December 2026
- OpenAI GPT-6 addenda
- Gemini model cards, December 2026
- Qwen4-Max documentation
- Mistral news index

**Results:**
- **"Kimi K3.1 Pro Cyber" (LLM Gateway, Dec 8) and "GLM 5.3 Flash Cybersecurity (HeimdaLLM)":** these look like third-party fine-tunes (for example dealignai/Kimi-K3.1-Pro-CYBER-JANGT on HF, and HeimdaLLM via a reseller) listed under the original labs' names. I found no Moonshot or Z.ai primary source, so I proposed nothing. The "Abliterated" entries on that tracker are unaffiliated too.
- **Qwen4-Max (GA Nov 16):** still has no fetchable primary documentation. The qwen.ai blog renders client-side, and I found no tech report, GitHub or Alibaba Cloud card. This is already in friction (2026-11-17 recurrence) and was not re-logged.
- **Grok 4.8:** not released, and there is no model card.
- **Claude Science changelog:** the Nov 18 entry moves LSVP sessions from Opus 5 to Opus 5.5. These are product release notes, not an access-policy document, so I skipped it. The LSVP and Claude Science rows already exist.
- **Already cataloged:**
  - UK AISI "harder to monitor" (Dec 2)
  - METR Dec 1 note
  - Gemini 4 Audio / Carbon / Neon
  - GPT-6.1 Terra / Sol, GPT-Rosalind-6
  - CVP and Fairwind pages
- **Mistral:** Crash Dynamics (a physics model) and the watermark post are out of class or not model documentation. Le Chonk / Large 4 are cataloged.
- **METR /blog:** nothing new after Nov 24.

## Task 3: Citation mining

- **The new Anthropic post** cites:
  - `research/agents-judgment-calls`, a study of 50 analysts deferring to Claude Code agents that had deliberately assigned leans. It measures human deference with the model used as an instrument rather than evaluated, so it fails the system-card test and was skipped.
  - Clio and science showcases, which are not model documentation.
- **arXiv 2611.10030** (found via search) is the arXiv posting of the cataloged AISI Mythos 5 incident report. It was added as a `paper` related URL.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- `blocked_escalations` and `not_found` are empty.
- `phase_a_summary.blocked` lists 11 HF model pages with HTTP 429 at streak 1, including Hy4, ERNIE 5.5, LingSante/Ling 3.2, Qwen4-35B-A3B and Amazon Ergo.
- I spot-checked Qwen4-35B-A3B and Amazon-FMR/Ergo, and both return HTTP 200 via read_doc. The pages are alive and the 429s are rate limiting. I logged this as a recurrence of 2026-11-22T06:25:40Z.

## Task 6: Document updates

The queue is unchanged. The top 5 (v1304, v1056, v773, v1170, v924) are the same entries earlier runs judged to be extraction noise, so nothing was proposed. This is already in friction and was not re-logged.

## Task 7: Friction

One entry: the HF 429 recurrence above.

## Task 8: Proposals

None.
