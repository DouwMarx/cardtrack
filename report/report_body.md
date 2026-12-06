# Standing report, 5 December 2026 snapshot: Google narrowed a Gemini 4 Hydrogen alignment audit from "all" trajectories to a sample without a note; OpenAI rebuilt its Daybreak cyber-access page

cardtrack is the tracker behind systemcards.org. It watches developers' model and system cards, access policies and independent evaluations. As of the 2026-12-05 snapshot it holds 1,346 versions of 479 documents from 35 publishers. 148 of 771 publisher-side version pairs are substantive edits; 67 carry the safety flag set by the classifier, a language-model sub-agent that labels every diff. A-numbers point to the appendix; v-numbers are version ids. Dates are detection dates, not edit dates. Ranked by consequence for a safety reader:

1. **Google DeepMind's two edited safety reports, neither with a change log** ([Gemini 4 Hydrogen report](https://systemcards.org/docs/google-deepmind-gemini-4-hydrogen-system-card.html), v1218→v1304, A123; [Gemini 4 Argon report](https://systemcards.org/docs/google-deepmind-gemini-4-argon-system-card.html), v834→v901, A77). In Hydrogen's loss-of-control section, "Auditing all post-training trajectories that contributed to Hydrogen's final weights found no alignment faking" became "Auditing sampled post-training trajectories from runs that contributed"; the summary-table row lost "(100% census)" and "No sampling error" became "Sampled rollouts". The finding stands, its coverage claim does not. The edit fell between 17 and 24 November. Argon's edit footnoted that in "a small number of early RL runs" (reinforcement learning) a reward-hacking penalty "did inadvertently take thoughts as input", and dropped "we mitigated as if at CCL regardless" (Critical Capability Level).
2. **Cyber access gating: Anthropic's Cyber Verification Program (CVP), OpenAI's Daybreak, Google's Fairwind** ([CVP help-centre article](https://systemcards.org/docs/anthropic-claude-opus-access-policy.html); [Claude Mythos page](https://systemcards.org/docs/anthropic-claude-mythos-5-1-access-policy.html); [Daybreak page](https://systemcards.org/docs/openai-gpt-5-6-sol-access-policy.html); [Fairwind Program](https://systemcards.org/docs/google-deepmind-gemini-4-argon-access-policy-2.html)). These programmes relax a model's cyber refusals for vetted users: CVP in three tiers, Defense, Red Team and Specialized; Daybreak in two, Blue and Red. None of the four pages keeps a change log. Newest: on 2 December OpenAI rebuilt the Daybreak page (v1335→v1399, A140) as "OpenAI's cybersecurity product suite". The per-model tier matrix is unchanged. The individual FIDO2 hardware-key requirement left the page for an untracked troubleshooting article, the Red tier's stated uses, "proof-of-concept exploit development, exploit-chain validation, penetration testing, and red teaming", became "advanced, authorized security assessments and controlled vulnerability research", and a government application route appeared.
3. **OpenAI system cards revised with notice** ([GPT-6 Astra](https://systemcards.org/docs/openai-gpt-6-astra-system-card.html), A38, A50, A61, A99; [GPT-6.2 Astra and Sol](https://systemcards.org/docs/openai-gpt-6-2-astra-system-card.html), v1225→v1321, A125; [GPT-Live-1.1](https://systemcards.org/docs/openai-gpt-live-1-1-system-card.html), v852→v1307, A124). All ten carry a dated change log. Astra: alignment section renamed and hedged, a plot removed, HealthBench corrected. GPT-6.2: a note says the monitor-evasion metric counts only P0 alerts (immediate security review), not P0.5 (business-hours follow-up). GPT-Live-1.1: API voice model added without an alignment evaluation because it cannot call tools.
4. **GPT-5.5 protein-binding score, five OpenAI documents** ([GPT-5.5 card](https://systemcards.org/docs/openai-gpt-5-5-system-card.html), v8→v387, A19; also A4, A11, A14, A22). The pass@4 row (success within four attempts) of the hard-negative protein-binding evaluation carried the pass@1 value, 0.4%, from 23 April until a change log dated 19 August replaced it with 1.48%.
5. **Claude Fable 5.2 announcement, Anthropic** ([document](https://systemcards.org/docs/anthropic-claude-fable-5-2-access-policy.html), v1121→v1206, A115). A dated "Edit 11 November" withdrew the claim that 1,000 agents formalised Fermat's Last Theorem using "no mathematical references"; they were given 60 statements and 47 proved lemmas.
6. **Numbers changed after publication without a note** ([Inkling 2 Small card](https://systemcards.org/docs/thinking-machines-inkling-2-small-model-card.html), A117, A127; [Gemini 4 Neon post](https://systemcards.org/docs/google-deepmind-gemini-4-neon-access-policy.html), A129). Thinking Machines halved every model's Tax Agent Bench score (Inkling 65.8 to 38.9) and moved two DAYJOB scores (Healthcare 6.4 to 11.2, Finance 14.3 to 13.8); its [Inkling 2 Mini card](https://systemcards.org/docs/thinking-machines-inkling-2-mini-model-card.html) (v1360→v1444, A147) promoted the footnoted 5.4B active-parameter figure to the headline in place of 3.4B. Google's Neon post gained a "Last updated" stamp while its overreach-reduction lower bound moved from 15% to 13%.
7. **Claude Science launch post, Anthropic** ([document](https://systemcards.org/docs/anthropic-claude-access-policy.html), v902→v1466, A148). A changelog dated 3 December says the post was "updated to reflect how to access it and how it works". The rewrite also dropped the blanket guarantee that sensitive datasets "never have to leave the systems they're already on"; local execution is now one option alongside "Anthropic's cloud"; the reviewer agent is no longer "self-correcting".

| Cyber access step (detected) | Page, versions (A-id) | What changed |
|---|---|---|
| 2026-09-14 | Daybreak v466→v563 (A40) | First FAQ entries: reduced refusals on Astra only for Red, not Blue; Red is organisation-only |
| 2026-09-26 | Daybreak v563→v646 (A52) | Tier matrix: Blue gives reduced refusals on GPT-5.5, GPT-5.6 Sol, GPT-6 Sol and Luna; Red adds GPT-5.5-Cyber and Astra; GPT-5.6-Cyber needs separate approval; FIDO2 hardware-key rule |
| 2026-09-29 | CVP article v581→v671 (A57) | Safeguards article "doesn't apply to Claude Opus 5.5 or Sonnet 5.5": no verification route yet for the newest models |
| 2026-10-05 | Daybreak v646→v742 (A63) | Individual setup checklist added; hardware-key rule relaxed (other passkeys may coexist with a FIDO2 key) |
| 2026-10-08 | CVP article v671→v774 (A66); Mythos page v678→v780 (A68) | Three tiers covering Opus 5.5, Sonnet 5.5 and Mythos 5.1; US-only caveat removed |
| 2026-10-18 | Daybreak v742→v869 (A76) | GPT-6.1-Sol and Astra Minor added; the separate-approval row leaves the tier list |
| 2026-10-27 | CVP article v889→v990 (A86) | Approval now needs workspace activation; products interest-only; Google Cloud route requires the Advanced AI Safety Addendum and data sharing |
| 2026-10-28 | Fairwind v835→v1001 (A87) | "Fill in our form" becomes "contact your Cloud account team" |
| 2026-10-31 | Daybreak v869→v1027 (A90) | GPT-6.1 Terra: reduced refusals only when set per request |
| 2026-11-10 | Mythos page v1049→v1116 (A101) | Retitled Mythos 5.2; price cut; Fable 5.1 safeguard specifics dropped |
| 2026-11-15 | CVP article v1045→v1188 (A112) | Mythos 5.2 named in every tier; "Why might an organization not have access?" section deleted; seat caps of 75 (Red Team) and 25 (Specialized) |
| 2026-11-16 | Fairwind v1047→v1193 (A113) | "Gemini 4 Argon" becomes "Gemini for cyber models"; "over 650" becomes "thousands of partners" |
| 2026-11-19 | Daybreak v1027→v1237 (A116) | GPT-5.6 Cyber for all Red organisations; GPT-6 Cyber under separate approval; GPT-6.2 Astra and Sol added; GPT-5.5-Cyber deprecated 2027-02-01 |
| 2026-11-22 | CVP article v1188→v1274 (A121); CVP news post v987→v1269 (A120) | Team plans drop from Red Team and Specialized Access (Enterprise and API only); "constrained products" accepted for Defense Access with data retention on; the post's Specialized tier text rewritten, "Updated November 18, 2026"; operating critical infrastructure "doesn't, by itself, qualify" for Specialized Access |
| 2026-11-26 | Daybreak v1237→v1335 (A126) | Blue users in a Red-approved workspace get reduced refusals on Astra, GPT-6.1 Sol and GPT-6.1 Terra; "Red customers only" FAQ answer removed |
| 2026-12-02 | Daybreak v1335→v1399 (A140) | Browser title "Trusted Access for Cyber overview" becomes "Trusted Access" (raw HTML) and the URL slug changes, redirect seen 1 December; page rebuilt around a Codex plugin (Defense Factory, Red Team); two safeguard tables merged, same per-model tiers; individual FIDO2 setup checklist and its 1 October deadline replaced by a pointer to an untracked troubleshooting article; Responses API values and CLI flags replaced by pointers to their existing guides; Red use cases generalised; "Governments can apply here" added; FAQ: GPT-6.2 Astra needs Red |

![Substantive edits to access-policy pages by detection date: the CVP article and the Daybreak page change roughly every ten days. A black ring marks a change in model coverage.](figures/fig_access_timeline.png)

## Corrections: 32 flagged, 15 numbers with a legible before and after, 8 of those without any note

![Eight of fifteen numeric corrections carry no note (orange); the largest noted ones are OpenAI's and Meta's. Not charted: wording changes (A123, A77, A147).](figures/fig_corrections.png)

| Id | Document | Published | Note in document | Detected |
|---|---|---|---|---|
| A19 | OpenAI GPT-5.5 System Card (same fix in A4, A11, A14, A22) | 2026-04-23 | change log, 2026-08-19 | 2026-08-25 |
| A12 | xAI Grok 4.6 model card | 2026-08-12 | changelog, revision 2026-08-17 | 2026-08-22 |
| A6 | NVIDIA VoiceChat 11B model card | 2026-08-03 | none | 2026-08-20 |
| A2, A18 | inclusionAI Ling-3.0-tiny model card | 2026-08-10 | none | 2026-08-19, 2026-08-25 |
| A42 | Anthropic alignment assessment of cyber incidents | 2026-09-09 | correction note, 2026-09-10 | 2026-09-16 |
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
| A129 | Google DeepMind Gemini 4 Neon announcement | 2026-11-18 | date stamp only | 2026-11-26 |
| A147 | Thinking Machines Inkling 2 Mini model card (headline active parameters 3.4B to 5.4B; both values were already on the page; not in figure) | 2026-11-20 | none | 2026-12-05 |

- The non-numeric corrections change wording: Anthropic's Fermat claim (A115); Redwood's "we argue that this achieves near-maximal safety" became "we speculate" (A74); METR softened "all" production-safeguard vulnerabilities patched to most (A89); Anthropic's Mythos page tests models "in an effort to ensure", not "to ensure", they meet its standards (A78); Google's "all" trajectories became "sampled" (A123). Dated update logs this week: METR (A142) and Anthropic (A148).

## Where edits happen: 104 of 479 tracked documents; access policies most volatile

| Document type | Tracked | With a substantive edit | Substantive edits | Safety-flagged edits |
|---|---|---|---|---|
| Model card | 176 | 58 (+2 since removed, A16, A21) | 80 | 11 |
| Independent evaluation | 113 | 17 | 18 | 11 |
| Other (blogs, incident reports) | 101 | 5 | 5 | 5 |
| Access policy | 40 | 14 | 32 | 27 |
| System card | 38 | 9 | 12 | 12 |
| Addendum | 11 | 1 | 1 | 1 |

- All twelve system-card edits are safety-flagged: OpenAI 10, Google DeepMind 2. Anthropic's 13 tracked system cards and Meta's 3 have no substantive edit.
- Model-card edits are mostly serving recipes, training-content links and licence notes. This week Xiaomi added an AI-training opt-out address to three MiMo cards (A135, A136, A138), after adding "Use Restrictions" sections in November (A96, A97, A104); Thinking Machines added knowledge-cutoff lines to four cards without a note (A141, A145, A146, A147).

![Six to fifteen substantive edits a week since late September; corrections are counted above each bar, monitor outages below. The last bar covers five days.](figures/fig_timeline.png)

## Tracker reliability: no outage since 22 September, no openai.com refusal for 15 days, Hugging Face rate limits moved to link probes

| Measure (whole history unless stated) | Value |
|---|---|
| Runs (some days had several) / monitor outages (every link check errored; last one 22 September) | 122 / 22 |
| Clean runs since the last outage | 78 |
| Documents reachable in every valid probe, of all documents ever probed | 435 of 507 |
| Link probes of OpenAI-hosted pages (all openai.com hosts) answered since 21 November (HTTP 200, 206 or a permanent redirect) | 1,089 of 1,089 |
| Content re-checks of those hosts answered since 21 November / refused with HTTP 403 in the whole history (last refusal 18 November) | 153 of 153 / 31 of 712 |
| Hugging Face content re-checks answered HTTP 429 (rate limited): since 29 September / since 1 November / since 28 November | 232 of 1,055 / 108 of 554 / 0 of 114 |
| Hugging Face link probes answered HTTP 429 since 28 November | 30 of 757 |
| Hugging Face cards with no successful content fetch in the 14 days to the snapshot | 1 of 109 |
| Pages ever serving a redirect stub with HTTP 200 (both Palisade reports, A33, A34; marked moved 2026-09-23) / a permanent redirect / a 404 | 2 / 39 / 2 |
| Version pairs that are the tracker's own URL migrations, excluded from change statistics (24 from the alignment.openai.com move) | 64 of 835 |
| Days between content re-checks of a document, median / 90th percentile | 6.7 / 12.0 |
| Days from publication to discovery, median: all (n=223) / found through a citation in another document (n=21) | 1.3 / 19.7 |
| This week's 84 version pairs: page furniture (counters, menus, widgets) / substantive / other | 64 / 15 / 5 |
| Pairs ever annotated "extractor drift, not a publisher deletion" by the monitor / of which substantive edits (latest: A140) | 75 / 11 |

- Hugging Face added a "Run this model with HF Jobs" block to model pages: it appears in 40 of this week's 70 Hugging Face pairs and minted versions the furniture filter does not yet strip.
- x.ai news pages redirect to spacexsi.com since 1 December; the three Grok model-card PDFs still answer at media.x.ai; the curation agent linked the new site's HTML Grok cards.

![Link-probe outcome per document and daily run. Grey: monitor outages. Orange: every openai.com probe refused, continuously 2 October to 20 November. Purple: permanent redirects, mostly the 24 alignment.openai.com pages from 21 November.](figures/fig_heatmap.png)

## Method, caveats and provenance

- Source: a read-only snapshot of the cardtrack database taken 2026-12-05T06:25Z after the 5 December daily run. Numbers trace to `out/results.json`, `out/standing_figs.json`, the tables above and queries in `out/RUN_SUMMARY.md`.
- Every consecutive version pair is diffed on extracted text and labelled by the classifier (835 pairs; 691 high, 136 medium, 8 low confidence). 64 pairs are the tracker's own URL migrations, excluded. 36 labels carry overrides verified against the raw captures.
- The safety flag is the classifier's; the ranking rests on diffs read by the author. The Daybreak edit (A140) was checked against the raw HTML: at least 49 of the 62 deleted lines longer than 25 characters are absent from the new page, and "FIDO2" no longer occurs in it.
- Outage runs are excluded from availability statistics.
- Written by Claude Fable 5.1 without human review.

## Appendix: every substantive change, A1 to A148

Version ids are `document_versions` rows; summaries are the classifier's text.
