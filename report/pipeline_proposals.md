# Pipeline proposals from the report (evidence-backed, not yet implemented)

All numbers below come from the 2026-09-22 snapshot; the experiments were run read-only against
`data/raw/` in the cardtrack repo. Nothing in the repo was changed.

## 1. Why only 15 % of documents are content-checked per run, and why that can go

The rotation is a design choice, not a rate limit: `config/settings.yaml` sets
`cadence.fingerprint_fraction: 0.15  # ~weekly full coverage of silent updates`, and the fetch budget
(`max_total_fetch_bytes_per_run: 500 MB`) and `max_new_versions_per_run: 30` were sized around it.

What full coverage would cost:

| quantity | value |
|---|---|
| bytes to re-fetch every tracked document once | 376 MB (316 MB of it PDF; largest single file 29 MB) |
| current Phase A wall time (15 % rotation, 44 to 137 MB) | 2 to 6 min |
| current fetch budget per run | 500 MB |
| link probe today | already one Range GET per document per run (HTTP 206) |

So a full daily re-fetch fits inside the existing budget and would take roughly 10 to 15 minutes on a
home connection. Request count does not change at all: the link probe already touches every URL daily;
only the bytes do. The only site that rate-blocks is openai.com (12 of 27 documents saw a 403 at least
once, on 8 of 22 healthy runs, in bursts of 3 or 12), and that is per-request, not per-byte.

Better than brute force: conditional requests. The fetcher sends no `If-None-Match` /
`If-Modified-Since` headers today (grep of `cardtrack/*.py` finds none). Sending the stored ETag or
Last-Modified for each document turns an unchanged PDF into a 304 with zero body bytes; a changed
document costs one full fetch, which is exactly what we want. Fallback for servers without validators:
compare `Content-Length` from the probe with the stored size before downloading.

Consequences: edits are dated to the day (today they lag by up to a re-check interval, 7 days median,
17 days at the 90th percentile); the `max_new_versions_per_run` cap should be raised or made per-day
adaptive, since a template change at Hugging Face can legitimately mint dozens of versions in one day.

## 2. Soft 404s: pages that go quiet behind an HTTP 200 (issue 3)

The two Palisade pages now serve this 751-byte body with status 200:

```html
<title>Redirecting&hellip;</title>
<link rel="canonical" href="https://palisaderesearch.org/research/self-replication">
<script>location="https://palisaderesearch.org/research/self-replication"</script>
<meta http-equiv="refresh" content="0; url=https://palisaderesearch.org/research/self-replication">
<meta name="robots" content="noindex">
<h1>Redirecting&hellip;</h1>
```

Three independent signals, any one of which is enough: `meta http-equiv="refresh"` with a URL,
`link rel="canonical"` pointing to a different host path, and a body under 1 KB where the previous
version was tens of KB. Proposed rule in the monitor, applied to every fetched HTML body:

1. If the body carries a `meta refresh` (or a `rel=canonical` that differs from the canonical URL), treat
   it exactly like a 301: follow once, record `redirect_permanent` with the target, and let the existing
   `moved` status logic run (`canonical_url` move requires same content at the new URL, which holds here).
2. If the extracted text collapses to under 10 % of the previous version's length, record a
   `content_collapsed` outcome and raise it in `updated_docs.json` for the agent, instead of minting a
   silent new version.

Both are a few lines in `monitor.py` / `fetch.py`; the second needs a new `link_checks.outcome` value.

## 3. Footnotes dropped by the extractor (issue 4)

Root cause, verified on the three affected pairs (versions 274, 276, 323): between 9 and 17 August
Anthropic changed the wrapper of its footnote block from
`<div class="page-wrapper">` to `<div class="page-wrapper PostDetail-module-scss-module__UQuRMa__postFooter">`.
trafilatura 2.2.0 discards any element whose class contains "footer", so the whole footnote block is
treated as page chrome. The raw HTML of both versions contains identical footnotes; only the extracted
text differs. No trafilatura setting recovers them (`favor_recall`, `include_comments`,
`include_formatting`, `deduplicate=False` all tested).

Fix that works (tested): neutralise the token before extraction. Renaming `__postFooter` to
`__postfoot`, or stripping class tokens matching `/footer/i` from any element that contains a
descendant whose class matches `/footnote/i`, restores every footnote in all three cases
(extracted length 7,638 to 7,861; 20,762 to 21,095; 12,919 to 13,290 characters).

## 4. The more fundamental problem, and the fence around it

The tracker conflates three things: what the server serves (raw bytes), what the extractor keeps
(text), and what the publisher wrote (content). Versions are minted, fingerprinted and diffed on the
extractor's output alone; 61 % of stored versions and every false "deletion" in the report came from the
two layers the publisher does not control.

The obvious fix, fingerprinting on the full visible text of the raw capture, is wrong, and the current
design is right to avoid it. Boilerplate removal is the noise filter: raw pages carry navigation, related
posts, cookie banners, download counters and build hashes that change on every fetch. Even with the
extractor, 85 % of minted versions were furniture before the pattern filter (settings.yaml), and Hugging
Face pages still flag at 37 % per check today. A raw-text fingerprint would churn on every page and the
bullet-anchored furniture patterns, written against trafilatura output, would all need rewriting.

What survives:

- Keep the extractor as the basis for minting versions.
- Use the raw capture as a second opinion, asymmetrically: when the extracted diff contains a deletion,
  check whether the deleted text is still present in the new raw capture. If it is, record the version as
  extractor drift, not a content change. Cheap, needs no new fingerprint, and would have caught all three
  false deletions in the report.
- Protect known content containers (footnotes, tables, change logs) from the boilerplate remover by an
  allow-list or class-token pre-clean (section 3).
- Classify each diff at mint time and store the category and flags on the version row, so "silent score
  change" and "content collapsed" are queryable fields.

Order of work: fingerprint and extractor fixes first, then daily full coverage with conditional requests
(section 1), then raise or rethink `max_new_versions_per_run`. In that order daily coverage dates edits to
the day at the same request count; in the reverse order it mints furniture faster.

## 5. Additions from the 2026-09-29 edition

- **Soft 404s resolved by the publisher, not the tracker (section 2).** The two Palisade stubs kept
  returning HTTP 200 from 2026-09-06 until 2026-09-23, when Palisade replaced them with real 301s and the
  monitor marked them `moved`. The meta-refresh rule in section 2 would have caught them 17 days earlier.
  After the move the monitor stored the redirect target's content (versions 618, 619) as a new version of
  the old row; these read as "replacement" pairs. Consider re-pointing `canonical_url` on a verified move so
  post-move versions are not diffed against the stub.
- **Suspected footnote drop, same position (section 3), unverified.** anthropic-claude-fable-5-other
  v116 to v629 lost the DJI Tello / consent footnote just before the related-content block. `data/raw/` was
  not readable in the unattended sandbox, so this was reclassified conservatively
  (`classifications/overrides.json`, `"verified": false`); please count footnote markers in the raw
  HTML of 116/629/689. The section 3 pre-clean would settle it at the source.
- **Anthropic date lines and related-posts footers.** 21 of this week's Anthropic version pairs were
  furniture or metadata_minor, mostly a removed publication-date line (apparently a site template change)
  plus the rotating "related content" footer; none substantive. A furniture pattern
  for the related-posts block (or excluding it by container, as for footnotes) would stop these.
