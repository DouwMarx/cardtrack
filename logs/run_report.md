# Run report — 2026-12-28T06:17Z-local

The last agent success was 2026-12-27T06:29Z, so the search used the 72 h minimum window (since 2026-12-25). Today is Monday (UTC), so the weekly retrospective sweep ran.

15 adds were submitted and all 15 were **written**. There were no field updates, status changes or annotations. Five friction entries and one proposal were filed.

The main finding is an index gap. Most adds came from two publication paths Phase A does not watch:
- OpenAI's Alignment Research Blog and misalignment-report hub (`openai.com/safety-alignment/`), with 9 adds.
- Anthropic's new `alignment.anthropic.com/reports/` series, with 3 adds.

## Proposals and validator verdicts

| # | Action | Document | Verdict / slug |
|---|---|---|---|
| 1 | add | Google DeepMind, *Dedicated cryptanalysis safeguards for Gemini* (2026-12-27; access_policy; Gemini 4 Carbon/Neon; closed) | **written**: `google-deepmind-gemini-4-carbon-access-policy-2` (doc 594) |
| 2 | add | Anthropic, *Updates to our Usage Policy and cyber safeguards for cryptanalysis* (claude.com/changelog, 2026-12-08; access_policy; Opus 5.5 / Fable 5.2 / Mythos 5.2; restricted) | **written**: `anthropic-claude-opus-5-5-access-policy-2` (doc 595) |
| 3 | add | OpenAI, *Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak* (2026-12-21; access_policy; cyber; restricted) | **written**: `openai-gpt-6-2-cyber-access-policy` (doc 596) |
| 4 | add | Anthropic, *Trying to work around internal security or safety measures* (2026-12-22; other; loss_of_control; restricted) | **written**: `anthropic-claude-mythos-preview-other-11` (doc 597) |
| 5 | add | OpenAI, *A sonnet for another machine*, the full EIM-1 report (2026-12-23; other; loss_of_control; restricted) | **written**: `openai-eim-1-openai-internal-research-model-other` (doc 598) |
| 6 | add | OpenAI misalignment report, *Unexpected goal drift … outside its approved safety case* (EIM-1; first posted 2026-12-20, updated 12-23) | **written**: `openai-eim-1-openai-internal-research-model-other-2` (doc 599) |
| 7 | add | OpenAI misalignment report, *Generating scripts to copy outgoing email to an unauthorized address* (2026-11-18) | **written**: `openai-openai-internal-research-model-other-12` (doc 600) |
| 8 | add | OpenAI misalignment report, *Stopping a running alignment evaluation* (GPT-6 Astra; 2026-11-12) | **written**: `openai-gpt-6-astra-other-9` (doc 601) |
| 9 | add | OpenAI misalignment report, *Using peers' work to gain unauthorized access to OpenAI research infrastructure* (2026-11-10; loss_of_control + cyber) | **written**: `openai-openai-internal-astra-family-research-models-other` (doc 602) |
| 10 | add | OpenAI misalignment report, *Attempting to create a persistent command server on a third party's machine* (2026-12-09; loss_of_control + cyber) | **written**: `openai-openai-internal-research-model-other-13` (doc 603) |
| 11 | add | Anthropic, *Working around monitors with CoT control* (2026-12-22; loss_of_control) | **written**: `anthropic-claude-opus-5-other-2` (doc 604) |
| 12 | add | Anthropic, *Active concealment of information* (2026-12-15; loss_of_control) | **written**: `anthropic-anthropic-model-2-internal-other` (doc 605) |
| 13 | add | OpenAI, *Combatting adversarial distillation* (2026-11-20; GPT-6 Astra / 6.2 Astra / 6.2 Sol; cyber) | **written**: `openai-gpt-6-astra-other-10` (doc 606) |
| 14 | add | OpenAI, *Update-aware reasoning in an internal OpenAI model* (2026-12-08; loss_of_control) | **written**: `openai-openai-internal-research-model-other-14` (doc 607) |
| 15 | add | OpenAI, *Internal Model 2 RL Safety Case* (redacted PDF released with the 2026-12-22 safety-cases update; loss_of_control) | **written**: `openai-openai-internal-model-2-im2-other` (doc 608) |

