# Standing report, 19 December 2026 snapshot: Google narrowed a Gemini 4 Hydrogen alignment audit from "all" trajectories to a sample without a note; OpenAI put a 10x-faster computer-use product on GPT-6.1 Terra in a dated appendix; cyber-access rules changed at all three frontier labs

cardtrack is the tracker behind systemcards.org. It watches developers' model and system cards, access policies and independent evaluations. As of the 2026-12-19 snapshot it holds 1,550 versions of 532 documents from 36 publishers. 165 of 959 publisher-side version pairs are substantive edits; 77 carry the safety flag set by the classifier, a language-model sub-agent that labels every diff. A = appendix row, v = version id. Dates are detection dates, not edit dates. Ranked by consequence for a safety reader:

1. **Gemini 4 Hydrogen safety report edited without a change log, Google DeepMind** ([document](https://systemcards.org/docs/google-deepmind-gemini-4-hydrogen-system-card.html), v1218→v1304, A123). In the loss-of-control section, "Auditing all post-training trajectories that contributed to Hydrogen's final weights found no alignment faking" became "Auditing sampled post-training trajectories from runs that contributed". The summary table lost "census"; "No sampling error" became "Sampled rollouts"; a figure caption lost "all". The finding stands, its coverage claim does not. The only other text change renames "Gemini Argon" to "Gemini 4 Argon". Detected 24 November.
2. **Skydive appendix added to the GPT-6.1 Terra addendum, OpenAI** ([document](https://systemcards.org/docs/openai-gpt-6-1-terra-addendum.html), v998→v1646, A160). A change log dated 14 December adds 15 pages on Skydive, a ChatGPT computer-use interface "over 10x faster" than before, on a model OpenAI treats as High in biology and Critical in cyber. New synchronous safeguards replace the reasoning-model monitor. First-tier biological recall fell to 90.3% from 94.6%, "the sole exception" to parity; the second tier rose to 95.3% from 80.0%. Two launch evaluations were not run: deployment simulation and chain-of-thought controllability. Of 31 red-team findings, 24 were retested after fixes; 6 reproduced and 2 partially.
3. **Cyber access and retention rules rewritten at all three labs** ([Cyber Verification Program (CVP) article](https://systemcards.org/docs/anthropic-claude-opus-access-policy.html); [Covered Models page](https://systemcards.org/docs/anthropic-claude-mythos-5-2-access-policy.html); [Daybreak page](https://systemcards.org/docs/openai-gpt-5-6-sol-access-policy.html); [Fairwind Program](https://systemcards.org/docs/google-deepmind-gemini-4-argon-access-policy-2.html)). These programmes relax a model's cyber refusals for vetted users. None of the pages keeps a change log. The CVP article and the Daybreak page have each changed ten times since September. The four newest edits: Google split Fairwind into two tiers and moved reverse engineering to the stricter one, which gates the new Gemini Titanium (A164). OpenAI made Daybreak Red "invitation-only" and added GPT-6.3 Astra to the tier table (A156). Anthropic moved its Defense Access security deadline from 15 December to 28 February 2027 and made the consequence explicit, "your CVP access will turn off" (A163). Anthropic also took Enterprise Frontier Safeguards to public beta: eligible customers now hold the 30-day retention data and "review and respond to any Safety Cases" themselves; real-time classifiers still apply (A155).
4. **OpenAI system cards revised, usually with notice** ([GPT-6 Astra](https://systemcards.org/docs/openai-gpt-6-astra-system-card.html), A38, A50, A61, A99; [GPT-6.2 Astra and Sol](https://systemcards.org/docs/openai-gpt-6-2-astra-system-card.html), A125; [GPT-Live-1.1](https://systemcards.org/docs/openai-gpt-live-1-1-system-card.html), A124). Ten of eleven OpenAI system-card edits carry a dated change log. The exception is the [ChatGPT Images 2.6 card](https://systemcards.org/docs/openai-chatgpt-images-2-6-system-card.html) (v1061→v1590, A154): the safety-stack paragraph now covers "GPT-Image-2.6 Sunburst and GPT-Image-2.6 Flare", not Sunburst alone, with no note.
5. **GPT-5.5 protein-binding score, five OpenAI documents** ([GPT-5.5 card](https://systemcards.org/docs/openai-gpt-5-5-system-card.html), v8→v387, A19; also A4, A11, A14, A22). The pass@4 row (success within four attempts) carried the pass@1 value, 0.4%, from 23 April until a change log dated 19 August replaced it with 1.48%.
6. **InnovationEval declared contaminated, Epoch AI** ([document](https://systemcards.org/docs/epoch-ai-claude-fable-5-independent-eval.html), v783→v1572, A152). A note detected 12 December says models released after August 2026, "such as Claude Fable 5.1 and GPT-6 Astra, have memorized details of the task, so their results are not comparable".
7. **Claude Fable 5.2 announcement, Anthropic** ([document](https://systemcards.org/docs/anthropic-claude-fable-5-2-access-policy.html), v1121→v1206, A115). A dated "Edit 11 November" withdrew the claim that 1,000 agents formalised Fermat's Last Theorem using "no mathematical references"; the agents had 60 statements and 47 proved lemmas.
8. **Numbers and claims changed without a note** ([Gemini 4 Argon report](https://systemcards.org/docs/google-deepmind-gemini-4-argon-system-card.html), v834→v901, A77; [MedGemma 2 card](https://systemcards.org/docs/google-deepmind-medgemma-2-4b-e4b-model-card.html), v1437→v1648, A161; [SecureBio open-weight bio post](https://systemcards.org/docs/securebio-gemma-4-31b-independent-eval.html), v1574→v1689, A165; [Inkling 2 Small card](https://systemcards.org/docs/thinking-machines-inkling-2-small-model-card.html), A117, A127; [Gemini 4 Neon post](https://systemcards.org/docs/google-deepmind-gemini-4-neon-access-policy.html), A129). Argon's report dropped "We mitigated as if at CCL regardless" (Critical Capability Level), footnoted that an early reward-hacking penalty "did inadvertently take thoughts as input", and restated two evaluation-awareness rates. MedGemma 2's table raised a predecessor score by 20 points. SecureBio relabelled its headline virology benchmark, scores unchanged. Thinking Machines roughly halved every model's Tax Agent Bench score; Google's Neon post moved a safety bound under a "Last updated" stamp (corrections table).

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

![Substantive edits to access-policy pages by detection date: the CVP article and the Daybreak page change roughly every ten days. Large dots are content_major, small content_minor; a black ring marks a change in model coverage.](figures/fig_access_timeline.png)

## Corrections: 34 labelled by the classifier, 16 numbers with a legible before and after, 9 of those without any note

![Nine of the 15 charted corrections carry no note (orange), including two of the three largest. Not charted: wording and label changes (A42, A77, A110, A123, A147, A165).](figures/fig_corrections.png)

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
| A91 | SecureBio GPT-6 Astra report | 2026-09-14 | correction banner, October 2026 | 2026-11-01 |
| A110 | METR assessment of AI R&D acceleration at Anthropic (AEF-1 item 1.1 "sufficient technical access" Yes to No; not in figure) | 2026-11-05 | update log, 2026-11-06 | 2026-11-13 |
| A117, A127 | Thinking Machines Inkling 2 Small model card (A117 re-scores all 13 models in one row) | 2026-11-05 | none | 2026-11-19, 2026-11-26 |
| A123 | Google DeepMind Gemini 4 Hydrogen safety report (audit coverage wording; not in figure) | November 2026 | none | 2026-11-24 |
| A129 | Google DeepMind Gemini 4 Neon announcement (overreach reduction lower bound 15% to 13%) | 2026-11-18 | date stamp only | 2026-11-26 |
| A147 | Thinking Machines Inkling 2 Mini model card (headline active parameters 3.4B to 5.4B; both values were already on the page; not in figure) | 2026-11-20 | none | 2026-12-05 |
| A161 | Google DeepMind MedGemma 2 model card (comparison column MedGemma 1.5 4B, EHRQA FHIR accuracy 38.0 to 58.0) | 2026-12-03 | none | 2026-12-18 |
| A165 | SecureBio open-weight bio knowledge post (benchmark relabelled HPCT-v2 to HPCT-v1.1; scores unchanged; not in figure) | 2026-12-11 | none | 2026-12-19 |

- Two new corrections this week, neither noted.

## Where edits happen: 116 of 532 tracked documents; access policies most volatile

| Document type | Tracked | With a substantive edit | Substantive edits | Safety-flagged edits |
|---|---|---|---|---|
| Model card | 193 | 63 (+2 since removed, A16, A21) | 85 | 11 |
| Independent evaluation | 127 | 19 | 20 | 13 |
| Other (blogs, incident reports) | 116 | 5 | 5 | 5 |
| Access policy | 42 | 17 | 40 | 33 |
| System card | 43 | 10 | 13 | 13 |
| Addendum | 11 | 2 | 2 | 2 |

| Documents added in the week to 19 December (30; one more was added and removed as out of scope the same day) | Published | Found | Found through |
|---|---|---|---|
| OpenAI GPT-Live-1.2 System Card; Google DeepMind Gemini Helium Safety & Security Report, model card and evaluation-methodology page | 2026-12-18 | 2026-12-19 | index, citation |
| Anthropic "Expanding our safeguards on AI research" | 2026-12-18 | 2026-12-19 | index |
| Google DeepMind Gemini Titanium launch post (the Fairwind Beacon model); Gemini Live 1, Live Duplex 1 and Lyria 4 model cards | 2026-12-15, 2026-12-16 | next day | index |
| Five OpenAI alignment posts never seen by the index crawl (three under openai.com/safety-alignment, two under openai.com/index): deployment simulation, GPT-Red, chain-of-thought monitorability across the model lifecycle, fuzzy robustness, eval-production behaviour gaps | 2026-06-16 to 2026-11-12 | 2026-12-18 | web search, citation (36 to 185 days late) |
| Mistral 5 Flash and Nano previews, Meta Muse Realtime Voice and Muse Glimmer 1.5 (card and methodology), Thinking Machines Inkling Interaction, DeepSeek-V4.1-Flash-1214, NVIDIA Nemotron Cascade 3 | 2026-12-14 to 2026-12-18 | next day | index, citation |
| Independent: SecureBio review of Anthropic's August 2026 chemical and biological risk report; METR paper on concealing off-task actions; Epoch AI inference scaling for research mathematics; two Apollo Research posts on covert behaviour; FAR AI evaluation-awareness post | 2026-12-07 to 2026-12-17 | 1 to 9 days later | index |
| OpenAI "Dynamic Weird Machine Programming" (GPT-6 Cyber); Anthropic "Evidence from scaling agents at Anthropic" | 2026-12-15 | 1 to 2 days later | web search, index |

- New this week, not an edit: Anthropic's "Expanding our safeguards on AI research" says the next Opus model will block pretraining research and discloses a June safeguard that "weakened Claude's responses without telling users".
- All 13 system-card edits are safety-flagged: OpenAI 11, Google DeepMind 2. Anthropic's 13 tracked system cards, Meta's 3 and Amazon's 2 have none.

![Four to fifteen substantive edits a week since mid-September. Corrections above bars, monitor outages below; the last bar covers six days.](figures/fig_timeline.png)

## Tracker reliability: no outage since 22 September, no openai.com refusal for 29 days, an openai.com template change minted 32 non-change versions

| Measure (whole history unless stated) | Value |
|---|---|
| Runs (some days had several) / monitor outages (every link check errored; last one 22 September) | 136 / 22 |
| Clean runs since the last outage | 92 |
| Documents reachable in every valid probe, of all documents ever probed | 477 of 552 |
| Link probes of OpenAI-hosted pages (all openai.com hosts) answered since 21 November (HTTP 200, 206 or a permanent redirect) | 2,167 of 2,167 |
| Content re-checks of those hosts answered since 21 November / refused with HTTP 403 in the whole history (last content refusal 18 November, last link-probe refusal 20 November) | 321 of 321 / 31 of 799 |
| Hugging Face content re-checks answered HTTP 429 (rate limited): since 29 September / since 1 November / since 28 November / this week | 234 of 1,286 / 110 of 785 / 6 of 377 / 0 of 114 |
| Hugging Face link probes answered HTTP 429: since 28 November / this week | 78 of 2,418 / 15 of 783 |
| Hugging Face cards with no successful content fetch in the 14 days to the snapshot | 0 of 116 |
| Hugging Face cards that have minted a version carrying the site's "Run this model with HF Jobs" panel since 4 December | 85 of 116 |
| OpenAI-hosted pages (openai.com, alignment.openai.com) whose markup change (section headings and titles now extracted) minted a version this week, all labelled extraction noise or metadata | 32 of 37 OpenAI-host pairs; 32 of 56 HTML pages so far |
| Changed fingerprints the monitor rejected with reason "cap_exceeded" (rolling 24-hour new-version cap): 19 December / whole history | 4 / 32 |
| Pages ever serving a redirect stub with HTTP 200 (both Palisade reports, A33, A34; marked moved 2026-09-23) / a permanent redirect / a 404 | 2 / 39 / 2 |
| Version pairs that are the tracker's own URL migrations, excluded from change statistics | 65 of 1,024 |
| Days between content re-checks of a document, median / 90th percentile | 6.9 / 12.0 |
| Days from publication to discovery, median: live discoveries (n=272) / found through a citation in another document (n=23) | 1.3 / 16.3 |
| This week's 101 version pairs: page furniture (counters, menus, widgets) / substantive / extraction noise and metadata | 52 / 13 / 36 |
| Pairs ever annotated "extractor drift, not a publisher deletion" by the monitor / of which substantive edits (latest: A155, A156) | 79 / 14 |

- The GPT-6.1 Terra addendum was revised on 14 December between scheduled PDF re-checks on 12 and 18 December; the curation agent stored v1646 out of schedule on 17 December.
- On 19 December four changed fingerprints (Nemotron 3 Super, two Cosmos3 cards, Epoch's InnovationEval) were not stored because the rolling 24-hour cap on new versions was full.
- The monitor's drift annotation was wrong on two of three pairs this week (A155, A156); the third, the Fable 5.2 announcement (v1477→v1694), lost six footnotes in extraction only.

![Link-probe outcome per document and daily run, one row per document grouped by publisher. Grey: monitor outages. Orange: openai.com probes refused, sporadically from mid-August and every probe from 2 October to 20 November. Purple: permanent redirects, mostly the 24 alignment.openai.com pages from 21 November.](figures/fig_heatmap.png)

## Method, caveats and provenance

- Source: a read-only snapshot of the cardtrack database taken 2026-12-20T02:00Z, after the 19 December daily run. Numbers trace to `out/results.json`, `out/standing_figs.json` or queries recorded in `out/RUN_SUMMARY.md`.
- Every consecutive version pair is diffed on extracted text and labelled by the classifier (1,024 pairs; 846 high, 170 medium, 8 low confidence). 65 pairs are the tracker's own URL migrations, excluded. 38 labels carry overrides (hand-corrected labels) verified against the raw captures.
- The safety flag is the classifier's; the ranking rests on diffs read by the model.
- Outage runs are excluded from availability statistics.
- Written by Claude Fable 5.1 without human review.