- **Run logs are no longer reaching the snapshot.** `logs/` holds no `run-*.log` after 2026-09-22 while the
  database records 9 further runs (three on 2026-09-29). The agent phase of those runs is therefore unknown
  in the report. Either the runner stopped writing the per-run log, or logs moved; `snapshot.sh` copies
  `logs/run-*.log` only.
- **`data/raw/` is not visible to the report runner.** The skill requires checking raw captures for any
  deletion; the unattended sandbox cannot. Either snapshot the raw files needed for new pairs (the
  `raw_path` of both versions of every pair in `pairs/batches/`) into `report/data/raw/`, or mount
  `data/raw` read-only in the sandbox.
- **Access table dropped from OpenAI GPT-5.5 access policy (v647)** at the same time as "(opens in a new
  window)" link-text markers appeared: probably an extractor/markup change (classified extraction_noise,
  low confidence); the raw check above would confirm.
- **107 written versions are missing from `document_versions` (found in the second 2026-09-29 run).**
  The changelog has 346 `new_version` events. Of these, 107 have no row with the same document and content hash,
  and 106 of them predate the 2026-08-31 fingerprint recompute. Only 12 are accounted for by the
  documented Anthropic footnote purge. Unless the deletions are recorded, the pre/post filter comparison
  undercounts the "before" side, and a reader cannot reproduce those diffs from the database. Please record
  purges or dedups in the changelog (for example `action = "purge_version"` with the version id and a reason).
  Alternatively, keep deleted rows with a `purged_at` column. Then `analyze.py` can say what was removed and why.

## 6. Additions from the 2026-10-04 edition

- **Footnote artefacts survive the pre-clean (section 3).** Two stored Anthropic versions still lack
  footnotes that their own raw captures contain: anthropic-claude-fable-5-other v629/v689 (DJI Tello /
  consent footnote, present twice in each raw file, absent from the text) and
  anthropic-claude-opus-4-6-other-2 v630 (two footnotes, present in raw as `<li id="footnote-N">`). Either
  these texts were extracted before the fix and never re-extracted, or the new `footnote-N` list markup
  escapes the pre-clean. Proposal: re-extract both from `data/raw/`, and add these two raw files as
  extractor regression fixtures. Both are recorded as verified overrides.
- **The suspected fable-5-other deletion from the last edition is settled:** extractor artefact, not a
  publisher deletion (raw of v116, v629 and v689 all hold the footnote). `data/raw/` was readable this run
  at the repo path, so the previous "raw not visible" item is resolved for now; `snapshot.sh` still does
  not copy raw files.
- **Palisade extractor drift.** palisade-research-gpt-5-4 v718 and grok-4-0709 v719 dropped the page
  title, "Additional ways to view" and the related-posts list from the extracted text while raw HTML of both
  versions still holds them. The 2026-10-03 run log reports `"extractor_drift": 2`, so the drift detector
  caught both, yet both were still stored as new versions. Consider not minting a version (or tagging it)
  when drift is detected and the raw capture still contains the dropped lines.
- **Host migration lost the outage evidence.** The tracker now runs on a different host (git history around
  2026-10-01). The snapshot has run logs only from 2026-10-02 and a journal with service starts but no
  suspend/resume events, so the report can no longer re-derive why 22 runs were outages; Appendix B now says
  so and cites the previous edition. Proposal: keep `logs/run-*.log` in a persistent location that survives
  host moves (or commit a per-run JSON summary), and export the old host's suspend/resume events once into
  a committed file if the attribution should stay reproducible.
- **Backdated section label (METR, v73 to v725).** METR's red-teaming page gained a section headed
  "Results from the Exercise (added May 2026)"; the page was fingerprinted unchanged at every successful
  content check from 2026-08-09 to 2026-09-29 and changed by 2026-10-03. Not a pipeline issue, but an
  example of why detection dates from a daily full-coverage fetch (section 1) matter for dating edits.
- **Tab panels are skipped by the extractor (new, verified).** Two pairs that earlier editions reported as
  undisclosed publisher deletions are extractor artefacts: openai-gpt-5-6-cyber-other v250 to v482 (the
  Keychain/Chrome-cookie prompt-response table and a customer quote) and openai-gpt-rosalind-access-policy
  v462 to v561 (the "Fourth Eon" launch partner). In both, the newer raw HTML still holds the content
  inside a `role="tabpanel"` element (the panel's class changed between captures, for example from a
  `transition-opacity` class to `class=""`). The extractor should keep every tab panel's text. Both pairs
  are now overrides (`extraction_noise`). Other substantive deletions cited in the report body were
  checked against raw and hold (NVIDIA VoiceChat v317, Gemini Omni v432, Cosmos3 v613/v614, UI-Mate v376,
  Mistral Small 4 v461).

## 7. Additions from the 2026-10-11 edition

- **Hugging Face snippet template minted ~40 furniture versions in one week.** Of the 49 new version pairs
  this week, 41 were page furniture, and 37 of them carry the same Hugging Face-side edit to the
  auto-generated "How to use ... with Transformers" snippet (a `# pip install -U transformers accelerate`
  line, often with `max_new_tokens` 40 to 256), across cards from 13 publishers. Proposal: treat the
  "Instructions to use <repo> with libraries ..." snippet block as furniture in the fingerprint and in the
  monitor's furniture-only classifier (a4706386), as is already done for download counters.
- **Drift annotation on a full rewrite (anthropic-claude-opus-access-policy v671 to v774).** The monitor
  annotated this pair "Extractor drift: 1 line(s) missing from the extracted text are still present in the
  raw capture; not a publisher deletion", but the diff is +63/-34 lines: the article was retitled
  "Cyber Verification Program" and rewritten with three access tiers covering Opus 5.5, Sonnet 5.5 and
  Mythos 5.1. Proposal: only emit the drift summary when the dropped lines are the *whole* diff, never when
  the pair also adds substantive lines.
- **Same-article slug renames read as moves.** The same document's canonical URL started returning 301 on
  2026-10-07 to `.../articles/14604842-cyber-verification-program` (same help-center article id). The
  monitor marked it `moved`, so the report's migration rule would have excluded the pair from
  publisher-change statistics, although the content change is a publisher rewrite. Proposal for the
  monitor: when a 301 target differs only in the slug (same host, same numeric article id), re-point the
  canonical URL and keep the status `active`. The report now exempts such same-article slug renames from
  the migration rule (`_same_article` in analyze.py), which restores this pair to Appendix A.
