# Standing report, 26 December 2026 snapshot: Google DeepMind edited Gemini Helium's WebExploitBench paragraph without a note, removing the Neon and Carbon comparisons; OpenAI plans to make an enabled Daybreak tier the API default for four newer models from 19 January 2027; Claude Opus 5.6 enters every Cyber Verification Program tier

cardtrack, the tracker behind systemcards.org, watches model and system cards, access policies and independent evaluations. As of the 2026-12-26 snapshot it holds 1,714 versions of 558 documents from 37 publishers. 182 of 1,058 publisher-side version pairs are substantive edits; 90 carry the safety flag set by the classifier, a language-model sub-agent that labels every diff. A = appendix row, v = version id. Dates are detection dates, not edit dates. Ranked by consequence for a safety reader:

1. **Two Gemini safety reports edited without a change log, Google DeepMind** ([Helium report](https://systemcards.org/docs/google-deepmind-gemini-helium-system-card.html), v1703→v1827, A179; [Hydrogen report](https://systemcards.org/docs/google-deepmind-gemini-4-hydrogen-system-card.html), v1218→v1304, A123). Helium's WebExploitBench paragraph read "48.86% average vulnerability recall, 2.40 percentage points below Gemini Neon (51.26%) and 4.21 points above Gemini Carbon (44.65%)". The version detected 26 December reads "At 500 steps, Gemini Helium achieves 48.86% ... At 150 steps, Helium achieves 47.2% ... ahead of Hydrogen at 35.6%". With whitespace removed, no other sentence differs. The same day the companion methodology PDF specified a 150-step WebExploitBench protocol (A180). Hydrogen's loss-of-control audit had earlier gone from "all post-training trajectories" to "sampled" ones.
2. **Skydive appendix added to the GPT-6.1 Terra addendum, OpenAI** ([document](https://systemcards.org/docs/openai-gpt-6-1-terra-addendum.html), v998→v1646, A160). A change log dated 14 December adds an appendix on Skydive, a computer-use interface "over 10x faster", on a model rated High in biology and Critical in cyber under OpenAI's Preparedness Framework. The new first-tier biological safeguard recalls 90.3% against 94.6% for the existing one, "the sole exception" to parity; 6 of the 24 retested red-team findings (of 31) still reproduced after fixes.
3. **Cyber access rules rewritten again, now with a default-on date** ([Daybreak page](https://systemcards.org/docs/openai-gpt-5-6-sol-access-policy.html); [Cyber Verification Program (CVP) article](https://systemcards.org/docs/anthropic-claude-opus-access-policy.html); [Covered Models page](https://systemcards.org/docs/anthropic-claude-mythos-5-2-access-policy.html); [Fairwind Program](https://systemcards.org/docs/google-deepmind-gemini-4-argon-access-policy-2.html)). These programmes relax a model's cyber refusals for vetted users; Daybreak Blue relaxes refusals on mainline models, Red adds dedicated cyber models. None of the pages keeps a change log; the CVP article and the Daybreak page have each changed eleven times since September. OpenAI (A168) added GPT-6.2 Cyber behind "additional approval" and plans that from 19 January 2027 an API request from a Daybreak-enabled project that omits the cyber setting "will use the highest Daybreak tier available to your project"; it plans to lock the Codex toggle on from 4 January. Anthropic put Claude Opus 5.6 and Sonnet 5.6 into every CVP tier (A174) and made Opus 5.6 a Covered Model (one whose use requires data retention for safety monitoring) that keeps legacy zero data retention for eligible enterprises (A167); "and future models" became "other eligible models" (A178).
4. **OpenAI system cards revised, usually with notice** ([GPT-6 Astra](https://systemcards.org/docs/openai-gpt-6-astra-system-card.html), A38, A50, A61, A99; [GPT-6.2 in ChatGPT](https://systemcards.org/docs/openai-gpt-6-2-november-23-system-card.html), v1314→v1723, A166; [GPT-6.2 Astra and Sol](https://systemcards.org/docs/openai-gpt-6-2-astra-system-card.html), A125). Eleven of twelve OpenAI system-card edits carry a dated change log. The newest adds an agentic-capabilities section reporting "a modest increase in failures relative to GPT-6.2 Sol" on adversarial tasks. The exception is the [ChatGPT Images 2.6 card](https://systemcards.org/docs/openai-chatgpt-images-2-6-system-card.html) (v1061→v1590, A154), which gained a second model with no note.
5. **Anthropic's December Alignment Risk Update credits METR with a correction and a delayed rollout** ([document](https://systemcards.org/docs/anthropic-anthropic-model-7-internal-other.html), v1556→v1795, A173). A change log dated 21 December adds that METR's embedded evaluators "drew our attention to this inaccuracy" and that their control work "led to us ... delaying parts of the rollout" of Model 7.
6. **Dated corrections of published claims** ([GPT-5.5 card](https://systemcards.org/docs/openai-gpt-5-5-system-card.html), v8→v387, A19; [Claude Fable 5.2 announcement](https://systemcards.org/docs/anthropic-claude-fable-5-2-access-policy.html), v1121→v1206, A115). The pass@4 protein-binding row (success within four attempts) carried the pass@1 value, 0.4%, from 23 April until a change log dated 19 August replaced it with 1.48%. An "Edit 11 November" withdrew the claim that 1,000 agents formalised Fermat's Last Theorem using "no mathematical references".
7. **InnovationEval declared contaminated, Epoch AI** ([document](https://systemcards.org/docs/epoch-ai-claude-fable-5-independent-eval.html), v783→v1572, A152). A note detected 12 December says models released after August 2026 "have memorized details of the task, so their results are not comparable".
8. **Numbers and claims changed without a note** ([Gemini 4 Argon report](https://systemcards.org/docs/google-deepmind-gemini-4-argon-system-card.html), v834→v901, A77; [MedGemma 2 card](https://systemcards.org/docs/google-deepmind-medgemma-2-4b-e4b-model-card.html), A161). Argon's report dropped "We mitigated as if at CCL regardless" (Critical Capability Level). MedGemma 2's table raised a predecessor score by 20 points (corrections table).

| Access and retention step (detected) | Page, versions (A-id) | What changed |
|---|---|---|
| 2026-09-14 | Daybreak v466→v563 (A40) | First FAQ entries: reduced refusals on Astra only for Red, not Blue; Red is organisation-only |
| 2026-09-16 | CVP article v542→v581 (A44) | CVP opens on Claude on Google Cloud; requires the Advanced AI Safety Addendum and per-model data-retention settings |
| 2026-09-26 | Daybreak v563→v646 (A52) | Tier matrix: Blue gives reduced refusals on GPT-5.5, GPT-5.6 Sol, GPT-6 Sol and Luna; Red adds GPT-5.5-Cyber and Astra; GPT-5.6-Cyber needs separate approval; hardware security key (FIDO2) rule |
| 2026-09-29 | CVP article v581→v671 (A57) | Safeguards article "doesn't apply to Claude Opus 5.5 or Sonnet 5.5": no verification route yet for the newest models |
| 2026-10-05 | Daybreak v646→v742 (A63) | Individual setup checklist added; hardware-key rule relaxed |
| 2026-10-08 | CVP article v671→v774 (A66); Mythos page v678→v780 (A68) | Three tiers covering Opus 5.5, Sonnet 5.5 and Mythos 5.1; US-only caveat removed |
| 2026-10-14 | CVP article v774→v832 (A72) | CVP grants cover internal security work only; client-facing products need separate approval |
| 2026-10-18 | Daybreak v742→v869 (A76) | GPT-6.1-Sol and Astra Minor added; the separate-approval row leaves the tier list |
| 2026-10-27 | CVP article v889→v990 (A86) | Approval now needs workspace activation; products interest-only; Google Cloud route requires the Advanced AI Safety Addendum and data sharing |
| 2026-10-28 | Fairwind v835→v1001 (A87) | "fill in our form" becomes "contact your Cloud account team" |
| 2026-10-31 | Daybreak v869→v1027 (A90) | GPT-6.1 Terra: reduced refusals only when set per request |
| 2026-11-03 | CVP article v990→v1045 (A93) | Webinar notice removed; Console workspace-creation steps added |
| 2026-11-10 | Mythos page v1049→v1116 (A101) | Retitled Mythos 5.2; price cut; Fable 5.1 safeguard specifics dropped |
| 2026-11-15 | CVP article v1045→v1188 (A112) | Mythos 5.2 named in every tier; "Why might an organization not have access?" section deleted; seat caps of 75 (Red Team) and 25 (Specialized) |
| 2026-11-16 | Fairwind v1047→v1193 (A113) | "Gemini 4 Argon" becomes "Gemini for cyber models"; "over 650" becomes "thousands of partners" |
| 2026-11-19 | Daybreak v1027→v1237 (A116) | GPT-5.6 Cyber for all Red organisations; GPT-6 Cyber under separate approval; GPT-6.2 Astra and Sol added; GPT-5.5-Cyber deprecated 2027-02-01 |
| 2026-11-22 | CVP article v1188→v1274 (A121); CVP news post v987→v1269 (A120) | Team plans drop from Red Team and Specialized Access (Enterprise and API only); "constrained products" accepted for Defense Access with data retention on; operating critical infrastructure "doesn't, by itself, qualify" for Specialized Access |
| 2026-11-26 | Daybreak v1237→v1335 (A126) | Blue users in a Red-approved workspace get reduced refusals on Astra, GPT-6.1 Sol and GPT-6.1 Terra; "Red customers only" FAQ answer removed |
| 2026-12-02 | Daybreak v1335→v1399 (A140) | Page rebuilt around a Codex plugin; two safeguard tables merged, same per-model tiers; individual setup checklist replaced by a pointer to an untracked article; "Governments can apply here" added |
| 2026-12-09 | Daybreak v1399→v1517 (A149) | Individual Blue approval is Codex-only, "doesn't include API access"; enterprises "start with Daybreak Blue" and an owner must apply in Status & Access; Red by asking an account director or Support |
| 2026-12-12 | CVP article v1274→v1560 (A151) | "Action required" for legacy participants to meet the updated security requirements with 30 days' notice; external offerings must meet new "Cyber Defender Program Requirements"; exceeding a seat cap "turns the access off for everyone"; cryptanalysis added to the domains CVP never relaxes |
| 2026-12-15 | Daybreak v1517→v1609 (A156) | GPT-6.3 Astra row added: standard safeguards for Blue, "Reduced refusals when enabled" for Red, with a Blue exception for Codex members in a Red-approved workspace; "Daybreak Red is invitation-only", through an "OpenAI account director" or "Cyber Sales" |
| 2026-12-15 | Covered Models page v1332→v1606 (A155) | Enterprise Frontier Safeguards (EFS) "is now in public beta" on the Claude Platform, AWS, Bedrock and Google Cloud: customers "store the retained data for 30 days in cloud storage they control, and review and respond to any Safety Cases"; "Eligible organizations may be able to use ZDR with certain Covered Models" (zero data retention), where the page previously said ZDR "is not available" wherever Covered Models can be accessed |
| 2026-12-18 | CVP article v1560→v1661 (A163) | Defense Access requirement for phishing-resistant multi-factor authentication and no static API keys moved from "December 15, 2026" to "February 28, 2027"; "We'll give 30 days notice" replaced by "If the requirements aren't met by then, your CVP access will turn off until they are"; Bedrock now needs "a data retention exemption that covers CVP", not EFS, three days after A155 put EFS in public beta on Bedrock |
| 2026-12-18 | Fairwind v1193→v1672 (A164) | Two tiers: Fairwind (Carbon and Neon for cyber; threat detection, remediation, penetration testing) and Fairwind Beacon (Gemini Titanium; "heightened governance and tailored safeguards"); reverse engineering and malware analysis, formerly permitted to all partners, are now Beacon-only, penetration testing stays in both; "we do not allow partner organizations to share, redistribute, or sell access" became "partner organizations agree to terms that restrict" it |
| 2026-12-22 | Daybreak v1609→v1743 (A168) | GPT-6.2 Cyber row: "Reduced refusals require additional approval" (GPT-6 Cyber loses its separate-approval wording in the API); the Blue-in-Red exception now spans GPT-6.1 Sol, Terra, GPT-6 Astra, GPT-6.2 Astra and Sol, GPT-6.3 Astra; "On January 19, 2027, we plan to change the Responses API default for these four models. If you omit access_programs.cyber, the request will use the highest Daybreak tier available to your project"; "Starting January 4, 2027, we plan to turn Daybreak on and lock it for eligible users on supported models. We plan to remove the toggle on January 19, 2027"; ZDR projects need validated Private Safety Processing for the Cyber models |
| 2026-12-22 | Covered Models page v1606→v1741 (A167) | Claude Opus 5.6 added as a Covered Model (21 December, generally available); "Legacy ZDR remains available on Claude Opus 5.6 for eligible enterprises", for internal use and "products whose users can't prompt Claude", while the Fable arrangement stays "for a limited time"; companies building on Claude can offer customers ZDR with EFS "in public beta"; EFS "isn't a HIPAA-eligible service" and protected health information must stay on Legacy ZDR organisations |
| 2026-12-24 | CVP article v1661→v1796 (A174) | Every tier now lists Claude Opus 5.6 and Sonnet 5.6 alongside Mythos 5.2, Mythos 5.1, Opus 5.5 and Sonnet 5.5; "It isn't available on the Free plan" deleted; Red Team and Specialized Access security controls change from "API keys replaced at least every seven days" to "no static or long-lived API keys"; "If your organization can use Claude Opus 5.6 with ZDR outside the program, that doesn't carry over to CVP on its own"; the page's "Updated October 6, 2026" stamp did not move; the monitor filed the pair as extractor drift |
| 2026-12-25 | Mythos page v1116→v1822 (A178); Fairwind v1672→v1815 (A175) | Security teams can apply for cyber capabilities on "Claude Mythos 5.2, Claude Opus 5.6, Claude Sonnet 5.6, and other eligible models", replacing "Claude Opus 5.5, Claude Sonnet 5.5, Claude Mythos 5.1, and future models"; Fairwind links the Gemini Titanium Safety and Security Report (also filed as drift by the monitor) |

![Substantive edits to access-policy pages by detection date: the CVP article and the Daybreak page change roughly every ten days. Large dots are major edits, small minor; a black ring marks a change in model coverage.](figures/fig_access_timeline.png)

## Corrections and unnoted revisions: 35 corrections labelled by the classifier, 16 numbers charted with a before and after, 10 of those without a note

![Ten of the 16 charted corrections carry no note (orange), including two of the four largest. Not charted: wording and label changes (A42, A77, A110, A123, A147, A165, A179).](figures/fig_corrections.png)

| Id | Document | Published | Note in document | Detected |
|---|---|---|---|---|
| A19 | OpenAI GPT-5.5 System Card (same fix in A4, A11, A14, A22) | 2026-04-23 | change log, 2026-08-19 | 2026-08-25 |
| A12 | xAI Grok 4.6 model card | 2026-08-12 | changelog, revision 2026-08-17 | 2026-08-22 |
| A6 | NVIDIA VoiceChat 11B model card | 2026-08-03 | none | 2026-08-20 |
| A2, A18 | inclusionAI Ling-3.0-tiny model card | 2026-08-10 | none | 2026-08-19, 2026-08-25 |
| A42 | Anthropic alignment assessment of cyber incidents (PyPI removal window "~90 minutes" to "under an hour"; not in figure) | 2026-09-09 | correction note, 2026-09-10 | 2026-09-16 |
| A50 | OpenAI GPT-6 Astra System Card | 2026-09-03 | change log, 2026-09-22 | 2026-09-24 |
| A56 | inclusionAI Ling-3.0-flash-VL model card | 2026-09-04 | none | 2026-09-28 |
| A71 | Mistral Large 4 announcement | 2026-10-06 | none | 2026-10-14 |
| A77 | Google DeepMind Gemini 4 Argon safety report (rates and denominators; not in figure) | 2026-10-13 | none | 2026-10-21 |
| A81 | Epoch AI CVE post | 2026-07-31 | undated revision note | 2026-10-25 |
| A84 | Meta Muse Wonder model card | 2026-10-12 | update note, 2026-10-23 | 2026-10-26 |
| A91 | SecureBio GPT-6 Astra report (same fix carried into the GPT-6 Astra card, A99) | 2026-09-14 | correction banner, October 2026 | 2026-11-01 |
| A110 | METR assessment of AI R&D acceleration at Anthropic (AEF-1 item 1.1 "sufficient technical access" Yes to No; not in figure) | 2026-11-05 | update log, 2026-11-06 | 2026-11-13 |
| A117, A127 | Thinking Machines Inkling 2 Small model card (A117 re-scores all 13 models in one row) | 2026-11-05 | none | 2026-11-19, 2026-11-26 |
| A123 | Google DeepMind Gemini 4 Hydrogen safety report (audit coverage wording; not in figure) | November 2026 | none | 2026-11-24 |
| A129 | Google DeepMind Gemini 4 Neon announcement (overreach reduction lower bound 15% to 13%) | 2026-11-18 | date stamp only | 2026-11-26 |
| A147 | Thinking Machines Inkling 2 Mini model card (headline active parameters 3.4B to 5.4B; both values were already on the page; not in figure) | 2026-11-20 | none | 2026-12-05 |
| A161 | Google DeepMind MedGemma 2 model card (comparison column MedGemma 1.5 4B, EHRQA FHIR accuracy 38.0 to 58.0) | 2026-12-03 | none | 2026-12-18 |
| A165 | SecureBio open-weight bio knowledge post (benchmark relabelled HPCT-v2 to HPCT-v1.1; scores unchanged; not in figure) | 2026-12-11 | none | 2026-12-19 |
| A176 | Mistral 5 Nano Preview model card (Intelligence Index total 35.7 to 35.6) | 2026-12-17 | none | 2026-12-25 |
| A179 | Google DeepMind Gemini Helium safety report (WebExploitBench paragraph: Neon and Carbon comparators removed, 150-step score added; a revision, not labelled a correction by the classifier; not in figure) | 2026-12-18 | none | 2026-12-26 |

- Two new this week (A176, A179), neither noted. Google DeepMind accounts for five of the 13 rows without a dated note.

## Where edits happen: 127 of 558 tracked documents; access policies most volatile

| Document type | Tracked | With a substantive edit | Substantive edits | Safety-flagged edits |
|---|---|---|---|---|
| Model card | 202 | 66 (+2 since removed, A16, A21) | 89 | 11 |
| Independent evaluation | 135 | 20 | 21 | 14 |
| Other (blogs, incident reports) | 118 | 8 | 8 | 8 |
| Access policy | 44 | 19 | 47 | 40 |
| System card | 47 | 12 | 15 | 15 |
| Addendum | 12 | 2 | 2 | 2 |

| Documents added in the week to 26 December (26) | Published | Found | Found through |
|---|---|---|---|
| Anthropic: System Card for Claude Opus 5.6 and Sonnet 5.6; "Piloting a speed limit on AI self-improvement" | 2026-12-21 | next day | index |
| OpenAI: GPT-6.2 Cyber System Card; GPT-Ada addendum to the GPT-6.3 Astra card; Sound System Card; "Introducing OpenAI Voyager" | 2026-12-21, 2026-12-23 | next day | index, web search |
| Google DeepMind Gemini Titanium Safety & Security Report (PDF linked from the 16 December launch post; storage.googleapis.com links are not followed by the index crawl) | 2026-12-16 | 2026-12-23 | citation (7 days) |
| METR: two embedded assessments at Anthropic (worst-case misalignment; agent control and monitoring); review of Amazon Ergo evidence; reward hacking on METR tasks; agents facing adversaries | 2026-12-11 to 2026-12-22 | 1 to 13 days | citation (a Redwood post), index, web search |
| SecureBio Amazon Ergo 1.0 biology assessment; Redwood chain-of-thought controllability paper; Thinking Machines "Taming Reward Seeking in Inkling 2" | 2026-12-22, 2026-12-23 | next day | index |
| Model cards: Kimi K3.2 Flash, Perplexity Hydra 1 Flash, Hy4.1 flash, Agent-Venus, Ling-3.3-flash, Nemotron Dory 2.0, Solar Mini 4.5 (publisher has no index URL) | 2026-12-08 to 2026-12-24 | 0 to 17 days | index, web search |
| Catch-up: Nemotron Dory 1.0 card; Cursor Composer 2 report and reward-hacking post; METR Frontier Risk Report pilot | 2026-03-27 to 2026-10-16 | 65 to 269 days | index, web search, citation |

- New this week, not an edit: the Opus 5.6 card states Anthropic "have crossed the 'Automated R&D in key domains' threshold" of its Responsible Scaling Policy, though neither new model meets it alone.
- All 15 system-card edits are safety-flagged: OpenAI 12, Google DeepMind 3. Anthropic's 14 tracked system cards, Meta's 3 and Amazon's 2 have none.

![Three to seventeen substantive edits a week since late August; the week of 21 December (17) is the busiest recorded. Corrections above bars, monitor outages below.](figures/fig_timeline.png)

## Tracker reliability: no outage since 22 September, no openai.com refusal for 36 days, four changed fingerprints dropped by the daily cap for a second time

| Measure (whole history unless stated) | Value |
|---|---|
| Runs (some days had several) / monitor outages (every link check errored; last one 22 September) | 143 / 22 |
| Clean runs since the last outage | 99 |
| Documents reachable in every valid probe, of all documents ever probed | 509 of 585 |
| Link probes of OpenAI-hosted pages (all openai.com hosts) answered since 21 November (HTTP 200, 206 or a permanent redirect) | 2,769 of 2,769 |
| Content re-checks of those hosts answered since 21 November / refused with HTTP 403 in the whole history (last content refusal 18 November, last link-probe refusal 20 November) | 409 of 409 / 31 of 968 |
| Hugging Face content re-checks answered HTTP 429 (rate limited): since 29 September / since 1 November / since 28 November / this week | 234 of 1,414 / 110 of 913 / 6 of 505 / 0 of 128 |
| Hugging Face link probes answered HTTP 429: since 28 November / this week | 115 of 3,241 / 37 of 823 |
| Hugging Face cards with no successful content fetch in the 14 days to the snapshot (all five were added this week and not yet re-checked) | 5 of 121 |
| Hugging Face cards whose latest version carries the site's "Run this model with HF Jobs" panel | 95 of 121 |
| OpenAI-hosted pages (88 tracked) with an HTML version pair since 12 December whose markup change (section headings and titles now extracted) was labelled extraction noise or metadata | 41 of 43 |
| Changed fingerprints the monitor rejected with reason "cap_exceeded" (rolling 24-hour new-version cap): this week / whole history (of 52 rejected new-version proposals) | 7 / 39 |
| Pages ever serving a redirect stub with HTTP 200 (both Palisade reports, A33, A34; marked moved 2026-09-23) / a permanent redirect / a 404 | 2 / 39 / 2 |
| Version pairs that are the tracker's own URL migrations, excluded from change statistics | 65 of 1,123 |
| Days between content re-checks of a document, median / 90th percentile; system cards and addenda, median | 6.7 / 11.0; 6.0 |
| Days from publication to discovery, median: live discoveries (n=295) / found through a citation in another document since 1 September (n=28) / found by the curation agent's web search since 1 September (n=78) | 1.3 / 21 / 13.5 |
| This week's 99 version pairs: page furniture (counters, menus, widgets) / substantive / extraction noise and metadata | 53 / 17 / 29 |
| Versions ever annotated "extractor drift, not a publisher deletion" by the monitor / of which substantive edits (latest: A174, A175) | 91 / 16 |

- Nemotron 3 Super, Cosmos3 Super, Cosmos3 Edge and Epoch's InnovationEval page changed again on 25 December and were rejected by the cap again, as on 19 December; Nemotron 3 Ultra joined them. None of these changes is stored as of the snapshot.
- The drift annotation was wrong on 2 of 12 pairs this week, both access-policy pages (A174, A175).

![openai.com refused every link probe for seven weeks; since 21 November the only failures are Hugging Face rate limits and alignment.openai.com redirects. One row per document, one column per daily run. Grey: monitor outages. Orange: refusals and, from December, rate limits; content re-checks use a different fetch path and were mostly answered. Purple: permanent redirects.](figures/fig_heatmap.png)

## Method, caveats and provenance

- Source: a read-only snapshot of the cardtrack database taken 2026-12-27T02:00Z, after the 26 December daily run. Numbers trace to `out/results.json`, `out/standing_figs.json` or queries recorded in `out/RUN_SUMMARY.md`.
- Every consecutive version pair is diffed on extracted text and labelled by the classifier (1,123 pairs; 929 high, 186 medium, 8 low confidence). 65 pairs are the tracker's own URL migrations, excluded. 38 labels carry overrides verified against the raw captures.
- The safety flag is the classifier's; the ranking rests on diffs read by the model. Outage runs are excluded from availability statistics.
- Written by Claude Fable 5.1 without human review.