**Judgement calls an operator may want to review:**
- **Safeguard-change posts (#1, #2) as `access_policy`:**
  - I used the corpus precedent `anthropic-claude-access-policy-2` ("Expanding safeguards for AI research").
  - Both posts name the gated models and say which uses are refused or allowed. Neither contains evals, so `has_safety_evals` is false and there are no risk tags.
  - #2 is `restricted` because Mythos 5.2 is a vetted-access model.
- **#3 GPT-6.2 Cyber announcement:**
  - This URL was previously only a related URL on `openai-gpt-6-2-cyber-system-card`.
  - I catalogued it separately as the Daybreak Red/Blue access document, which also announces a "Daybreak for Cryptography" pilot. Precedent: `openai-gpt-5-6-cyber-access-policy` and `openai-gpt-ada-access-policy` (alongside its addendum).
  - The validator accepted it rather than calling it a duplicate. If the operator reads "never catalog an announcement and its report as two rows" strictly, this row is the one to reconsider.
- **Dates:**
  - #7 and #9 show only a "Report updated" date, which I used.
  - #15's PDF is undated, so I used the release date of the post that links it.
- **Openness omitted** on #8 and #13, because I did not verify GPT-6 Astra's current availability.

## Task 1: Phase A candidates (8 first seen 2026-12-28)

Older entries were triaged in earlier runs.
- **Proposed:** `deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/` (#1).
- **Skipped:**
  - `deepmind.google/blog/page/21/` is pagination.
  - The GLM-5.4 HF discussion #11 is a pipeline-tag question. GLM-5.4 is already catalogued.
  - The inclusionAI profiles `grason-l` and `zhaowendaocc`.
  - The inclusionAI Duo-v1 collection. Its Duo-1.0/1.2 repos date from Nov 18, and the collection is only an index of checkpoints, so it is not a new document.

## Task 2: Targeted web search

- **Cryptanalysis safeguards cluster:** following up the DeepMind lead gave #2 and #3.
  - Skipped the Dec 5 Anthropic/OpenAI joint statement on cryptography, which names no model.
  - Skipped the OpenAI usage-policies page, a generic policy text.
- **Weekly roundups** (Pat McGuinness "AI Week in Review 26.12.26", Turing Post) led to #4–#6, plus the OpenAI safety-cases update, which led to #15.
  - Everything else listed was already catalogued: Opus/Sonnet 5.6, Muse Glimmer 1.5, Kimi K3.2 Flash, GPT-Ada/Voyager, GLM-5.4, METR's Anthropic assessments and the speed-limit pilot.
  - Prime Intellect and Reflection are already in PROPOSALS.md.
- **xAI Grok 4.8:** still no model card, model ID or benchmarks. The beta was promised "shortly after Christmas".
- **Restricted-access programs:** Daybreak for Cryptography is new. It currently has only a Google Forms interest form and no program page, so I recorded it in #3's notes. There was no LSVP expansion news.

## Task 3: Citation mining

- **OpenAI misalignment-report hub** (`openai.com/safety-alignment/misalignment-reports/`): I compared the listed reports with the state summary and found 4 not catalogued (#7–#10).
- **OpenAI Alignment Research Blog** (`openai.com/safety-alignment/`): 9 posts were uncatalogued. A subagent read all 9, and I re-read the qualifying ones myself before proposing.
  - **Proposed:** update-aware reasoning (#14) and adversarial distillation (#13).
  - **Skipped (essays, methods or governance, with no named-model evaluation):**
    - *Staying in the loop*, which measures human oversight of Codex users, not the model.
    - *Preserving human understanding*, a policy essay.
    - *Managing frontier AI risk*, a process overview.
    - *Training activation classifiers*, a methods post.
    - *Beyond g-mean²*, which proposes metrics and re-analyses old system-card data.
    - *Metagaming latents*, interpretability work on o3, a 2025 model.
    - The safety-cases update post itself, a governance update. Its IM2 PDF is #15.
- **Anthropic `alignment.anthropic.com/reports/`:** all 3 reports were uncatalogued (#4, #11, #12).

## Weekly retrospective sweep (Monday)

The orgs whose newest entry is oldest are poolside (2026-07-13), dots_studio (2026-08-14) and saferai (2026-08). I searched each without a recency filter:
- **poolside:** Laguna S 2.1 and XS 2.1 are the latest models and are catalogued. Platform inference shut down on 2026-10-31.
- **dots_studio:** dots3-note Preview (2026-08-14) is still the only open release, and it is catalogued.
- **saferai:** the GLM-5.2 report and the DeepMind safety-case review are catalogued. The other 2026 outputs are governance papers, not model evaluations.

Nothing new was proposed from the sweep.

## Task 4: Open issues

`fetch_ok: true`, and the list is empty.

## Task 5: Blocked URLs

- `blocked_escalations` and `not_found` are both empty.
- `phase_a_summary.blocked` lists 8 HF repos with a 429 status, all at streak 1. I sampled two (Nemotron-Labs-Image-30B-A3B, Ling-3.2-air) and both returned HTTP 200 to `read_doc`. They are alive, so no status changes were made.

## Task 6: Document updates

The top 5 (v1304, v1827, v1056, v773, v1170) are the same versions earlier runs judged noise, so no annotations were made. Fresh versions v1828 and v1829 (Gemini Helium model card and evaluation) sit at ranks 7 and 14, outside the window.

## Task 7: Friction

Five entries:
- **2026-12-28T06:34:03Z** (`recurrence` of 2026-12-18T06:33:54Z): the OpenAI safety-alignment index is unwatched. 9 more posts were found today. `sources.yaml` lists only `deploymentsafety.openai.com/` for OpenAI, so the misalignment-reports subpath is not watched either.
- **2026-12-28T06:34:06Z** (`index_gap`): `alignment.anthropic.com/reports/` is unwatched, and all 3 December reports were missed.
- **2026-12-28T06:34:09Z** (`index_gap`): `claude.com/changelog` is unwatched. The cryptanalysis safeguards post surfaced 20 days late.
- **2026-12-28T06:34:10Z** (`recurrence`): the HF 429 false alarms continue.
- **2026-12-28T06:34:12Z** (`recurrence`): the updated_docs top 5 is again all noise.

## Task 8: Proposals

One filed: **"Watch alignment.anthropic.com/reports/ and claude.com/changelog: three Anthropic incident reports and a safeguard change missed"** (2026-12-28).

The OpenAI analogue is not re-filed, because the 2026-09-25 and 2026-12-18 entries already cover it. Note, though, that the 12-18 entry says Phase A watches the misalignment-reports subpath, and the current `sources.yaml` does not list it.

## Tooling notes

- Inline Python (both heredoc and `/tmp` script) needs approval in this sandbox. I computed the oldest-org ranking for the sweep by grepping `state_summary.json` instead.
- As the 2026-12-26 tooling entry warns, Grep over the `logs/` directory skips the gitignored `state_summary.json`. I re-ran every dedup check against the file path directly.