- **openai.com now refuses every link check.** Since 2026-10-02 every valid link check on openai.com (13
  documents) returned 403 (help.openai.com's one document too), while all 16 content re-fetches of the same
  openai.com pages in that period succeeded, and deploymentsafety.openai.com was never blocked. That points
  at the link probe's request (a Range GET) rather than the host IP, though it is not proven. 1 October, already on the
  server host, was all-ok. Proposal: send the link probe with the same client and headers as the content
  fetcher (or fall back to it on 403) before counting a 403, and record the fetch client in each run log.
- **Teaser-only versions were purged without a changelog record.** The derived-layer rebuild after
  a4706386 removed 10 classified versions (all Anthropic "Related content" rotations) from
  `document_versions`, while the changelog still records them as written; 120 changelog `new_version` rows
  no longer have a stored version. Proposal: log a `version_purged` changelog action with the reason when a
  rebuild deletes versions, so the report can attribute missing versions instead of calling them unrecorded.

## 8. Additions from 2026-10-18

- **The Hugging Face snippet template is still minting furniture versions.** Of the 52 new version pairs
  this week, 34 were page furniture. 21 pairs fetched since 10 October carry the same
  `# pip install -U transformers accelerate` / `max_new_tokens` edit to the auto-generated snippet (see §7).
  Classifiers also label it inconsistently: one card (tencent-hunyuan-hy3 v840) got `metadata_minor` and
  was overridden to furniture. The §7 proposal still stands.
- **The drift annotation hid a substantive extension (epoch-ai-gpt-5-6-terra-independent-eval v556 to v804).**
  The monitor's summary was "Extractor drift: 6 line(s) missing ... not a publisher deletion", but the
  pair adds a new appendix with fitted latencies for GPT-6 Sol and GPT-6.1 Sol. The "missing" lines were
  appendix headings that had been reformatted ("B." to "Appendix B."). This is the second case after
  anthropic-claude-opus-access-policy v774 (§7). Same proposal: emit the drift summary only when the
  dropped lines are the whole diff.
- **The "Related content" teaser block is still in the stored text of new Anthropic captures.** The text
  of anthropic-claude-mythos-preview-other-10 v794 and v861 both contain the block, and the v861 diff
  rotates three teasers alongside a real dated correction. If the 5 October rebuild was meant to strip
  the block from newly extracted text too, it is not doing so for this page's markup. Proposal: check
  the teaser-stripping selector against the current anthropic.com news/research templates.

## 9. Additions from 2026-10-25

- **An anthropic.com template change broke extraction on 26 pages in four days (verified).** Between
  2026-10-21 and 2026-10-24, 26 of 29 new Anthropic version pairs were extractor artefacts. The extracted text
  started including section headings, but dropped the article title, the footnote block (12 pages now
  store footnote-less versions; the raw HTML of every one still holds the footnotes, and in the two pages counted,
  the word "footnote" now occurs 3.4 and 6 times as often in the raw HTML), whole tables that are now built from `div`
  elements (anthropic-claude-fable-5-addendum-3 v934 lost its classifier and CJS scoring tables;
  anthropic-claude-mythos-preview-other-3 v924 its four tables), code listings (opus-4-6-other-5 v916)
  and in one case a body paragraph with evaluation numbers (anthropic-claude-mythos-preview-other-7 v933).
  Two sub-agents labelled such losses `content_minor`. All were checked against `data/raw/` and recorded
  as verified overrides. The section 3 pre-clean no longer covers the current markup. Proposal: add
  v910/v911/v922/v934 raw files as extractor regression fixtures and re-extract the affected pages. The
  asymmetric raw check in section 4 would have stopped all 26 from being minted as new versions.
- **The same table loss outside Anthropic.** epoch-ai-glm-5-3-independent-eval v951 lost its entire Cyber
  ECI score table (61 lines) from the extracted text while the raw HTML kept it, so this is not specific to
  one publisher's template.
- **Drift annotations undercount, and fire on substantive pairs (third case).** The monitor's
  "Extractor drift: N line(s) missing" summaries this week said "1 line" for v951 (61 table rows lost) and
  v934 (2 lines claimed, about 40 lost). They also fired on anthropic-claude-mythos-5-1-access-policy v904, which
  carries a real publisher edit: "to ensure" became "in an effort to ensure" in the page's safety-testing
  sentence. This is the third case after v774 and v804 (sections 7 and 8). Proposal: count every dropped
  line, not just the first matching block, and emit the drift summary only when the dropped lines are the
  whole diff.
- **Report-runner note.** `report/data/docs.sqlite` is a 0-byte stray file (dated 2026-10-11) next to
  the real `docs.sqlite.snapshot`. The scripts read the latter, but ad-hoc queries against the former silently
  see an empty database. `snapshot.sh` could delete the stray file.

## 10. Additions from 2026-10-28

- **Raw captures since 2 October are not on the briefing host.** 293 of the 890 stored versions
  (every version fetched since 2026-10-02, 54 of them this window) have no file at their `raw_path`
  under `data/raw/` on the machine that runs the report, although `data/text/` is complete. The
  skill's "check the raw capture before believing a deletion" step therefore cannot run for any pair
  minted on the server. This edition relied on the monitor's own fetch-time check instead. Proposal:
  have `snapshot.sh` pull `data/raw/` from the tracker host (it is 565 MB today), or have the monitor
  store its raw-check verdict per dropped line so the report can audit it without the bytes.
- **Drift annotation on a substantive pair, fourth case.** google-deepmind-gemini-4-argon-access-policy-2
  v835 to v1001 carries "Extractor drift: 1 line(s) missing ... not a publisher deletion", and the dropped
  subheading is indeed drift, but the same diff replaces "fill in our form" with "contact your Cloud
  account team" in the Fairwind access route. Same proposal as sections 7 to 9: emit the drift summary
  only when the dropped lines are the whole diff.
- **Hugging Face eval-widget rows still mint most versions.** 25 of the 44 pairs this window are HF
  chrome: download counters and leaderboard widget rows. In 15 of those 25 diffs an added line is a
  Terminal-Bench 2.0/2.1 widget row (Kimi K2.5/K2.7, DeepSeek V4.1, GLM-5.x, Nemotron 3, Step 3.5/5,
  Hy3/Hy4, MiMo, Ling 3.1), i.e. one leaderboard's arrival minted versions across publishers. The
  furniture fingerprint ignores the counters but not the widget rows. Proposal (restated): strip the "Evaluation results" sidebar block, or any line ending in
  "leaderboard <number>", before fingerprinting.
- **anthropic.com title and testimonial drift continues.** Four pages re-fetched 25 to 27 October
  (v963, v968, v969, v987) lost the article title line and, on two, the customer or researcher
  testimonial blocks from the extracted text; the monitor's raw check attributed all four to the
  extractor. Section 9's regression-fixture proposal covers this.

## 11. Additions from 2026-11-01

- **Raw captures are back on the briefing host.** 908 of 909 stored versions have their `raw_path` file
  under `data/raw/` (section 10 reported 293 missing). The one gap is v1011, the Fangcun AI PDF a
  maintainer added by hand on 2026-10-28 from another machine. Proposal: have the manual `add` path
  copy the capture into `data/raw/` like the monitor does, or have `snapshot.sh` report the count of
  missing raw files so the briefing can say so.
- **The anthropic.com div-table change now hits the threat-intelligence report (verified).** v549 to v1013 of
  anthropic-claude-opus-other: 32 `<table>` elements in the old raw HTML, 0 in the new, 32 `role="table"`
  divs instead. The extracted text lost every indicator-of-compromise table and list (236 removed lines
  over 40 characters with no counterpart in the new extraction), while the page is unchanged. Three more
  Frontier Red Team pages (v1012, v1014, v1015) lost footnotes and code listings the same day. All four
  were checked against `data/raw/` and recorded as overrides. Same proposal as section 9: extract
  `role="table"` grids and the new footnote markup; add v1013 as a regression fixture.
- **Drift annotation undercounts and misses footnote-only losses (fifth and sixth case).** The monitor's
  note said 73 lines for v1013 (236 lost) and 23 for v1014 (29 lost); v1012 and v1015, which lost only
  footnotes and furniture, got no note at all, so a reader of the document page sees the footnotes
  vanish with no explanation. Proposal (restated): count every dropped line, and emit the note whenever
  all dropped lines are found in the new raw capture, not only when a threshold is met.
- **Errata published as separate pages are invisible to version tracking.** SecureBio's erratum to its
  GPT-6 Astra pre-release testing report (WCB 61.6% run with web search enabled, corrected to 59.2%)
  lives at a new URL; the curation agent recorded it as a `related_urls` entry of kind `other`
  (changelog 2026-10-31T06:23:15Z, document 312). The tracked Substack copy has one stored version. The
  briefing could only quote the agent's justification text. Proposal: add a `related_urls` kind
  `erratum`, store a capture of such pages, and surface them in the daily run summary so the briefing
  can read the erratum itself.
- **Link probe blocked while the content fetch succeeds, on the same page.** help.openai.com's Daybreak
  page returned 403 to the link probe on every run since 2026-10-28, yet the 2026-10-31 content fetch
  got HTTP 200 and stored v1027 (the GPT-6.1 Terra edit in the lead). openai.com shows the same pattern
  (58 content fetches with 200 against 7 with 403 during the 30-day probe-blocked streak). Proposal: let
  a successful content fetch count as a reachability observation for that run, so the heatmap does not
  paint pages red that the tracker is in fact reading.
- **Report-runner note.** `edition.py` carried a hand-edited `LAST_EDITION_SNAPSHOT`; it now reads
  `published/meta.json` and falls back to the constant. The previous edition's `appendix_changes.md`
  header row starts on line 3 of the file, not line 4; this edition's first HTML build failed on that.

## 12. Additions from 2026-11-08

- **Hugging Face rate-limits the content re-fetch (HTTP 429), and it is getting worse.** The first 429 was on
  2026-09-29; this window 46 of 100 Hugging Face content re-fetches (fingerprint checks) were refused and 44 of
  the 98 active Hugging Face cards had no successful content check in seven runs. `fetch.py` retries once after
  `Retry-After`, clamped to 15 s (`MAX_RETRY_DELAY_SECONDS`); `link_checks` stores only the status after that
  retry, so a 429 row means both attempts were refused. Two changed fingerprints were then lost: the monitor saw a
  change on `stepfun-ai/Step-5-Preview` (2026-11-04) and `meta-models/Muse-Glimmer-30B` (2026-11-06), proposed
  a `new_version`, and the validator rejected both with `document_retrievable=false: HTTP 429`. Proposals: (a)
  spread Hugging Face re-fetches across the run (or across runs) instead of fetching the day's rotation in one
  burst, and honour `Retry-After` with more than one retry; (b) when the validator's re-fetch is rate limited,
  keep the monitor's capture (it already has the bytes) rather than rejecting the version; (c) count 429 as a
  distinct outcome in the run summary, since `blocked` currently lumps it with 403.
- **openai.com now refuses the content fetch too.** The previous edition reported that the probe was blocked
  but content re-fetches succeeded (58 HTTP 200 against 7 HTTP 403 from 2 to 31 October). This window 14 of 16
  openai.com and help.openai.com content re-fetches got 403, and the run logs say the agent's own fetcher was
  refused on 2 and 3 November but got through on 1, 5 and 7 November. The last successful read of the 16
  probe-blocked pages is 4 to 14 days old; two openai.com posts added in mid-October have had no successful re-check since. The section 7
  proposal (same client and headers for probe and fetch, record the client in the run log) stands; add: record
  which client succeeded per fetch so the block can be attributed to the fingerprint or to the IP.
- **Drift annotation on a substantive pair, seventh case, and this one is a correction notice.** The monitor
  annotated securebio-gpt-6-astra-independent-eval v569 to v1030 "Extractor drift: 1 line(s) missing ... not a
  publisher deletion". The one missing line is the removed PDF link; the same diff adds a dated "Correction
  (October 2026)" banner and changes the WCB score in the body from 61.6% to 59.2%. A reader of the document
  page is told the opposite of what happened. Same proposal as sections 7 to 10: emit the note only when the
  dropped lines are the whole diff.
- **Drift annotation undercounts again (anthropic-claude-opus-other v1013 to v1058).** The note said 368 lines;
  the diff removes 649, and at least 273 of the 314 removed lines over 40 characters are verbatim in the new raw
  HTML. This time the table markup did not change (both captures hold 32 `role="table"` grids and no `<table>`);
  the page's CSS-module class names were renamed (`Body-module-scss-module__PA4F1q__reading-column` to
  `PA4F1q_reading-column`), and the extractor keeps different blocks under the new names. So the extractor's
  output depends on class-name tokens; the regression-fixture proposal in sections 9 and 11 should include
  v1013 and v1058 as a pair that must extract identically.
- **A publisher deletion the pipeline stored without a note.** anthropic-claude-mythos-5-other-4 v954 to v1078
  removed one sentence from the UK AISI incident assessment (verified against both raw captures: present in v954,
  absent from v1078, no correction note). It turned out to be a copy-edit (a garbled duplicate; the claim survives
  elsewhere on the page), but the monitor could not have told a reader either way: the raw check only fires on
  dropped lines that *are* in the new raw, so a dropped line that is *not* in the new raw, the interesting case, gets
  no annotation at all. Proposal: when a removed line of body text is absent from the new raw capture, annotate the
  version "line removed by publisher" so the document page shows it.
- **Report-runner note.** `report/edition_refetch.py` (new) writes `out/figures/fig_refetch.png` and
  `out/refetch.json` from `link_checks`; it needs `out/results.json` and `out/edition.json` first.
  `pairs/batches/` held 42 pairs in 9 batches this week; batch sizes of 1, 1, 1, 6, 7, 6, 7, 7, 6 mean three
  sub-agents did one record each, so the batching could pack small batches together.

## 13. Additions from 2026-11-15 (first standing report over the whole history)

- **Drift annotation wrong on both pairs that carried it this week.** The monitor annotated
  thinking-machines-inkling-2-small-model-card v1073 to v1163 and nvidia-nemotron-3-5-super-vl-model-card
  v856 to v1138 "Extractor drift: 1 line(s) missing from the extracted text are still present in the raw
  capture; not a publisher deletion". The Inkling diff is the card's open-weights revision (Apache 2.0 licence,
  about 20 new benchmark rows, several revised scores, a new "no material uplift" conclusion), verified in both
  raw captures; the Nemotron diff rewrites the serving section (SGLang recipes, draft-token counts). That is the
  eighth and ninth substantive pair with a "not a publisher deletion" note. Same proposal as sections 7 to 12:
  emit the note only when the dropped lines are the whole diff, or phrase it as "one dropped line is an
  extractor artefact" so it does not characterise the rest of the change.
- **Four openai.com pages blocked from their first probe.** openai-gpt-5-6-cyber-access-policy,
  openai-gpt-6-cyber-other, openai-gpt-6-astra-cyber-other and openai-gpt-6-astra-other-6 were added on
  12 November (the agent's fetch succeeded) and every link probe since has returned HTTP 403, taking the
  blocked count from 16 to 20. The probe/fetch client mismatch proposal (sections 7 and 12) stands.
- **Hugging Face HTTP 429 share keeps rising**: 82 of 206 content re-checks since 1 November (40%), against
  206 of 707 since the first 429 on 29 September (29%). 10 of 98 Hugging Face cards had no successful content
  fetch in the 14 days before the snapshot. Honouring Retry-After or spacing Hugging Face re-checks across the
  run would recover most of these; the fetcher currently retries once after at most 15 s.
- **Batch packing.** `pairs/batches/` held 57 pairs in 9 batches sized 1, 4, 6, 7, 7, 8, 8, 8, 8; one
  sub-agent classified a single record. Packing to a minimum of 5 per batch would save sub-agent overhead.
- **Report-runner note.** The window helpers were removed on 2026-11-09; `report/standing_figs.py` (new) draws
  the three whole-history figures the standing report uses (`fig_timeline`, `fig_corrections`,
  `fig_edits_by_doc`) from `out/results.json` and writes `out/standing_figs.json`. It runs after
  `run.sh analyze`. The corrections list inside it is hand-curated from diffs read during the run and must be
  extended by the report agent when new numeric corrections appear.

## 14. Additions from 2026-11-22 (standing report, snapshot 2026-11-22T02:00Z)

- **Drift annotation wrong on three of the seven pairs that carried it this week.** The monitor annotated
  openai-gpt-5-6-sol-access-policy v1027 to v1237 "Extractor drift: 1 line(s) missing ... not a publisher
  deletion"; the diff rewrites the Daybreak Red tier (GPT-5.6 Cyber for every Red organisation, GPT-6 Cyber
  under separate approval, GPT-6.2 Astra and Sol added, GPT-5.5-Cyber deprecated 2027-02-01). That is the tenth
  substantive pair with a "not a publisher deletion" note, and the second time on this page (v671 to v774 in
  October). meta-muse-other v822 to v1180 was annotated "7 line(s) missing"; one of the removed lines, the
  sentence "(You can reach us at muse-security@meta.com.)", is in the raw HTML of v822 (4 occurrences) and absent
  from v1180, so it is a publisher deletion the note denied. anthropic-claude-opus-5-5-other v941 to v1224 was
  annotated "1 line(s) missing" although the diff only adds a byline. Same proposal as sections 7 to 13: emit the
  note only when the dropped lines are the whole diff, and only when every dropped line is in the new raw.
- **openai.com answered the probe again on 2026-11-21.** Every openai.com link probe returned HTTP 403 on each
  of the 50 days from 2 October to 20 November; on 21 November all 21 openai.com pages and the help.openai.com
  page answered HTTP 206, and 20 of 21 content re-checks of those hosts since 15 November succeeded. Whether
  OpenAI changed its edge rules or the tracker's exit address changed is not recorded; the section 7 and 12
  proposal (record client and exit address per fetch) would settle it next time.
- **alignment.openai.com moved to openai.com/safety-alignment on 2026-11-21.** All 24 tracked pages
  (23 misalignment reports and the "How we detect frontier model misalignment" post) returned a permanent
  redirect and were marked moved the same day; the redirect targets keep the path, so the follow-up is a
  canonical_url update, not a re-add. 22 of the reports had gained training-data canary strings between 9 and
  18 November (14 pairs this week), which the classifier labels metadata_minor; a dedicated furniture rule for
  the five-line canary block would keep these out of the pair batches.
- **Hugging Face 429 share fell this week**: 16 of 113 content re-checks since 15 November (14%), against 98 of
  319 since 1 November (31%). 9 of 104 Hugging Face cards still had no successful content fetch in the 14 days
  before the snapshot. The Retry-After proposal (section 13) stands.
- **Silent rescoring on thinkingmachines.ai, second week running.** Inkling 2 Small v1163 to v1239 changes the
  whole Tax Agent Bench row for 13 models and adds a "bash only" qualifier to SWE-bench Multilingual, with no
  note; the card had already revised several scores without a note in the open-weights revision (A109). A
  publisher-level "edits without notice" counter on the document page would surface this pattern.
- **Batch packing.** `pairs/batches/` held 71 pairs in 9 batches sized 1, 3, 6, 7, 10, 11, 11, 11, 11; one
  sub-agent classified a single record. Packing to a minimum of 5 per batch would save sub-agent overhead
  (same as section 13).
- **Report-runner note.** `standing_figs.py` now also draws `fig_access_timeline.png` (every substantive edit to
  an access-policy page by detection date) and records the rows in `out/standing_figs.json`; the corrections
  list gained A117. `out/scratch/rawcheck_1122.py` is this run's raw-capture check; `out/scratch/assemble.py`
  concatenates `report_body.md` and `out/tables/appendix_changes.md` into `report.md`.

## 15. Additions from 2026-11-29 (standing report, snapshot 2026-11-29T02:00Z)

- **A 4,545-line PDF diff hid a three-place content change.** google-deepmind-gemini-4-hydrogen-system-card v1218 to
  v1304: the v1218 extraction carries a zero-width space (U+200B) between every pair of words and different line
  wrapping; v1304 has neither, so the pair_builder diff replaces every line. Stripping all whitespace and comparing
  token streams leaves eight differences, three of which narrow the alignment-faking audit from "all post-training
  trajectories ... 100% census, no sampling error" to "sampled post-training trajectories" (no revision note in the
  PDF; now A123 in the report). Proposals: (a) normalise U+200B and soft hyphens in `extract` before fingerprinting
  and before diffing, so a renderer change does not look like a rewrite; (b) when a diff replaces more than, say, 80%
  of lines, also emit a whitespace-insensitive word diff next to it in `pairs/diffs/`, which is what the classifier
  sub-agent ended up computing by hand; (c) record whether the PDF bytes changed (they did here: 6,351,039 to
  6,960,977 bytes, new content hash) so a reader can tell a publisher re-render from an extractor change.
- **Drift annotation wrong on one of the 25 pairs that carried it this week.** nvidia-nemotron-labs-audio-visual-
  flamingo-model-card v1201 to v1289 was annotated "Extractor drift: 3 line(s) missing ... not a publisher deletion";
  the diff rewrites the usage section for a new Transformers API (A122). Eleventh substantive pair with the note. The
  other 24 notes sat on non-substantive pairs, 20 of them the alignment.openai.com pages (below). Same proposal as
  sections 7 to 14.
- **alignment.openai.com pages after the move.** The 24 pages marked `moved` on 2026-11-21 still carry the old
  canonical_url; the content re-check follows the redirect, so new versions are captured from openai.com/safety-
  alignment and diffed against alignment.openai.com captures. analyze.py already treats a status_change to `moved`
  inside the interval as a tracker migration (64 migration pairs now, 24 from this move), so the change statistics are
  clean, but the per-document pages show a large "edit" that is a host change. Two observations from the diffs:
  the new template replaced "Report updated" with "First posted / Last updated" lines (publisher-side, trivial), and on
  "How we detect frontier model misalignment" (v1043 to v1273) the two monitor-recall tables (79.6% real-incident
  recall for Security L2 immediate escalation, the Luna/Terra/Sol comparison) disappear from the extracted text while
  the raw HTML still holds them as `<table>` rows whose cells are `<span class="g8Zp9q_metric" style="--metric-value:
  79.6%...">79.6%</span>` bars (eight occurrences of "79.6" in v1273). rawcheck_1129.py missed this because it searches
  for whole extracted lines, which the new markup splits. Proposals: update canonical_url for the 24 pages so the next
  pair is like-for-like; add v1043/v1273 to the table-extraction regression fixture (sections 9 to 11), since this is
  the third site whose tables the extractor drops after a markup change.
- **Docs-template redesigns read as licence changes.** docs.mistral.ai redesigned its model-card template on
  2026-11-28 (mistral-small-4 v1363, leanstral-1-5 v1355, leanstral v1356); the old extractions are 250 to 310
  characters (the page is JavaScript-rendered) and the new ones show an "Apache 2.0" label. Two sub-agents set
  license_change; overrides clear it because no licence text existed before to compare against. Proposal: the
  docs.mistral.ai fetch should render JavaScript or use the site's JSON, as the 300-character captures carry almost
  none of the card.
- **A "coming soon" safety report took a citation lead to find.** google-deepmind-gemini-4-neon-model-card (added
  2026-11-19) said the Safety & Security Report "will be available in the coming days"; the report was added on
  2026-11-26 from a `citation` lead, the same day the card's placeholders became links (A128). Proposal: when an
  extraction contains "coming soon" / "will be available" next to "report" or "model card", register a watch
  candidate for the sibling document so it is found by the daily run rather than by a citation weeks later (citation
  leads have a median discovery lag of 19.7 days).
- **Hugging Face 429 share fell again**: 10 of 121 content re-checks since 22 November (8%), against 108 of 440
  since 1 November (25%). 8 of 108 Hugging Face cards had no successful content fetch in the 14 days before the
  snapshot (baidu ERNIE and inclusionAI LingSante cards took most of the 429s this week). The Retry-After proposal
  (sections 12 and 13) stands.
- **openai.com answered every probe for eight runs (21 to 28 November)**: 574 of 574 link probes and 79 of 79
  content re-checks. Still no record of client or exit address per fetch (sections 7 and 12), so the 50-day block
  cannot be attributed.
- **Batch packing.** `pairs/batches/` held 96 pairs in 9 batches sized 1, 8, 13, 13, 13, 12, 12, 13, 11; one
  sub-agent classified a single record (the Hydrogen PDF, which was the hardest one, so the split was lucky rather
  than designed). Packing by diff size would be better than packing by count.
- **Report-runner note.** `standing_figs.py` corrections list gained A127 (Inkling 2 Small DAYJOB Healthcare 6.4 to
  11.2, no note) and A129 (Gemini 4 Neon overreach lower bound 15 to 13, date stamp only). `out/scratch/rawcheck_1129.py`
  is this run's raw-capture check. The edition title no longer lists the GPT-5.5 protein-binding correction (it is
  lead item 4); the word cap forced the cut.

## 16. Additions from 2026-12-06 (standing report, snapshot 2026-12-05T06:25Z)

- **Drift annotation wrong on the only pair that carried it this week.** openai-gpt-5-6-sol-access-policy v1335 to
  v1399 was annotated "Extractor drift: 2 line(s) missing from the extracted text are still present in the raw
  capture; not a publisher deletion". `out/scratch/rawcheck_1206.py`: 49 of the 62 deleted lines longer than 25
  characters are absent from the new raw HTML by the lenient fragment test (61 by a strict whole-line test), "FIDO2" no longer occurs anywhere on the page, and the `<title>` changed
  from "Trusted Access for Cyber overview" to "Trusted Access". Eleventh substantive publisher pair with the note (75 pairs ever
  carried it; the twelfth, anthropic-claude-opus-4-6-other-6 v888, is overridden to extraction noise; A140 in the report), the third time on this page. Same proposal as sections 7 to 15: emit the note only
  when the dropped lines are the whole diff and every dropped line is in the new raw.
- **Hugging Face "Run this model with HF Jobs" block.** 40 of this week's 70 Hugging Face pairs show a new
  11-line block ("Run this model with HF Jobs ... Fine-tune on my dataset ... Quantize for lower memory use") plus
  "- Inference / - HuggingChat" menu lines; all 40 were furniture, and 64 of the week's 84 pairs were furniture overall.
  friction.jsonl noted the same on 2026-11-30 and 2026-12-05. Proposal: add the block to the fingerprint ignore
  patterns (anchor on "Run this model with HF Jobs" through the last "Run `hf jobs --help` first" line) before the
  rest of the Hugging Face corpus rolls over; at the 15% rotation the remaining ~40 cards will mint a version each
  over the next week.
- **Same-article slug renames are marked `moved`.** help.openai.com renamed the Daybreak article's slug with its title
  (article id 20001258 unchanged) and the monitor set status `moved` on 2026-12-01, as it did for the
  support.claude.com CVP article on 2026-10-07. analyze.py already treats both as slug renames (`n_slug_rename_moves`
  = 2) so the pairs count as publisher edits, but the document rows now say `moved` for live pages and the heatmap
  paints them purple. Proposal: when the redirect target differs only in the slug after a numeric article id, update
  canonical_url in place and keep the status `active`.
- **x.ai became spacexsi.com.** x.ai/news/biosafety-at-the-frontier permanently redirects to
  spacexsi.com/news/biosafety-at-the-frontier (first seen 2026-12-01; marked moved); the three Grok model-card PDFs
  still answer at media.x.ai. The curation agent recorded HTML editions of the Grok 4.5, 4.6 and 4.7 cards at
  spacexsi.com/safety/model-cards/ as `web_version` related URLs. config/sources.yaml still lists x.ai/news and
  x.ai/safety as the xai indexes; both should be checked for redirects and spacexsi.com/safety added, otherwise new
  Grok cards will arrive by web search only.
- **Rate limiting moved from content re-checks to link probes.** Hugging Face answered HTTP 429 to 0 of 114
  content re-checks since 28 November but to 30 of 757 link probes (the Range GET); 1 of 109 cards had no successful
  content fetch in the 14 days before the snapshot (8 of 108 last week). The Phase A agent escalated Hy4, Hy4-flash
  and two ERNIE cards as blocked on 429 streaks of up to 6 while its own fetch got HTTP 200 each day. The Retry-After
  proposal (sections 12 and 13) stands; the escalation rule should also require the content re-check to fail.
- **Two OpenAI access-policy posts and MedGemma 2 reached the corpus by web search only** (friction 2026-12-04): the
  AWS re:Invent partnership post (GPT-6 Cyber on Bedrock), "Daybreak models are now available on AWS" (published
  2026-08-11, found 2026-12-04) and the MedGemma 2 card on developers.google.com, none of them on a watched index.
  Proposal: add openai.com/index (full listing, not the top of page) and developers.google.com/health-ai-developer-
  foundations to the index set.
- **Extraction now captures the Fable 5.1 testimonial carousel.** anthropic-claude-fable-5-1-access-policy v676 to
  v1463 adds 22 quote lines that the earlier extraction rendered as "1 of 22"; both raw captures contain the quotes
  (`rawcheck_1206.py`), so the sub-agent's `extraction_noise` label is right. The same carousel exists on the Fable 5.2
  page; expect one more such pair.
- **openai.com answered every probe for 15 runs (21 November to 5 December)**: 1,089 of 1,089 link probes and 153
  of 153 content re-checks. Still no per-fetch client or exit-address record (sections 7 and 12).
- **Batch packing** was even this week: 84 pairs in 9 batches sized 6, 9, 9, 10, 9, 11, 11, 9, 10.
- **Report-runner note.** `standing_figs.py` corrections list gained A147 (Inkling 2 Mini headline active parameters
  3.4B to 5.4B, footnote value promoted, no note) and `fig_timeline` now labels every second week. The lead gained item
  7 (Claude Science data-locality wording, dated changelog) and the Daybreak rewrite joined item 2 and the cyber table.

## 17. Additions from 2026-12-13 (standing report, snapshot 2026-12-13T02:00Z after the 12 December run)

- **Drift annotation wrong on the only pair that carried it this week, the Daybreak page again.** openai-gpt-5-6-sol-
  access-policy v1399 to v1517 was annotated "Extractor drift: 1 line(s) missing from the extracted text are still
  present in the raw capture; not a publisher deletion". `out/scratch/rawcheck_1213.py`: 3 of the 5 deleted lines are
  absent from the new raw HTML and 14 of the 19 added lines are absent from the old one; the page's application
  section was rewritten (individual Blue approval is Codex-only, Red via account director; A149 in the report).
  Twelfth substantive publisher pair carrying the note (76 versions ever carried it), the fourth time on this page.
  Same proposal as sections 7 to 16: emit the note only when the dropped lines are the whole diff and every dropped
  line is in the new raw.
- **Hugging Face "Run this model with HF Jobs" block, week two.** 45 of this week's 74 Hugging Face pairs carry the
  block; 84 of the 111 tracked Hugging Face cards have now minted a version for it since 4 December, all furniture.
  The remaining 27 will roll over next week unless the fingerprint ignore list gains the block (section 16).
- **Anthropic testimonial carousel, second page.** anthropic-claude-fable-5-2-access-policy v1206 to v1477 adds the 22
  quotes that section 16 predicted; both raw captures hold them (`rawcheck_1213.py`), override added. The classifier
  labelled it content_minor and called the silent additions notable, which is the wrong reading: the quotes were on the
  page all along, the extractor only now sees them. The friction log had already read and skipped it on 2026-12-06.
- **docs.mistral.ai table capture is unstable.** mistral-leanstral-1-5-model-card v1355 to v1542: the extracted text
  lost the spec table (licence, parameters, context) while the raw capture of v1542 still contains every cell. The
  classifier set license_change on the deletion; override added. Third docs.mistral.ai artefact in three weeks
  (section 15); the fetch should render JavaScript or read the site's JSON.
- **Template churn minted eight non-change versions.** Apollo Research re-cased its titles and changed the date format
  in its "More papers" footer (5 pairs, furniture or metadata_minor); openai.com/index pages now put the page title
  and subtitle at the top of the extracted text (3 pairs, extraction_noise). If the openai.com change is the
  extractor's, the other 21 tracked openai.com/index pages will each mint a version at their next re-check; if it is
  the site's, the same. Either way the furniture filter should ignore a leading title line that equals the <title>.
- **Discovery gaps this week.** Five of the 23 added documents were published more than two weeks before discovery:
  METR's pre-deployment evaluation summaries of Claude Mythos 5, 5.1 and 5.2 (June, September, November; metr.org/blog
  is a configured index, so these should have been seen on publication), Amazon's Nova 2.0 Lite Frontier Model Safety
  Framework evaluation (arXiv, 2026-01-27, web search), and MiniMax's cryptanalysis post (2026-11-20; minimax.io/news
  is client-rendered and minimax.io/blog is not an index). Step 5 (StepFun, API-only) took 10 days. Proposals: add
  metr.org/notes and minimax.io/blog as indexes; add docs.aws.amazon.com/ai/responsible-ai as an Amazon index (Amazon
  has 3 documents, all found by search); check why the three METR blog posts were missed by index_diff.
- **"No successful content fetch in 14 days" counts new cards.** The two Hugging Face cards without a successful
  re-check in the 14 days to the snapshot (Ling-3.2-flash, Amazon Ergo) were both added this week and simply have not
  been re-checked yet. The report states this; the metric should exclude documents younger than the window.
- **Batch packing** was even: 88 pairs in 9 batches sized 10, 11, 11, 11, 9, 9, 9, 9, 9.
- **Report-runner note.** The lead gained item 7 (Epoch AI's InnovationEval contamination note, A152, which retires an
  AI R&D measure for post-August-2026 models) and the cyber-access table gained A149 and A151. No new numeric
  correction, so `standing_figs.py` is unchanged. `out/scratch/rawcheck_1213.py` is this run's raw-capture check.

## 18. Additions from 2026-12-20 (standing report, snapshot 2026-12-20T02:00Z after the 19 December run)

- **In-place PDF revision missed by the re-check cadence.** The GPT-6.1 Terra addendum PDF gained a 15-page Skydive
  appendix on 2026-12-14 (dated change log). Scheduled content re-checks of that PDF fell on 12 and 18 December, so
  Phase A stored nothing; the curation agent captured v1646 by hand on 17 December (friction 2026-12-17, "revision-
  capture gap"). The 18 December re-check then compared against v1646 and reported "unchanged". With a median
  re-check gap of 6.9 days, any in-place PDF revision can go unseen for up to a week. Proposal: re-check system cards,
  addenda and safety reports (doc_type system_card, addendum; PDFs on deploymentsafety.openai.com and
  storage.googleapis.com/deepmind-media) every run or every second run; they are 54 documents and the cheapest class
  to probe (a HEAD plus Content-Length or ETag would catch most revisions without a download).
- **Daily new-version cap dropped four real fingerprint changes.** On 2026-12-19 the monitor rejected `new_version`
  for Nemotron 3 Super 120B, Cosmos3 Super, Cosmos3 Edge and Epoch's InnovationEval page with reason
  `cap_exceeded: max_new_versions_per_run (rolling 24h)`; the day's 11 and 8 additions had filled the cap. 32 of the
  45 `new_version` rejections in the history carry this reason (13 in August, 12 in September, 12 in October, 4 in
  November, 4 in December). The changed content is lost until the next scheduled re-check, and the stored pair will
  then span two edits. Proposal: count additions and re-fetch versions against separate caps, or exempt fingerprint-
  triggered versions of already-tracked documents from the add cap.
- **openai.com markup change minted 32 non-change versions.** Between 12 and 15 December openai.com changed its page
  template (table-of-contents and heading classes); section headings and the page title now appear in the extracted
  text. 37 openai.com pairs were classified this week: 26 extraction_noise and 6 metadata_minor with headings or a
  title line as the only change, 4 content_minor, 1 content_major (the 37 span openai.com, alignment.openai.com,
  deploymentsafety and help hosts). 32 of the 56 tracked OpenAI-host HTML pages have minted such a version so far. Proposal (same as section 17): the furniture filter should ignore added lines that equal a
  heading or the `<title>` already present in the previous raw capture.
- **Drift annotation wrong on two of three pairs, again on access-policy pages.** The monitor annotated
  anthropic-claude-mythos-5-2-access-policy v1332 to v1606 ("1 line(s) missing") and openai-gpt-5-6-sol-access-policy
  v1517 to v1609 ("1 line(s) missing") as extractor drift. `out/scratch/rawcheck_1220.py`: the Covered Models pair has
  two added lines absent from the old raw capture (EFS "now in public beta"; ZDR "with certain Covered Models") and
  every deleted line reworded in place; the Daybreak pair has 4 of 7 deleted lines absent from the new raw and 7 of 9
  added lines absent from the old. Both are real policy edits (A155, A156). The third annotated pair,
  anthropic-claude-fable-5-2-access-policy v1477 to v1694, is genuine extraction noise: all six footnotes are in both
  raw captures. 79 versions ever carry the note; 14 of them are substantive publisher edits. Same proposal as sections
  7 to 17: emit the note only when the dropped lines are the whole diff and every dropped line is in the new raw.
- **OpenAI Alignment Research Blog was never indexed.** The curation agent added five posts from
  openai.com/safety-alignment/ by search and citation on 2026-12-18, published 2026-06-16 to 2026-11-12 (36 to 185
  days late); only the misalignment-reports subpath was in the index set (friction 2026-12-18). Proposal: add
  openai.com/safety-alignment/ (the whole listing) as an index.
- **Hugging Face rate limiting is now confined to link probes**: 0 of 114 content re-checks and 15 of 783 link probes
  answered 429 this week; 0 of 116 cards lacked a successful content fetch in the 14 days to the snapshot. The HF Jobs
  panel has now minted a version on 85 of 116 cards since 4 December (section 16 proposal stands for the remaining 31).
- **openai.com answered every probe for 29 runs (21 November to 19 December)**: 2,167 of 2,167 link probes and 321 of
  321 content re-checks.
- **Scope note conflict (friction 2026-12-13).** The agent added and then removed MiniMax H3-Image the same run because
  config/sources.yaml excludes image models for minimax, while the corpus already holds minimax-minimax-h3-model-card
  (a video model) and a Music 3 card. Maintainers should reconcile the note and the two rows.
- **Batch packing** was even: 101 pairs in 9 batches sized 1, 12, 12, 12, 12, 12, 13, 14, 13 (the single-record batch
  was the 804-line Terra PDF diff, as in section 15).
- **Report-runner note.** `standing_figs.py` corrections list gained A161 (MedGemma 2 card, comparison column EHRQA
  FHIR 38.0 to 58.0, no note) and SHORT labels for the Covered Models page and the two Astra for Law pages. The lead
  gained item 3 (Skydive appendix, A160) and item 2 now covers four pages including the Covered Models retention
  policy; the cyber-access table gained A155, A156, A163, A164. `out/scratch/rawcheck_1220.py` is this run's
  raw-capture check. No overrides were added: every substantive label this week matched the diff and the raw captures.

## 19. Additions from 2026-12-27 (standing report, snapshot 2026-12-27T02:00Z after the 26 December run)

- **The daily new-version cap dropped the same four documents twice.** On 2026-12-25 the monitor rejected
  `new_version` for Nemotron 3 Super 120B, Cosmos3 Super, Cosmos3 Edge and Epoch's InnovationEval page with reason
  `cap_exceeded: max_new_versions_per_run (rolling 24h)`, exactly the four it rejected on 2026-12-19 (section 18),
  plus Nemotron 3 Ultra; on 2026-12-20 it rejected two alignment.openai.com incident reports for the same reason.
  None of the seven changes is stored as of the snapshot, so the next stored pair for each will span at least two
  edits. 39 of the 52 `new_version` rejections in the history carry this reason (13 in August, 10 in September, 5 in
  October, 11 in December). Same proposal as section 18: separate caps for additions and re-fetch versions, or exempt
  fingerprint-triggered versions of already-tracked documents from the add cap.
- **Drift annotation wrong on 2 of 12, both access-policy pages, both substantive.** The monitor annotated the CVP
  help-centre article v1661 to v1796 and the Fairwind Program page v1672 to v1815 as "Deleted lines found verbatim in
  the new raw capture". `out/scratch/rawcheck_1227.py`: the CVP pair has two deleted lines absent from the new raw and
  one added line absent from the old (the Opus 5.6 ZDR sentence), on top of in-place rewrites of the tier list and the
  API-key control (A174); the Fairwind pair's added sentence "Read the Titanium Safety and Security Report here" is not
  in the old raw capture at all (A175). The other ten annotated pairs were genuine: Epoch's sidebar card blurbs
  changed, the Hacker-Opus post swapped colons for full stops, and the Fable 5.1 announcement's footnotes are in both
  raw captures. 91 versions ever carry the note; 16 are substantive publisher edits. The rule proposed in sections 7
  to 18 (emit the note only when the dropped lines are the whole diff and every dropped line is in the new raw) would
  have suppressed both false annotations this week.
- **A re-extracted PDF hid a real edit from the daily agent.** The Gemini Helium Safety & Security Report PDF
  (v1703, 5.24 MB, fetched 19 December) was replaced by a 5.90 MB file (v1827, 26 December) whose text extracts
  without the U+200B zero-width spaces of the first. The line diff is a full replacement (2,261 removed, 2,263 added);
  the daily agent judged it "only drops the zero-width spaces" (friction 2026-12-26). A sentence-level comparison with
  all whitespace removed finds exactly one changed passage: the WebExploitBench paragraph lost its comparison with
  Gemini Neon and Gemini Carbon and gained a 150-step score (A179). Proposal: when both versions of a PDF pair extract
  to within 2% of the same length but the line diff replaces more than 80% of lines, re-diff on whitespace-stripped
  sentences before judging; the same normalisation would shrink the 804-line Terra diff of section 15.
- **Google-hosted PDFs linked from launch posts are not crawled.** The Gemini Titanium Safety & Security Report
  (storage.googleapis.com/deepmind-media/gemini/gemini_titanium_safety_report.pdf) was linked from the 16 December
  launch post, which cardtrack tracked from that day, yet it was only added on 23 December by a search sub-agent
  (friction 2026-12-23, "index_gap"). Proposal: when a tracked blog.google or deepmind.google page links a PDF under
  storage.googleapis.com/deepmind-media, enqueue it as a candidate.
- **METR posts outside metr.org/blog.** Two 22 December embedded assessments of Anthropic were found only through a
  Redwood post that cites them, and the 11 December agents-vs-adversaries note under metr.org/notes/ was found by web
  search 13 days late (friction 2026-12-23 and 2026-12-24). Proposal: add metr.org/notes/ and the research listing as
  indexes; section 17 made the same request for the three blog posts missed then.
- **Overlay publishers without index URLs.** Upstage Solar Mini 4.5 was added 17 days after its technical post because
  the overlay entry for upstage has `index_urls: []` (friction 2026-12-25); four overlay entries still have none.
- **Hugging Face rate limiting is now confined to link probes**: 0 of 128 content re-checks and 37 of 823 link probes
  answered 429 this week. The HF Jobs panel is now on the latest version of 95 of 121 cards. The five cards without a
  successful content fetch in 14 days were all added this week (same metric caveat as section 17).
- **Batch packing** was uneven: 99 pairs in 9 batches sized 1, 1, 1, 12, 15, 16, 18, 18, 17; the three single-record
  batches were the PDF diffs of the Helium report (4,527 lines), the Alignment Risk Update and the GPT-6.2 in ChatGPT
  card. The packer appears to weight by diff lines, which is right for the sub-agents' reading budget.
- **Report-runner note.** `standing_figs.py` corrections list gained A176 (Mistral 5 Nano Preview card, Intelligence
  Index total 35.7 to 35.6, no note) and SHORT labels for the Gemini Titanium launch post and the AI research
  safeguards post. The lead gained the Helium edit (item 1, with Hydrogen), the Daybreak default-on date (item 3) and
  the Alignment Risk Update's METR notes (item 5); the cyber-access table gained A167, A168, A174, A175, A178. No
  overrides were added: every substantive label this week matched the diff and the raw captures.
