# Scry references

## Deep research operations

Web search and the nearest *k* embeddings give you examples. Define a
matching set in SQL and you can count posts, group them by author, or
use their IDs to find replies that never mention the search terms.
See `guide {"tool":"sql","section":"composition"}`,
§ Comparative study design and § Orthogonal enumeration.

### Operating loop

1. **Frame** labeled rival hypotheses; per hypothesis, name confirming and
   refuting evidence and the source families that could contain it.
2. **Plan surfaces manually.** Read the schema, then enumerate partition values
   of candidate relations (`SELECT site_key, count() AS n FROM forums.posts
   GROUP BY site_key ORDER BY n DESC LIMIT 100`) and account for truncated rosters.
3. **Fan out lexically** per lane; **record every bounded probe** (below).
4. **Look for misses.** Search by meaning under the same eligibility rules
   (§ Registered vector helpers). Read examples unique to each search.
5. **Report** the result, denominator, gaps and probe ledger.

### Lexical fanout

The dominant failure mode is missing vocabulary, not misreading rows. Before
concluding absence - and before any semantic or judgement-heavy step - expand
each hypothesis into variants: insider jargon beside formal names; exact
phrases; product and code names; abbreviations, hyphenation, misspellings;
per-source dialects (HN titles, Reddit bodies, and Mastodon posts word the
same idea differently). Use `sql` with `q` plus one registered `relation` for
a bounded page. By default Jev ranks a limited pool of matches for a
separate charge. `rerank_tier: "off"` removes the ranking, not the limit.
For a rate use `countIf(scry_lex(...))` beside `count()` over all eligible
rows. Inspect coverage and EXPLAIN; LIMIT bounds output, not reads.
Mine further variants from matching rows (§ Shape probes, § Vocabulary
expansion); zero counts are vocabulary findings. Stop when two consecutive
rounds of fresh variants surface nothing new - never at a fixed probe count.

**Read what a second wording adds.** In the [monthly HN counts](SKILL.md#model-perm-rand-for-research-leads),
`either_form - hits` is the number of posts that match “laid off” but
not “layoffs”. To inspect that difference across the year, keep the
same filters and draw up to 20 posts in a repeatable order:

```sql
SELECT hn_id, concat('hackernews:', toString(hn_id)) AS record_ref
FROM hackernews.items
WHERE kind = 'post' AND original_timestamp >= '2024-01-01' AND original_timestamp < '2025-01-01'
  AND scry_lex('"laid off" -layoffs', search_text_lc)
ORDER BY cityHash64(7, hn_id), hn_id LIMIT 20
```

Pass each `record_ref` as `id` to `fetch`. Is the writer describing
their own job loss or linking to a news story? For a different draw,
`sample {"phrase":"laid off","lanes":["hackernews.items"],"seed":7}`
draws from HN documents containing that exact phrase, so comments,
other years and posts containing both forms are eligible.
`stratum.total_rows` counts documents in that population, not posts per month.

### Probe ledger

One row per probe, preserved in the final artifact: hypothesis served; exact
query; scope (relation, sources, window); result (`row_count`, duration,
truncation); verdict; next move (widen, narrow, swap source, escalate, stop).
It makes answers auditable; a versioned protocol records the declared holdout.
Probe order alone does not prove a context never saw later information. Reuse pools: a `rerank` directive on the same `sql` call re-orders
without re-retrieving; hydrate by record_ref (`fetch`) before describing;
never invent ids; keep the id-to-source map with any frozen pool.

### Adjudication and report integrity

Relevance, coverage, and freshness are different assertions - keep
them separate. State the denominator - relations, sources, windows searched,
against what exists (schema, coverage blocks). Absent rows prove absence from
the searched slice, not the world; a recent load time is not a recent source
event. Report lane disagreement with what would resolve it, never averaged.
Write side: hydrate before describing - a title licenses no claim about a
body; trace every number, name, quotation, and direction to a hydrated record
or ledger row; mark the rest `[UNVERIFIED: ...]`. Audit for fabrication
shapes: sources no row contains, statistics more exact or favorable than the
rows, untested "first"/"only" claims, content described from titles, references
no probe returned. Calibrate strength to evidence and take positions: a
neutral catalog of findings is the default failure mode.
Engagement is not relevance: a like-, score-, or view-sorted head of a
lexical cohort is a popularity sample, not the evidence (measured 2026-09-27
on a 2,848-tweet Postgres-versus-competitor cohort: 1 of the top 40 by likes
made a substantive comparison, 6% of the cohort did, and 140 of those 157 sat
under 50 likes). Pull the cohort once - one scan with a LIMIT that holds it
all, its cost read with `explain: true` first - instead of re-scanning the
window per table; then rank it by a question (`rerank` on the same `sql` call;
in-house, jev `judge` reads 2,848 rows x 4 typed questions in about a minute),
hydrate the judged head, and let a generating read decide the shortlist. The
judge's yes/no is an ORDER BY axis, never the verdict.

### Continuation and budget

Keep a local artifact with the narrative, ledger, open hypotheses, verified
value spellings, and vocabulary map including zeros. Publish a `share` only
with the owner's approval of its contents and destination. Recheck changing
extents on resume. Prefer better vocabulary to larger blind scans.

### Cognitive work operators

Multi-context designs are built from operators. An operator is five things:
typed input and output evidence, a context-visibility map (which context sees
which evidence, verbatim or compressed), the transformation each context
applies, and a decision rule with a stop condition. A design whose visibility
map is unspecified cannot support an independence claim. Seven design axes:

- **Evidence access** - disjoint, overlapping, shared, or sealed temporal holdout.
- **Topology** - independent fork, pipeline, relay, fan-in, pairwise graph,
  blackboard, bounded loop.
- **Context state** - fresh per step, accumulating, compressed handoff, external
  versioned memory (`memory_write` CAS).
- **Objective** - retrieve, interpret, propose, falsify, rank, reconcile, compress.
- **Heterogeneity** - varied briefs, models, tiers (`chat`, `rerank`); SQL as a role.
- **Scheduling** - parallel only for genuinely independent prerequisites; adaptive
  routing where answers gate later probes; `batch` is transport, not independence.
- **Adjudication** - symbolic set ops over ids, blind criterion ranking, calibrated
  measurement with denominators, disagreement retained as output.

Distinguish source independence, context isolation, and parallel execution.
Different platforms can repeat one source; fresh windows can share model
priors and training contamination. Track original evidence and blind drafts;
multiple contexts are not multiple observations. Parallelism changes latency,
not the evidence denominator. The axes are vocabulary, not proof of useful
cells; unless a tool is named as doing the work, everything below is client-side.

### Operator catalog

- **Source-disjoint discovery** - lanes over separate source origins.
  Check: syndication and cross-posts collapse lanes silently.
- **Asymmetric information join** - two contexts have different evidence halves
  (methods vs results), joined afterward. Check: quotes smuggle the withheld half.
- **Blinded re-derivation** - a fresh context re-derives conclusions from the
  evidence table alone, never the narrative. Check: verdict words must not leak in.
- **Cross-examination, budgeted witnesses** - an examiner hydrates at most k
  records (`fetch`) to attack a claim set. Check: challenges raised vs sustained.
- **Perturbation/invariance audit** - rerun with paraphrased queries, shuffled
  candidate order, swapped synonym recipes. Check: explain flips; verify the perturbation preserved meaning.
- **Temporal pre-registration** - freeze predictions, vocabulary, and exposure policy in
  a versioned artifact. Check: pre-cutoff evidence excludes training-time leakage.
- **Same claim, different models** - with approval for each external
  call and charge, vary only `model` in `chat`. Compare `served_model`
  before attributing a disagreement. Keep each distinct test, even
  one suggested by just one model. [Worked comparison](SKILL.md#challenge-one-hypothesis-across-models).
- **Proposer/refuter separation** - `creativity` proposes from fresh server-side
  cells; a fresh context probes only to disconfirm. Check: refuters show probe rows.
- **Counterexample-guided repair** - bounded loop: claim, counterexample search,
  narrowed claim, at most n rounds; keep the set. Check: silently regained scope.
- **Disagreement-guided retrieval** - the next probes go exactly where arms
  disagree (id-set diff, then `sql`/`fetch`). Check: retrieval only, on the gap.
- **Criterion-separated ranking** - one frozen blinded pool, one `rerank` call per
  criterion, client Pareto front. Check: inspect degradation; ranks are pool-relative, not cardinal measurements.
- **Lossy-compression reconstruction** - a fresh context rebuilds claims from a
  summary alone; audit against originals. Check: score fabrications, not only misses.
- **Instrument induction on holdout** - derive a lexicon (`recipe_derive`); measure
  precision on rows derivation never saw (`sample`, grade). Check: disjoint slices.
- **Transposition** - a pattern from domain A run in domain B, vocabulary
  re-translated per lane (`schema` value spaces). Check: re-base every rate.
- **Planner/executor separation** - plan without running (`sql`
  explain=true); execute only accepted plans. Check: diff executed SQL vs plan.
- **Independent synthesis audit** - a fresh context holding only ledger and report
  re-checks each claim against rows. Check: per-claim verdicts, no overall pass.
- **Ref-keeping fold** - fan-in keeps every claim's record_refs and lane;
  conflicts stay typed. Check: a merged claim without refs was made by the fold.
- **Blackboard claim conflicts** - a shared claim store (`memory_write` CAS) where
  contexts attach support or counter refs. Check: conflict state reaches the report.
- **Uncertainty-targeted escalation** - light arms everywhere; `rerank` quality or
  `chat` only where light arms conflict. Check: a stated rule picks the set.

### Worked directions

- **Phrase migration on two clocks.** `attest` per lane dates phrase P on
  claimed-authorship vs estate-observation clocks, verbatim and near-miss counts;
  `sample` exposes seeded draws and per-lane denominators; fan variants first. Refuter: an
  unfanned variant or a near-miss precursor dating earlier than the verbatim hit.
- **Vocabulary transfer, matched eligibility.** Does community B discuss C in
  other words? Freeze one eligibility; run a lexical arm and a semantic arm
  (`embed` a positive passage, ANN per § Registered vector helpers); the
  lexical-only/semantic-only/overlap sets are the output; hydrated semantic-only
  finds yield B's wording. Refuter: finds failing hydration; eligibility drift.
- **Rival mechanisms, sealed holdout.** Freeze two mechanisms' divergent
  predictions about post-cutoff rows, plus exact queries, in a versioned
  protocol; open the holdout with frozen queries and check model-time leakage;
  score the table. Refuter: the rival scores better; a pre-seal peek voids it.
- **Methods-vs-counterevidence front.** One deduplicated frozen pool on a
  contested claim, author and venue stripped; two quality `rerank` calls (rigor;
  strongest counterevidence); read the client-computed non-dominated front, not
  either top. Refuter: an off-front row flipping the verdict when hydrated.
- **Citation bridges.** Seed both literatures via `sql`; `datalog` walks the
  schema-discovered citation edges to fixpoint with in-walk pruning; bridges =
  cone intersection with parent/depth kept. Truncations and edge holes are open
  cells. Failure check: truncation or edge holes preclude an absence claim.
- **Compression fidelity.** A compressor summarizes N hydrated rows; a
  reconstructor seeing only the summary lists source-supported claims; an
  auditor holding originals and claims, never the summary, grades each with a
  record_ref. Output: fabrication and omission rates vs summary length.
  Refuter: a grade without a ref; reconstructor peeking at originals.

## Market research and customer discovery

**Start with the decision.** Would a particular buyer pay to replace a
workaround, or does their existing plan already solve the job? Specify
segment, geography, period, trigger and price. Link the probe ledger to
one row per buying event: dated source and locator, buyer and user roles
if known, task, action, cost or consequence, evidence for and against.
Distinguish buyer reports, vendor claims and your inference.

### Where to look

Scale the search to the decision. For a broad study, planning targets
might be 25–40 products, 3–5 public leaders and 100+ individual reviews.
Report actual coverage and gaps beside targets; these aren't stopping rules.

- **Alternatives.** Start from buyer shortlists and replies. Merge brands
  and domains by product; include adjacent tools, building in-house and
  doing nothing. Check each alleged gap against dated docs and pricing
  for that task, tier, unit and add-ons. What changed for the buyer in
  the vendor's case study? Can an independent account confirm it?
- **Leaders.** Define a win (e.g. a buyer naming whom they chose over
  whom). Label proxies like segment revenue; note missing private firms.
  Compare management claims with analyst Q&A on actual earnings calls;
  cite issuer, fiscal period, speaker and passage. Filings and recaps
  are separate sources.
- **Reviews.** Sample dated, product-matched reviews across platforms
  (G2, Capterra, Trustpilot, app stores), periods and ratings. Keep the
  original ID, sort order and incentive status, including unknown.
  Check for syndication; count a review once, never a page or star total.
  Compare theme hits / reviews read within each stratum, including high
  ratings. Keep unrated and conflicting evidence visible.
- **Communities.** Follow the thread through fixes, failed switches,
  renewals and cancellations. Flag sellers. Merge confirmed retellings
  of one incident, not similar text or everyone in a thread. Preserve
  dissenting replies and distinguish independent buyers from witnesses.

**Decide.** Rank gaps by cost incurred, recurrence across independent
buyers and what the best workaround still fails to do. State the strongest
case for purchase and a rival explanation (price, distribution, switching
cost). Predict where they diverge; check a held-out community and a rival's
docs. Cite both sides and say what changed: pilot, narrow or drop.

**Next conversation.** Shortlist organizations by a dated public trigger;
verify the event, user and budget holder separately. Include satisfied
teams. Ask to see the last incident, what they tried, what it cost and
who approved staying or switching. Set a rejection rule first: e.g. offer
ten qualified teams a $200 pilot; revisit if fewer than two budget holders
commit within 30 days. Log commitments, refusals and nonresponses separately.
Keep outreach in draft unless asked to send it.

### Buyer evidence queries

Bind placeholders through MCP `sql`'s `params`; save them with the probe.
Windows are UTC `[lo, hi)`. Use one distinctive lowercase `token`. On a
complete scan, `eligible_n` counts matching keys before the cap; read it
once per stratum, not once per row. Report numbers drawn, read, excluded
and independent events separately. Don't infer market prevalence.

**Vendor, transcript or review pages.** Run per exact `host` (including
docs hosts) and lowercase RE2 `pattern` on URL/title, e.g. `pricing|plans`.
Up to 20 newest matching URLs. `crawl.current` tests the latest successful
extraction per URL, not the latest historical version that matched.
`observed_at` dates the capture, not when a price or policy took effect.

```sql
SELECT url, title, observed_at, count() OVER () AS eligible_n
FROM crawl.current
WHERE host = {host:String} AND match(lower(concat(url, ' ', title)), {pattern:String})
ORDER BY observed_at DESC, url LIMIT 20
```

Read the page before citing it. Start `pos` at 1. Advance by the number
of characters returned until you've read `chars`; if a cell is cut, reduce
the window and retry that position. Restart if the capture changes.

```sql
SELECT observed_at, lengthUTF8(text) AS chars,
       substringUTF8(text, {pos:UInt64}, 4000) AS excerpt
FROM crawl.current WHERE host = {host:String} AND url = {url:String} LIMIT 1
```

**Reddit posts.** One exact subreddit. Keep the **latest matching** reading
per ID: a later edit may no longer mention the token. For **latest overall**
in that scope, move `hasToken` outside the inner query, projecting
`search_text_lc` through it. Both Reddit queries sort by the state clock,
then retrieval; remaining ties use full fields for repeatability, not
chronology. Inspect conflicting versions before relying on one.

Use local wording for the two RE2 hints (e.g. `switch|migrat|cancel` and
`stay|renew|solved`). Draw up to five IDs per combination, including both
and neither, at most 20 total. Keep the seed fixed. Hints aren't intent:
read the full post and replies, replacing `scry_snap` with the original field.

```sql
SELECT id, created_utc, state_observed_at, retrieved_on, title,
       scry_snap(selftext, 400) AS excerpt, switch_hint, stay_hint,
       count() OVER (PARTITION BY switch_hint, stay_hint) AS eligible_n
FROM (
  SELECT id, created_utc, state_observed_at, retrieved_on, title, selftext,
         match(search_text_lc, {switch_re:String}) AS switch_hint,
         match(search_text_lc, {stay_re:String}) AS stay_hint
  FROM reddit.posts
  WHERE subreddit = {sub:String} AND created_utc >= {lo:DateTime}
    AND created_utc < {hi:DateTime} AND hasToken(search_text_lc, {token:String})
  ORDER BY state_observed_at DESC, retrieved_on DESC NULLS LAST, created_utc, title, selftext
  LIMIT 1 BY id
)
ORDER BY switch_hint, stay_hint, cityHash64({seed:UInt32}, id), id
LIMIT 5 BY switch_hint, stay_hint LIMIT 20
```

**Replies.** Bare `post` ID; start with its UTC day through 30 days later
(exclusive). Keep the latest overall per comment in that thread/window,
including removal markers as gaps. `thread_n` counts IDs before the cursor.
Start at `after_time = lo`, `after_id = ''`; take up to 20 per page, then
pass the last `(created_utc, id)` until empty. Keep bounds fixed; reconcile
unique IDs against `thread_n` and recheck if captures change. Follow
`parent_id` (`t3_` post, `t1_` comment); widen the window for later replies.

```sql
SELECT id, parent_id, created_utc, state_observed_at, retrieved_on, thread_n,
       scry_snap(body, 500) AS excerpt
FROM (
  SELECT *, count() OVER () AS thread_n
  FROM (
    SELECT id, parent_id, created_utc, state_observed_at, retrieved_on, body
    FROM reddit.comments
    WHERE link_id = concat('t3_', {post:String})
      AND created_utc >= {lo:DateTime} AND created_utc < {hi:DateTime}
    ORDER BY state_observed_at DESC, retrieved_on DESC NULLS LAST, created_utc, parent_id, body
    LIMIT 1 BY id
  )
)
WHERE (created_utc, id) > ({after_time:DateTime}, {after_id:String})
ORDER BY created_utc, id LIMIT 20
```

**Held-out forum.** Pick an enumerated `site_key`. Keep the latest matching
reading per `post_key` and draw up to 20 items without action hints. Read
their threads by `thread_key`.

```sql
SELECT post_key, thread_key, uri, original_timestamp, scry_snap(payload, 400) AS excerpt,
       count() OVER () AS eligible_n
FROM (
  SELECT post_key, thread_key, uri, original_timestamp, payload
  FROM forums.posts
  WHERE site_key = {site:String} AND is_deleted = 0 AND hasToken(lower(payload), {token:String})
    AND original_timestamp >= {lo:DateTime} AND original_timestamp < {hi:DateTime}
  ORDER BY observed_on DESC, original_timestamp, thread_key, uri, payload
  LIMIT 1 BY post_key
)
ORDER BY cityHash64({seed:UInt32}, post_key), post_key LIMIT 20
```

**Role leads.** Use a few Greenhouse snapshot days. Test the title on the
latest overall reading per board and posting in that window, not its last
matching title. Same-day ties break by hash then displayed fields. Up to
20 most recently seen postings; verify dates, status and duplicate locations.
A posting identifies a possible owner, not a budget.

```sql
SELECT board, source_record_id, observed_on, title_lc, posting, count() OVER () AS eligible_n
FROM (
  SELECT board, source_record_id, observed_on, title_lc,
         JSONExtractString(payload, 'record', 'absolute_url') AS posting
  FROM jobs.postings
  WHERE source_key = 'greenhouse_boards' AND observed_on >= {lo:Date} AND observed_on < {hi:Date}
  ORDER BY observed_on DESC, payload_hash, title_lc, posting
  LIMIT 1 BY board, source_record_id
)
WHERE hasToken(title_lc, {token:String})
ORDER BY observed_on DESC, board, source_record_id LIMIT 20
```

## Comparative study design

Governs any Scry study that compares cohorts or tests a hypothesis ("do X-people
do Y more?") rather than retrieving facts. Retrieval discipline (vocabulary
fanout, probe ledgers, coverage denominators) is § Deep research operations;
this section governs inference. The core stance: **a lexicon is an instrument, not a
definition** — it has a bandwidth, a stance it selects for, and a
false-positive profile that varies by community register.

### Before querying

1. **Pre-state the refuter.** Write down, before the first query, what result
   would refute the hypothesis and which single query would discriminate. If
   no result could refute it, the design is circular — redesign.
2. **Selection–outcome independence.** If any selection term could plausibly
   appear in an outcome-positive row, the finding is a tautology ("people who
   say 'shame on you' also insult people"). Audit the two lexicons for
   semantic overlap first; excluding matched rows from the outcome does not
   repair selection-level circularity.
3. **Stance, not just topic.** A lexicon selects a speech act: broadcast
   ("kindness matters"), accusation ("have some empathy"), self-description
   (display-name branding). Conclusions can invert across stance variants of
   the same topic — run them. Verified example: non-directed virtue talk
   predicted below-baseline reply hostility while directed moral accusation
   predicted 2–3× baseline, in the same windows with the same outcome lexicon.

### Design mechanics

4. **Temporal holdout.** Same-window selection and outcome co-occur in the
   same conversations, so one bad week produces both. Select in window 1,
   measure in a disjoint later window; a trait claim requires cross-window
   stability.
5. **Controls through the same pipeline.** Draw the baseline from the same
   relation, filters, and thresholds — e.g. a hash slice
   (`intHash64(author_id) % N = 0`) — never from a different surface or a
   differently-filtered run. Compare only within-run; a `HAVING` change moves
   the baseline.
6. **Rates over counts, both means, plus a tail.** Per-author rates with
   minimum denominators (e.g. ≥20 replies). Report macro (mean of author
   rates) and micro (pooled posts) — divergence flags a few heavy authors.
   Add a tail statistic (fraction of authors above a threshold); means hide
   bimodality.
7. **Power before narration.** Compute the binomial SE at the observed cell
   size; a 72-author cell cannot resolve differences under ~10 points. Treat
   sub-noise differences and non-monotonic small cells as noise until
   replicated.

### After rows come back

8. **Read the matches, per cohort.** Sample matched rows from every cohort
   including the control and count false positives separately — register
   differs across communities, so lexicon noise is not symmetric. Known
   traps: match terms inside @handles and URLs, quotations, banter and hype
   usage, self-deprecation. Strip mentions before matching when terms could
   appear in handles.
9. **Check who the cohort is.** Heavy signalers especially include brands,
   bots, and content mills. Inspect handles, follower counts, and reply
   ratios before interpreting a cohort as "people".
10. **Exploratory vs confirmatory.** An operationalization invented after the
    first one failed is exploratory: label it, replicate on an untouched
    window before claiming, and report the failed operationalizations in the
    final artifact alongside the one that worked.

### Interpretation ladder

Licensed: predictive claims scoped to corpus, language, lexicon band, and
window. Not licensed without further evidence: causal or psychological
stories (a common cause usually fits equally well), off-platform
generalization, and absence claims outside the instrument's band — passive
aggression, sarcasm, and concern trolling are invisible to overt lexicons, so
"not found" means "not found in this band"; escalate to semantic measures to
probe further. Scope every conclusion by moderation survivorship (hostile
accounts get suspended) and by crawl selection of the corpus.

## Orthogonal enumeration

The ask: "diverse sources on X", "what other communities discuss Y",
"angles I'm not seeing", "more hypotheses", "phrasings for the embedding
probe". The failure: one stream of recall, anchored on its first three
items, reported as coverage. The fix is § Deep research operations with
the possibility space made explicit — a field, covered, with a
denominator — in four steps.

### 1. Frame

State the deliverable (source families? probe phrasings? rival
hypotheses?) and what a strong member must satisfy. Separate hard
constraints (converge on them last) from the open space (diverge over it
first). If the open space is a measured column, go to the roster; if it
is not, build a field.

### 2. Roster

When the space is a categorical spine column, enumerate it rather than
recall it: the schema's `value_spaces` are the roster for most spines,
and a GROUP BY is the roster for the rest.

```sql
SELECT source, count() AS n FROM forums.posts GROUP BY source ORDER BY n DESC LIMIT 100
SELECT site, count() AS n FROM stackexchange.posts WHERE hasToken(search_text_lc, 'ipfs') GROUP BY site ORDER BY n DESC LIMIT 1000
```

Diverse across a roster means spread, not top-N: one member per family
or per size band (the unexpected is in the long tail), and let
the corpus draw the order where you would otherwise pick favourites:

```sql
SELECT source FROM forums.posts GROUP BY source ORDER BY rand() LIMIT 12
```

Report the roster size beside the chosen members: "12 of 61 forum
sources, one per size decile" is a denominator; "a diverse set of
forums" is not.

### 3. Field

When no column lists the space, write the axes yourself. An axis changes
the mechanism of a candidate, not its adjective — if you cannot say what
an axis changes about the output, cut it. For "diverse sources or angles
on X" these usually earn their place:

- venue family — forum; mailing list or Usenet; academic; code and issue
  trackers; social; news and blogs; markets; government and legal
- era — before the thing existed; first contact; mature; after a failure
- stance — builder, critic, user, bystander, regulator, competitor
- register — insider jargon; vernacular; journalistic; primary-source
  period diction; machine-readable (logs, code, data)
- scale — one person; a small group; an institution; a field; a society
- inversion — the party who would never discuss it; the medium that
  blocks it; the cost that filters who still comes

Two to six values per axis; drop incoherent conjunctions explicitly.
Cover the cells: exhaustive when the product is small (about a dozen),
otherwise draw cells with corpus entropy — the model cannot make a random
choice, and a hand-picked subset is the mode again:

```sql
SELECT arrayElement(['forum','mailing list','academic','social','news','code'], 1 + rand() % 6) AS venue,
       arrayElement(['builder','critic','user','bystander','regulator'], 1 + rand() % 5) AS stance,
       arrayElement(['jargon','vernacular','journalistic','period'], 1 + rand() % 4) AS register
FROM forums.posts LIMIT 8
```

Any registered relation serves as the row source; `LIMIT 8` reads one
granule. Generate one candidate per cell, from the cell alone — a source
family, a probe phrasing, a hypothesis — and before proposing it list
five properties the conjunction implies (who writes there, in what
words, what they take for granted, what they would never say, when). In
a multi-agent harness, one fresh context per cell; in one context, write
each cell's candidate before reading the next and never revise an
earlier cell in light of a later one — and label the result honestly: a
single-context walk is a list, not a covered field, so report its grid
as what you tried, never as coverage. A candidate any cell would have
produced is the mode leaking back: drop it and redraw.

### 4. Converge

Apply the hard constraints last. Deduplicate by the dimension that
changed, not by surface wording. Turn each surviving direction into a
count-first probe (§ Shape probes) with a ledger row: cell, candidate,
relation, probe, count. Report the grid — cells drawn, cells that
yielded, cells that came back empty — as the denominator of "diverse".
The stopping rule is § Lexical fanout's.

### The outsized endpoint

`POST /v1/creativity/outsized` runs the divergent half of steps 3–4 as a
black box, for an open-ended brief where you want a field wider than one
context produces:

```
POST /v1/creativity/outsized
{"brief": "Enumerate orthogonal source families and probe phrasings for <X>: for each, the community that would hold it, the words it would use, and the register to embed.", "shots": 12, "field": "inquiry"}
```

`brief` is at most 16 KB; `shots` is 4–24 (default 12); `field` picks
the axis bank and the candidate law (an inquiry cell delivers a research direction, never an invented document or quote) — `inquiry` (venue, era, stance, register, scale,
inversion) for research direction, `artifact` (the default: lever,
scale, time, inversion, audience, form, stance) for deliverables. The
response includes `field: [{id, text}]` — one independent candidate per
surviving shot from its own starting point — a consolidated `nugget`
(`consolidated: false` when the comparison failed; the field still
stands), `shots: {requested, returned, failed}`, `usage: {input_tokens,
output_tokens, cost_usd}`, and `elapsed_ms`. On MCP use `creativity`
with the same `brief`, `shots` and `field: "inquiry"` as above.

Get permission to send the brief to a pool of external models and pay
for inference. A stored OpenRouter key pays if set. Otherwise Scry
charges promo credit or cash at provider cost plus 10%, never signup
credit. The `x-provider-key` header is refused. Retries and the final
comparison can add paid requests. The model can change on retry. For
named models use separate `chat` calls ([routing and permissions](SKILL.md#diversity)).
Test the leads in step 4.

Know the instrument. The artifact bank is built for rules, objects,
scenes, and clauses; run on a research brief it returns a field about
half costume (measured 2026-08-22 on the Usenet brief above, 12/12
shots, 103 s, $0.026: a six-community taxonomy, a who-benefits audit,
and a legal frame beside a child's parable, a hive analogy, and a
"domestic ritual"). `field: "inquiry"` exists for exactly that reason —
its axes change who holds a direction, when, at what scale, and from
which side, not how it is voiced. Either way, read the nugget's `## Span`
for content mechanisms, discard register-only entries, and keep the
roster and field steps as the primary instrument; the endpoint is the
wide net behind them.

## What lexical search makes possible

Read this when a question looks like it needs a model and might not.
`WHERE` selects matches. `countIf` counts those same matches without
discarding the other rows. `GROUP BY` changes the unit of comparison.
An index can reduce the rows scanned. You still need a denominator.

### The ladder of abstraction

Climb it; most questions resolve before the top.

1. **Token** — `hasToken(search_text_lc, 'mechinterp')`. A whole word
   on a lowercase column. Check the relation's indexes with `explain`.
2. **Phrase and proximity** — `scry_lex('"scaling laws"')`,
   `scry_lex('interpretability NEAR/50 circuits')`: recall on tokens,
   decide on positions.
3. **Pattern** — `scry_lex('release /GPT-[0-9]+([.][0-9]+)?/')`:
   require the word “release” and a model number on the same row.
   The word bounds the regex search; it also changes what counts.
4. **Recipe** — `scry_recipe('mech_interp')`: every surface form someone
   already derived and measured, as one operand; `scry_recipe_score
   ('vader_polarity')` as a per-row token-weighted signal, or
   `scry_recipe_density('hedging')` as weighted occurrences per 1,000
   characters across every member form (recipes of at most 256 terms), or
   `scry_recipe_near('a','b',k)`
   — true when a token member of `a` is within k tokens of one of `b`
   (k ≤ 64; token forms only; a token-less operand is a named error).
   Recipe algebra is membership-only: `scry_recipe('hedging - certainty')`;
   the three operators `&`, `-`, and `^` must be whitespace-separated and
   do not support parentheses.
   Recipes are what turn a vocabulary you found into an instrument
   others reuse.
5. **Cohort** — a recipe or lex line as a *selector*: authors, threads,
   days that match, then measure something else about them
   (§ Comparative study design owns the discipline).
6. **Time series** — the same predicate under `GROUP BY
   toStartOfMonth(...)`: first observed use in the period, peak,
   decline. Report the number of eligible rows each month too.
7. **Estate sweep** — `POST /v1/scry/compile` with `q`, `relation: "*"`
   and `counts: true` requests bounded counts across text relations.
   Inspect `count_sql`, `count_error` and `sweep_skipped`. MCP `sql`
   takes one `relation` per `q`. A match count alone is not a rate.
8. **Vocabulary from neighbors** — `embed` a passage. Read the nearest
   texts for terms you missed, then count again with the expanded predicate.

### The ladder of proof

Each rung above can be asserted at several strengths; state the one you
are at.

- **Existence** — one row with a source id. Enough for "this was said".
- **Count with denominator** — `countIf(scry_lex(...)) / count()` inside
  a window and a source. Enough for "how common".
- **Rate against a control** — the same predicate over a hash slice
  (`intHash64(author_id) % 20 = 0`) or a disjoint window. Enough for
  "more than baseline".
- **Temporal holdout** — select in window 1, measure in window 2.
  Enough for a trait claim.
- **Read matches** — twenty rows per cohort, false positives counted,
  row ids kept. Without this rung a lexicon is a guess with a number
  on it; with it the number has a precision. Recipes store this rung.

### Wild things that are already routine

- **Who said it first** — `min(original_timestamp)` over a phrase across
  every relation: the earliest use of a coinage in 200M documents, in
  one sweep, with the row to cite.
- **Jargon salience by community** — a term's share inside a source ÷
  its share in the estate (§ Vocabulary expansion). Ranks a community's
  private vocabulary without a model.
- **Stance inversion** — the same topic under two stance recipes
  (`empathy_broadcast` vs `empathy_accusation`) gives opposite reply
  hostility; a topic lexicon alone would have averaged the sign away.
- **Vocabulary birth and death** — monthly rates for a recipe's terms
  one by one: which surface form is winning (`sae` overtaking `sparse
  autoencoder`), which is dying.
- **Cross-corpus migration** — the month a term first appears in each
  relation, ordered: LessWrong → arXiv → Hacker News → Reddit is a
  measurable diffusion path, not a story.
- **Blind-band honesty** — a recipe declares what it cannot see
  (sarcasm, passive aggression); an absence claim is scoped to the band
  automatically instead of overreaching.
- **Cross-source person contrast** — the same person, different
  vocabulary in different venues. `persons.links` joins platform
  accounts under a `person_id` (deterministic public keys only; enterprise
  access as of 2026-08-27); group
  each side by author with a recipe score, join on the linked pair.
  Measured 2026-08-24: of 502 persons active on both reddit and Hacker
  News, mean token-weighted hedging score is 2x higher on HN (0.0035 vs
  0.0018) — register belongs to the venue, and per-person outliers who
  flip the gradient are individually retrievable. Same shape works for
  any recipe pair: certainty-at-work vs apology-at-home, jargon on one
  platform vs plain speech on another.
- **Derivation from the corpus itself** — prefix lexicon + co-occurrence
  salience + embedding neighbors, seeded from an index-engaging term,
  yields the variant list in seconds; curate, measure, publish as a
  recipe. Derive through the `recipe_derive` tool; it is not a SQL function.

## The quantifier chain — operators search forgot

Web search trained everyone to ask one shape of question: *which
documents match P*. SQL over the estate answers questions with a second
variable quantified — authors, threads, communities, time, the graph —
and every predicate below may be a token, a phrase, a `NEAR` window, or
a `scry_recipe(...)`. Each rung is one subquery; `IN (subquery)` on the
bloom-indexed author/id columns keeps them sub-second when the inner set
is bounded. Measured shapes, 2026-08-24:

**Rung 0 — document.** `WHERE P(d)`. What search does.

**Rung 1 — within-author, elsewhere (∃).** Documents by people who have
said Q *anywhere*, including another relation:

```sql
SELECT count() AS n, uniq(author) AS authors FROM reddit.posts
WHERE subreddit = 'MachineLearning' AND created_utc >= '2025-01-01'
  AND author IN (SELECT original_author FROM hackernews.items
                 WHERE hasToken(search_text_lc, 'interpretability'))
```
38 posts by 9 authors, 1.0 s. Recipes work in multi-relation statements
with the text column explicit: `scry_recipe('slug', search_text_lc)`.
On metadata relations, state what that column contains: `openalex.works`
binds it to title/display name only, `openalex.authors` to display-name
variants, and `books.catalog` to title + author + publisher. Recipe rates
there measure metadata fields, not abstracts or prose; cross-relation rate
comparisons must state the bound text plane and compare like with like.

**Rung 1′ — within-author, never (∄).** Said X, never said Y — always
with the denominator:

```sql
SELECT countIf(said_y = 0) AS x_never_y, count() AS x_total FROM (
  SELECT author, countIf(hasToken(search_text_lc, 'alignment')) AS said_y
  FROM reddit.posts WHERE subreddit = 'MachineLearning' AND created_utc >= '2024-01-01'
    AND author IN (SELECT DISTINCT author FROM reddit.posts
                   WHERE subreddit = 'MachineLearning' AND created_utc >= '2024-01-01'
                     AND hasToken(search_text_lc, 'interpretability'))
  GROUP BY author)
```
176 of 195 r/ML interpretability-mentioners never wrote "alignment"
there. An absence claim without `x_total` is not a finding.

**Rung 2 — counting quantifiers.** Habitual (`HAVING count() >= N`),
sustained (`uniq(toStartOfMonth(t)) >= N`), ratio (`avg(score_x) /
avg(score_y)`), majority (`countIf(P) > count() / 2`). 6,170 reddit
authors have ≥5 `mech_interp`-matching posts since 2025 — and that
number is the lesson: a concept recipe curated on LessWrong (circuits,
steering, probes) is noisy on reddit. Measure a recipe on the relation
you quantify over before trusting the count.

**Rung 3 — temporal order.** First mention per author (adoption curve:
`min(t) GROUP BY author`, then bucket the minima); sequence (`minIf(t,
X) < minIf(t, Y)` per author — who was skeptical *before* convinced);
pre/post (cohort fixed at T₀, measured at T₁); sign-flip (a recipe score
crossing zero between periods). These are the arcs — conversion,
radicalization, adoption — that no per-document search can see.

**Rung 4 — thread and audience.** The *audience* of P, not its
speakers: comments under posts matching P.

```sql
SELECT count() AS comments, uniq(author) AS commenters FROM reddit.comments
WHERE created_utc >= '2026-01-01'
  AND link_id IN (SELECT concat('t3_', id) FROM reddit.posts
                  WHERE created_utc >= '2026-01-01' AND subreddit = 'MachineLearning'
                    AND scry_recipe('mech_interp', search_text_lc))
```
1,075 comments by 405 commenters, 6.6 s. Rung 1 with recipes on both
sides — hedged reddit posts by people who wrote with `certainty` on HN
— returns 36,148 posts by 6,138 people in 33 s. HN threads chain the same way through `parent_hn_id` / `story_hn_id`.
Audience quantifiers compose with rung 1: *people who replied to X and
later posted Y themselves*.

**Rung 5 — community-conditioned.** P where P is rare (surprise), P's
share inside a source ÷ its share in the estate (salience, § Vocabulary
expansion), P under the community's own polarity lexicon
(`socialsent_*`). The same words mean different things in different
rooms; this rung says which room.

**Rung 6 — graph.** People followed by people who say P
(`twitter.following` / `twitter.followers`); people who are the same
person on another platform (`persons.links`; enterprise access) — the cross-source person
contrast in § What lexical search makes possible.

**Rung 7 — links.** Documents whose *links* match P — `outbound_url`
/ domain predicates on reddit and HN, tweets pointing at papers whose
text matches Q — joined through the URL, not the prose. HN items
linking arxiv whose text says "interpretability": 32 items by 28
posters, 0.2 s.

Rungs stack: *comments (4) by habitual (2) HN-interpretability people (1)
who hedge more than they did last year (3, recipe)* is four subqueries
and one afternoon. Two disciplines apply across the chain: every
quantifier over authors gives its denominator, and every recipe in a
multi-relation statement names its text column.

## The operator space

The quantifier chain is one column of a larger map. Every search operator
is an arrow between sorts — term → span → doc → thread → author → cohort →
community → time → graph — and enumerating by signature is what makes the
space finite and the gaps visible. Four literatures were paneled to fill
it: the operator-richest
query languages ever built (INQUERY/Indri, Westlaw/Lexis, CQP, Lucene
spans, Sphinx, Xapian, PubMed), formal algebras (generalized quantifiers,
Allen intervals, temporal logic, relational division, Kleene algebra),
stance linguistics (Hyland, Appraisal, factuality, modality,
evidentiality), and the LLM-era retrieval literature. The planes below are
the deduplicated result, each with its idiom on this surface. Everything
here runs in plain SQL. The served validator bounds functions whose
aggregate state grows with attacker-controlled input — the
`groupArray`/`groupUniqArray` families and `topK` take a literal state
bound, `groupArray(N)(x)` with N from 1 to 1000 (`uniqExact` and
`quantileExact` are served as written) — and denies `sleep`/`file`; `sequenceMatch`, `windowFunnel`,
`match`, `argMin`/`argMax`, and `-If` combinators whose base function is
allowed all pass (verified live 2026-08-25).

**1. Term forms.** Tokens, phrases, `/regex/`, `word~1` fuzzy, substrings
— and recipes are this surface's synonym operator (Indri `#syn`), with
weights (`#wsyn`). The PubMed lesson: every automatic expansion needs an
off-switch — when a stem or recipe expansion misleads, drop to quoted
phrase or a narrower recipe rather than fighting the expansion.

**2. Windows and spans.** `NEAR/k` (unordered, characters) and
`"phrase"~n` slop exist; ordered/directional proximity, sentence scope,
and span algebra (containing/before/overlaps — ES `intervals` is the
model) are not yet operators. Short ordered windows can use re2:
`match(text, '(?i)trigger(\\W+\\w+){0,5}\\W+response')`. The
recipe-proximity operator is `scry_recipe_near('a','b',k)` (`hedge
within k tokens of a prediction`) — token forms only, k ≤ 64,
memory-bound; usage law in § The recipe shelf.

**3. Doc booleans, quorum, frequency.** Boolean composition is § Composing
recipes (SKILL). Two gates the professional languages kept and consumer
search lost, both expressible today as residuals behind an index-engaging
recall leaf:
- **quorum** (Sphinx `"…"/3`): ≥k distinct recipe terms present —
  `arrayCount(t -> has([...terms...], t), arrayDistinct(tokens(text))) >= k`
  — a far sharper selector than any-token membership for broad recipes;
- **atleast** (Westlaw `ATLEASTn`): one term repeated ≥n times —
  `countMatchesCaseInsensitive(text, 'term') >= n` — "about X", not
  "mentions X".

**4. Score and density planes.** Match/measurement decoupling is native
here: WHERE gates, ORDER BY scores, and the two never need to agree
(Indri `#filreq`). Graded negation beats hard NOT when the exclusion is
soft — demote by subtracting: `scry_recipe_score('a') -
0.5*scry_recipe_score('b')` (ES `boosting`). Compare register across
different document lengths with `scry_recipe_density`, not document
membership; density accepts recipes of at most 256 terms. Soft-AND over m
weak signals = sum of indicators with a threshold, the continuous cousin
of quorum.

**5. Quantifier plane.** The whole monadic zoo — every / some / no /
at-least-k / at-most / exactly / most / fewer-than-p% / more-X-than-Y —
is tests on `(countIf, count)` pairs from one `GROUP BY author`; state the
quantifier you mean and its denominator. Three named idioms kill standing
error classes:
- **division** ("in ALL of these"): `count(DISTINCT if(cond, community, NULL)) = N`
  (exact; `uniqExactIf` and approximate `uniqIf` also pass) —
  never the double-NOT-EXISTS;
- **anti** ("never"): `countIf(P) = 0` as a HAVING, absence typed as a
  result set;
- **group-wise first/top-k**: `argMin`/`LIMIT k BY key`, not window
  ceremony.
Honesty metadata comes free: upward-monotone quantifiers (at-least-k)
are stable as ingest continues; downward-monotone ones (every, no,
at-most) are provisional — the cohort can only shrink as data arrives.
Say which kind a claim is.

**6. Temporal plane.** Derive spans per (author[, recipe]) —
`[min(t), max(t)]` or quantile-trimmed — and Allen's 13 relations become
endpoint comparisons: `contains` the hype cycle = veterans, `during` =
tourists, `meets` = the topic handoff, `overlaps` = the conversion window.
LTL words that analysts already use have direct shapes: *once*
(`countIf > 0` before t), *since* (condition on every post after pivot),
*until* (arc with pivot), bounded response `G(trigger → F≤Δ response)` =
`sequenceMatch('(?1)(?t<Δ)(?2)')(t, trigger, response)`; `windowFunnel`
for multi-step chains. The lowest-cost profound operator on this surface is
the **life-history operator**: map each post to one letter of a small
declared recipe alphabet, then ask career-shaped questions per author.
The string-building regex form (`match` over a concatenated history)
is denied on the served surface with the `groupArray` family; the
working form is `argMinIf`/`argMaxIf` for career endpoints plus
`sequenceMatch` for ordered arcs, all in one `GROUP BY author`.
On `forums.posts`, cast its `DateTime64` timestamp:
`sequenceMatch(...)(toDateTime(original_timestamp), ...)`; the aggregate
requires `DateTime`, while Reddit's `created_utc` already has that type.

First published alphabet, `epistemic1` (measured 2026-08-25): per doc,
`h` = `scry_recipe('hedging')` without `certainty`, `c` = `certainty`
without `hedging`, `o` = other; careers = authors with ≥12 docs.
LessWrong 2022–.. (2,876 careers, 55s): pure-hedge career openings
outnumber pure-certainty 8.8:1 (2,531 vs 286), endings 7.9:1; the
first→last conversion flows are symmetric (c→h 233 vs h→c 262), and
48.5% of careers contain a cc…hh arc
(`sequenceMatch('(?1)(?1)(?2)(?2)')(toDateTime(original_timestamp),
letter='c', letter='h')`) —
exactly as many as the reverse (1,394 vs 1,396): long LW careers
alternate registers rather than converting. r/changemyview 2020–..
(836 careers, 8.5s): openings only 2.4:1 hedge-heavy (565 vs 235) and
arc rates collapse to ~11% vs ~10% — the career-level register
contrast between the two communities is the finding. The alphabet is
the curated asset: small, declared, recipe-defined.

**7. Thread and graph plane.** Rungs 4 and 6 generalized: edges can be
text-conditioned (replies **to posts matching P**), cones can be any
depth where parent chains exist (`parent_hn_id`/`story_hn_id`), and reply
trees are branching time — "every branch stayed civil" vs "some path
reached an apology" are grouped every/some over descendants, distinct
questions from any linear timeline.

**8. Epistemic plane.** The reasoning-register recipes are operators for
*how a text knows what it claims*. The families worth holding:
hedge/booster; Appraisal ENGAGEMENT (entertain /
attribute-acknowledge vs attribute-distance / proclaim / disclaim — the
dogmatism-vs-dialogism dial); evidential source-type (perception,
inference, assumption, reportative, quotative); attribution-verb
factuality (*shows/proves* co-signs, *claims/alleges* distances); modal
flavor (epistemic "must have" vs deontic "must do" — the word alone
expresses only force); counterfactual constructions (*would have* + *had X
not* — a small closed set of tense/modal forms); speech-act denominators
(hedging rate per **assertion**, not per post). Two distinction
disciplines: *never affirmed* ≠ *denied* — keep silence and
counter-assertion separately queryable; and *exposed* (replied to/quoted
the correction) ≠ *knew* — state the proxy. The common-ground detector is
allusion-without-link: the date after which posts use the event as an
unexplained premise.

**9. Reverse plane.** Standing queries — a document arriving and asking
"which stored queries match it" (ES percolate) — exist nowhere on this
surface and, per the 2023–2026 literature, nowhere in LLM-era research
either. Recipes are already stored queries; a percolation lane over fresh
ingest is the natural future operator (execplan).

The LLM-operator failure literature says where discipline is needed, and
this surface already encodes most of it: negation and set logic stay
symbolic (dense retrieval scores below random on negation — NevIR);
compositional intent must not collapse to a token bag ("X for Y" is a
phrase or a NEAR, never `X AND Y`); after zero results broaden, never
re-specify (agents demonstrably fail to); add no filter the question did
not ask for; and measured recipes are the standing antidote to
hallucinated term sets — the systematic-review literature finds LLM
boolean queries precision-heavy, recall-poor, with invented controlled
vocabulary, and guided seeding is what fixes them.

## The recipe shelf

### Recipes in five minutes

1. **Find your instrument**: the `recipes` tool — each entry has
   `kind`, a one-line `stance`, and `n_terms`; with a `slug` it
   returns terms, `options.blind_to`, and `measurements`.
2. **Read `measurements.doc_precision` before trusting matches.** Graded
   samples (2026-08-26 audit) stamp each retrieval-shaped recipe with
   measured document-level precision per mode and a `read_as` line — the
   honest usage. Common verdicts: density-ranked retrieval reliable
   (hedging), cohort-contrast only (catastrophizing), high-recall prefilter
   only (dehumanization). Constructs rarer than their vocabulary are
   prevalence instruments, not document classifiers. Density-top ranking
   rewards repetition artifacts — copypasta, bot boilerplate, chanted
   refrains — so several recipes invert between the two modes
   (profanity_strong 1.00 membership / 0.00 density-top; thought_terminating
   0.10 / 0.00; gratitude inverts the other way, 0.05 / 1.00): read both
   stamped numbers, not one.
3. **Four planes**: `scry_recipe('slug')` membership (WHERE/countIf);
   `scry_recipe_score('slug')` weighted mean over every member;
   `scry_recipe_density('slug'[, text])` weighted occurrences per 1k chars
   (≤256 terms — the honest per-document lens); `scry_recipe_near('a','b',k[,
   text])` token proximity (k ≤ 64; token members only — phrase-heavy
   operands silently thin its view, check the term forms first).
4. **Algebra** (membership only): `scry_recipe('a - b')`, `'a & b'`,
   `'a ^ b'` — whitespace-separated, chainable, no parentheses, no union.
   Verified set semantics: `'a - b'` ≡ `a AND NOT b`.
5. **Cross-relation / subquery**: pass text explicitly —
   `scry_recipe('slug', lower(body))`. Bare macros bind the relation's
   registered search text and refuse inside subqueries with expression
   bindings.
6. **Density trend in one call**:
   `SELECT toStartOfQuarter(created_utc) AS q, sum(scry_recipe_density('slug')*length(body))/sum(length(body)) AS d FROM reddit.comments WHERE subreddit='X' AND created_utc >= '2024-01-01' GROUP BY q ORDER BY q LIMIT 20`
   — char-weighted, kills the length confound that raw membership share
   has.
7. **Lifecycle**: `recipe_derive` (seeds are whole
   tokens; candidates ranked salience-desc) expands vocabulary from the
   corpus; `recipe_write` (CAS via `if_version`) writes;
   `history` lists versions, `version=N` loads one, `diff=[1,2]` diffs
   two versions of a slug (term text — form changes show jaccard 1.0), and
   catalog-level `?diff=a,b` diffs two recipes.
8. **Read the envelope**: `coverage` gives each relation's `extent` and
   `freshness_lag_seconds` (the freshness class itself is on
   `/v1/scry/schema?relation=`) — check `extent.max` before charting the
   most recent weeks (reddit past its newest archive month is the thin live
   tail).

The `recipes` tool is the live catalog; this
table is the shelf as measured on lesswrong 2026-01-01.. (2026-08-24).
`match` = share of documents containing ≥1 term; `score` = mean
`scry_recipe_score` over a 200-hit sample (weighted token recipes only).

| slug | kind | terms | what it is | match | score |
|---|---|---|---|---|---|
| `mech_interp` | concept | 14 | mechanistic-interpretability surface forms, token + phrase | 0.044 | +0.009 |
| `vader_polarity` | affect | 7,234 | social-media valence, -4..+4 human means (MIT) | 0.953 | +0.051 |
| `afinn_polarity` | affect | 3,351 | microblog valence, signed integers -5..+5 (Apache-2.0) | 0.936 | +0.036 |
| `hu_liu_polarity` | affect | 6,775 | opinion words ±1, review register (free w/ attribution) | 0.930 | +0.016 |
| `hu_liu_positive` | affect | 2,005 | positive half, membership | 0.870 | — |
| `hu_liu_negative` | affect | 4,776 | negative half, membership | 0.782 | — |
| `labmt_happiness` | affect | 10,091 | word happiness norms, centered happs-5 (CC-BY) | 0.9996 | +0.368 |
| `emoji_polarity` | affect | 751 | emoji sentiment, phrase form, weights are reader data (CC BY-SA) | 0.009 | — |

Choosing:

- **Selector vs scorer.** match near 0 (`mech_interp`) is a selector —
  put it in WHERE. match near 1 (`labmt_happiness`, whose vocabulary is
  the common tongue) is a scorer — it meters every document; apply the
  hedonometer lens (drop |w|<1 terms) on read. The polarity lexicons are in
  between: WHERE-able on small corpora, scorers on large ones.
- **Polarity on general prose**: `vader_polarity` first (widest coverage,
  slang included), `afinn_polarity` when you want small and legible.
  `hu_liu_*` for opinion/review registers and membership cohorts.
- **Temporal-window opportunities** (family published 2026-08-29):
  `opportunity_window_edge` (structural; deadline-edge phrases) ANDed with
  one vertical register — `grant_funding_register`,
  `startup_program_register`, `cfp_academic_register`,
  `fellowship_register`, `prize_challenge_register`,
  `job_posting_register` — selects pages announcing closing application
  windows on the crawl surfaces. Extract the deadline in-SQL
  (`extractAll` on a dated-phrase pattern + `parseDateTimeBestEffortUSOrNull`)
  and compare with `now()` for still-open windows; a past deadline on an
  annual program is a reopening prior, not noise. Membership plane,
  phrase-dominant by design (bare tokens like `accelerator` and
  `residency program` were measured polluters); per-anchor precision
  samples are in each recipe's `measurements`.
- **`emoji_polarity` is corpus-diagnostic**: 0.9% on lesswrong; expect
  real rates on social corpora. It is membership-only for now: its 751
  phrase members exceed the 256-member occurrence cap of density and score. For large weighted lexicons with token members,
  use `scry_recipe_score`.
- **All the seeds are overt-band**: blind to negation, sarcasm, and
  domain reversal by construction, and each recipe's `options.blind_to`
  says so. Scope absence claims to the band.
- **`scry_recipe_score` counts token members by token frequency and
  phrase/regex members by occurrence** (at most 256 phrase/regex members
  score). It re-tokenizes every row it touches, so
  always bound it with a sampled subquery (`... WHERE
  scry_recipe('slug') LIMIT 200`), never a bare full-relation aggregate.
- **`scry_recipe_density` counts every member pattern over every row it
  touches** and accepts recipes of at most 256 terms — bound its input cohort
  or window; it does not add a hidden membership predicate or engage the
  text index.
- **`scry_recipe_near` is a per-row position scan** — bound it to a
  co-membership-prefiltered subquery (`WHERE scry_recipe('a') AND
  scry_recipe('b') LIMIT 500`); wide windows over long-document corpora
  breach the memory cap, and rare-term cohorts skew long (add
  `length(payload) < 20000` when they cap). Inside a subquery pass the
  text explicitly: `scry_recipe_near('a','b',8, t)` over `SELECT
  lower(payload) AS t`. First measured splits (lesswrong-2026
  co-member windows): `certainty` within 12 tokens of
  `evidence_citing` in 18% of co-member docs vs within 12 of
  `us_vs_them` in 2% — adjacency separates the two speech acts the
  way document co-membership cannot; `modal_deontic` within 8 of
  `modal_epistemic` ("we probably should") in 15%.
- **Derive before you hand-write**: call the `recipe_derive` tool;
  derivation is not a SQL function. Seeds
  must occur as whole lowercase tokens to build the cohort; put stems in
  `prefixes` for prefix expansion. The result includes prefix-lexicon and
  co-occurrence candidates with relation-wide denominators. On huge
  relations, set a tight `window_days` and require `salience` before using
  candidates. Sort co-occurrence candidates by
  `salience`, not `df_matched` — df ranking returns stopwords. Derive a
  stance *pair* with `contrast` (slug or seeds: candidates rank against
  the contrast cohort, contrast-exclusive terms first) and `exclude`
  (slug whose stored terms are dropped), then check disjointness with
  the `recipes` tool's `diff=[a,b]` (Jaccard + asymmetric term lists).
  Curate, read matches, then publish with `recipe_write`.
- **Stance is identity**: the same word list under a different reading
  contract is a different recipe, not a new version.

The **epistemic/logical tranche** (original curation, CC0 — no upstream
license): these read the *reasoning register* of text rather than its
topic or valence, and their cross-corpus contrasts are the point.
Measured lesswrong-2026 vs reddit-2026H2 match rates:

| slug | kind | reads | lesswrong | reddit |
|---|---|---|---|---|
| `hedging` | stance | epistemic softening (maybe/arguably/"i could be wrong") | 0.658 | 0.100 |
| `certainty` | stance | epistemic hardening (obviously/undoubtedly/"no question") | 0.272 | 0.067 |
| `absolutist` | register | black-and-white thinking (Al-Mosaiwi & Johnstone 2018) | 0.466 | 0.187 |
| `causal_reasoning` | structural | argument connectives (therefore/"it follows that") | 0.328 | 0.048 |
| `disagreement` | stance | overt refutation (strawman/"doesn't follow") | 0.157 | 0.013 |
| `evidence_citing` | stance | appeals to data/studies ("peer reviewed"/"effect size") | 0.313 | 0.028 |
| `gratitude` | affect | expressed appreciation | 0.096 | 0.040 |
| `apology` | stance | self-repair ("i was wrong"/"i stand corrected") | 0.032 | 0.009 |
| `question_asking` | stance | help-seeking ("does anyone know"/eli5) | 0.259 | 0.135 |
| `hype_promotion` | register | marketing superlatives ("game changer"; LLM-slop proxy) | 0.037 | 0.004 |
| `urgency_alarm` | register | time pressure/threat framing ("act now"/imminent) | 0.100 | 0.026 |
| `complaint` | stance | consumer grievance (scam/"waste of money") | 0.050 | 0.013 |

LessWrong hedges in 66% of posts vs reddit's 10%, evidence-cites 11x
more, and overtly disagrees 13x more — the register instruments rank
communities before any per-document reading. Pair `hedging` against
`certainty` for an epistemic-humility ratio per cohort.

The **modal pair** (`modal_epistemic`: might/may/could/probably/perhaps
vs `modal_deontic`: should/must/ought/"have to", published 2026-08-26)
composes a **modal orientation** index — possibility-talk over
obligation-talk, by density. It flips sign across communities:
lesswrong-2026 runs epistemic-dominant (1.20 vs 0.49 per 1k chars,
2.4:1) while r/changemyview comments run deontic-dominant (0.61 vs
0.82, 0.75:1). Same word class, opposite register: one community
explores what might be true, the other prosecutes what you should do.
The surface forms are ambiguous per-document ("must" is deontic in
"must act" and inferential in "must have been") — per-document scope
splitting is what `scry_recipe_near` against the evidentiality recipes
is for; the aggregate densities are honest at cohort scale.

**The `socialsent_*` family** (16 recipes, ~4,900 terms each, PDDL) is
the community-conditioned reddit formula: SentProp-induced polarity per
subreddit register, where the same word can flip sign across
communities. Each is measured on its own community (reddit.posts, 2026
window); the mean hit scores already rank registers plausibly —
politics -0.097, leagueoflegends -0.118, offmychest -0.078 vs
askscience +0.169, minecraft +0.106. Use the recipe whose community
matches the cohort under study; for a subreddit outside the 16, the
remaining 234 SocialSent lexicons load the same way (fetch + publish
pattern in the campaign scratch dir). Induced from 2014 comments —
treat drifted slang with the temporal-holdout rung.

The **latent-state tranche** (original curation, CC0) instruments what a
person's language betrays about their state, not their topic: cognitive
distortion, orientation toward the future, belonging, group boundary
maintenance, epistemic openness, and machine authorship. All are
overt-band selectors (match ≪ 1 — WHERE-able everywhere). Measured
lesswrong-2026 vs reddit-2026H2 match rates:

| slug | reads | lesswrong | reddit |
|---|---|---|---|
| `catastrophizing` | worst-case cognition ("it's all over"/"never recover") | 0.035 | 0.004 |
| `overgeneralization` | always/never distortion ("every single time") | 0.025 | 0.005 |
| `mind_reading` | assumed hostile intent ("they must think") | 0.003 | 0.0004 |
| `foreclosed_future` | no-path-forward talk ("no point in trying") | 0.032 | 0.008 |
| `agentic_future` | plans and self-efficacy ("my plan is"/"i'm going to build") | 0.078 | 0.023 |
| `external_locus` | outcomes attributed outward ("rigged"/"the system") | 0.019 | 0.002 |
| `internal_locus` | outcomes owned ("my responsibility"/"i chose") | 0.010 | 0.004 |
| `loneliness` | disconnection ("no one to talk to") | 0.012 | 0.005 |
| `exclusion_words` | rejection particles (left out/ignored/excluded) | 0.597 | 0.144 |
| `dehumanization` | vermin/disease metaphor for people | 0.004 | 0.001 |
| `us_vs_them` | in/out-group boundary talk ("those people"/"wake up") | 0.018 | 0.001 |
| `thought_terminating` | cliché as argument-stopper ("it is what it is") | 0.007 | 0.002 |
| `llm_fingerprint` | GPT-register tics (`delve`/"i hope this helps"/`tapestry`) | 0.020 | 0.001 |
| `changed_my_mind` | belief revision in the wild ("i was wrong"/"updated my view") | 0.010 | 0.0004 |
| `prediction_stake` | falsifiable commitments ("i predict"/"calling it now") | 0.005 | 0.0002 |
| `gatekeeping` | boundary policing ("not a real fan"/gatekeep) | 0.001 | 0.0006 |
| `welcoming` | newcomer hospitality ("great question"/"happy to help") | 0.006 | 0.001 |
| `recovery_arc` | past-tense struggle narrated from the far side | 0.018 | 0.010 |
| `financial_distress` | money desperation (eviction/"can't afford rent") | 0.006 | 0.004 |
| `burnout` | occupational exhaustion ("running on empty") | 0.004 | 0.003 |

These compose into **indices** — ratios of paired instruments over a
cohort, which cancel base-rate differences the way `hedging`/`certainty`
does:

- **hope** = `agentic_future` vs `foreclosed_future` per cohort-month
  (lesswrong runs 2.4:1 agentic; a cohort trending toward foreclosed is
  a population-level signal worth a study, never a per-person verdict).
- **hospitability** = `welcoming` vs `gatekeeping` per community.
- **polarization** = `us_vs_them` + `dehumanization` rates per
  community-quarter; reddit-wide these are 10–18x rarer than on
  lesswrong's abstract-discussion register, so always compare a
  community against its own history, not across registers.
- **epistemic openness** = `changed_my_mind` + `prediction_stake` per 1k
  posts. Measured league (reddit 2026H2 posts + lesswrong):
  lesswrong 9.8/1k, r/offmychest 8.4, r/relationships 7.3,
  r/changemyview 3.1, r/politics 0.10, r/worldnews 0.016, r/science
  0.0. Caveat: the relationship-sub rates are interpersonal repair
  ("you're right, I'll talk to her"), not belief revision — read a
  sample before naming the construct.
- **contamination curve** = `llm_fingerprint` (or its index-engaging token
  subset `delve`/`delves`/`delving`/`multifaceted`/`underscores`/`tapestry`) per
  100k reddit posts by year: 22.9 (2018) declining to 12.6 (2022), then
  42.5 (2023), 56.0 (2024), 43.0 (2025) — a 3.4x discontinuity dating
  machine-register arrival, with the pre-2022 organic decline as the
  natural control and the post-2024 recession tracking newer models
  shedding the tics.

Ethics: the sensitive instruments (`catastrophizing`, `loneliness`,
`foreclosed_future`, `dehumanization`, …) have
`options.ethics = "population-level research instrument; never a
screening or targeting tool for individuals"` in the catalog. Honor it:
aggregate, trend, and compare cohorts; do not rank or flag people.

The **reasoning-register tranche** (original curation, CC0) reads *how
a text claims to know* — evidentiality, counterfactuals, owned belief,
staked predictions. All overt-band selectors. Measured lesswrong-2026
vs reddit-2026H2 match rates:

| slug | reads | lesswrong | reddit |
|---|---|---|---|
| `counterfactual` | history run otherwise ("had it not been"/"in a world where") | 0.037 | 0.002 |
| `conditional_reasoning` | explicit if-then/unless structure (density) | 0.077 | 0.004 |
| `reportative` | knowledge by hearsay ("according to"/reportedly) | 0.036 | 0.003 |
| `inferential` | knowledge by deduction ("must have"/presumably) | 0.034 | 0.0006 |
| `sensory_evidence` | firsthand witness ("i saw"/"with my own eyes") | 0.013 | 0.006 |
| `speculation` | marked guessing ("my hunch"/"if i had to guess") | 0.055 | 0.001 |
| `report_factual` | observed outcome ("we found that"/"was measured") | 0.023 | 0.0006 |
| `belief_attribution` | owned belief ("i think that"/imho — the anti-certainty) | 0.103 | 0.006 |
| `crux_language` | disagreement tech ("my crux"/steelman/"would update if") | 0.014 | 0.00005 |
| `bet_stake` | money offered on a claim ("i'd bet"/"put money on") | 0.004 | 0.0005 |
| `credence_numeric` | numeric credence (regex: "90% confident", "p(x) = .7", odds) | 0.020 | 0.0005 |

CAVEAT (length-bucket audit 2026-08-25): these are document-level
membership rates, and they confound register with document length —
within matched length buckets the LW:reddit `conditional_reasoning`
gap is 2.8–4x, not the ~20x the aggregates suggest (reddit's
aggregate is dominated by 79M sub-500-char posts), and common recipes
saturate on long documents (`hedging` hits 0.996 of 8k+ LW posts,
destroying discrimination there). Compare with
`scry_recipe_density('<slug>')` for recipes of at most 256 terms, or keep
membership cohorts within length buckets or as within-source ratios. Density (measured on the
same windows, occurrences per 1k chars, avg by length bucket S/M/L/XL):
conditional_reasoning LW 0.053/0.069/0.063/0.037 vs reddit
0.004/0.017/0.016/0.015 — flat in length where membership exploded,
no saturation (hedging density 1.9 on the same LW cohort membership
saturates at 0.996), and the honest cross-source gap reads ~2.5–4x
bucket-matched (short-post reddit lower still).

`credence_numeric` is the first regex-form recipe (form: "regex"
compiles to `match()`; its token leaves credence/brier provide the
recall). Composites these license: **evidential mix** =
reportative : inferential : sensory per source ranks a community by how
it knows what it claims (lesswrong is inference-heavy at 2.6:1 over
sensory; reddit is sensory-first at 10:1 over inferential);
**calibration** = `credence_numeric & prediction_stake` per cohort;
**counterfactual density** per community — the lesswrong:reddit ratio
is ~20:1, the register gap itself being the instrument.

Beside it, four **orientation families** (density instruments — compare
scores across cohorts, membership is near-universal by design for the
pronoun pair): `self_reference` (i-words, lw 0.78 / rd 0.42) vs
`group_reference` (we-words, 0.39 / 0.077) — the i:we ratio;
`past_focus` (0.105 / 0.029) vs `future_focus` (0.321 / 0.084) — the
orientation ratio; `politeness_formulae` (0.103 / 0.059);
`profanity_strong` (0.018 / 0.027 — the one instrument where reddit
out-rates lesswrong) tiered against `profanity_mild` (0.017 / 0.008).

Still gated on machinery: full would-have counterfactual syntax and
if…then spans (need more regex members).
License-gated families (NRC, LIWC, SentiStrength data, SenticNet, MFD
2.0 unverified) are deliberately absent — tracked in
`future-ideal-obligations.toml`.

## Scry query patterns (Scry SQL dialect)

Call `GET /v1/scry/schema`, choose an enabled registered relation, then send one
bounded SQL statement to `POST /v1/scry/query`.

> **Historical Twitter archive access:** whether your key reaches
> `twitter.tweets`, `twitter.token_search`, and `twitter.vector_search` is
> what their served contracts' `access` says for that key — a query naming a
> relation the key cannot reach is refused at admission.
> The patterns transfer unchanged to other text-indexed relations (e.g.
> `reddit.comments`, `forums.posts`).

### Shape probes: count first, retrieve second

Almost every empty result, timeout, and memory cap traces to querying blind —
unknown predicate selectivity, a guessed value that does not exist, or missing
vocabulary. Count-only probes make the shape visible before retrieval. On
token-indexed relations, they usually avoid row retrieval and `ORDER BY`.

**Selectivity probe.** Before any retrieval query, run its WHERE clause as a
count:

```sql
SELECT count() AS hits
FROM reddit.comments
WHERE created_utc >= '2026-05-01' AND created_utc < '2026-06-01'
  AND hasToken(search_text_lc, 'polysemanticity')
LIMIT 1
```

Zero → vocabulary or value problem; fix the terms before widening. Millions →
narrow the window or add a predicate before paying for ORDER BY over the
match set. A handful to thousands → retrieve directly.

**Empty-result bisection.** When a multi-predicate query returns nothing,
re-run the count dropping one predicate at a time. The predicate whose
removal makes the count jump is the killer — usually value shape, not
absence: wrong case (`subreddit = 'machinelearning'` vs `'MachineLearning'`),
an un-lowercased token against a `_lc` column, a prefixed vs bare ID.

**Value-space probe.** Never guess categorical values. One GROUP BY shows
the real value space with its spelling and skew (~2.5s on full-retention
Reddit for a one-month window):

```sql
SELECT subreddit, count() AS c
FROM reddit.comments
WHERE created_utc >= '2026-05-01'
GROUP BY subreddit
ORDER BY c DESC
LIMIT 30
```

**Fan out sequentially — or batch with `countIf` on narrow windows.** For
a day-or-few window, one single-pass `countIf` bundle beats N round-trips:

```sql
SELECT countIf(hasToken(search_text_lc, 'mechinterp')) AS c_mechinterp,
       countIf(hasToken(search_text_lc, 'interpretability')) AS c_interp,
       countIf(hasToken(search_text_lc, 'sae')) AS c_sae
FROM reddit.comments
WHERE created_utc >= '2026-05-20' AND created_utc < '2026-05-21'
LIMIT 1
```

Window-scoping law: `countIf` scans every row the WHERE admits once, so
it wins when the window is narrow; over wide windows (a month or more) a
single common token forces the full scan and sequential single-token
counts win, because each single probe lets the text index prune
independently (~0.7s each, measured). For combined retrieval after the
probes, use one `hasAnyTokens` array, not an OR chain (§Multi-token
search). `UNION` and other set operations are not served, so batching
across variants happens through `countIf` bundles, token arrays, or one
`t IN (...)` pass over `arrayJoin` (§Vocabulary expansion), never through
stitched statements.

**Token predicate laws.** A `hasToken` needle must be a single token:
a needle containing a separator (`mech-interp`, `mech interp`) is a hard
error, not an empty result — split it into per-token probes, or use the
phrase idiom in §Multi-token search when the phrase itself matters.
Counting note: `count()` over `arrayJoin(tokens(x))` counts occurrences;
wrap in `arrayDistinct` — `arrayJoin(arrayDistinct(tokens(x)))` — to
count documents. Aggregates with unbounded state (`topK`, `groupArray`,
`groupUniqArray`) take a literal bound — `topK(k)(x)`, `groupArray(N)(x)`,
N from 1 to 1000 — or use plain `GROUP BY … ORDER BY count() DESC LIMIT k`
for top-K; `uniqExact` and `quantileExact` are served.

### Multi-token search on text-indexed columns

Schema `query_guidance.indexed_predicates` gives each relation's indexed
text column. Three entry points engage the text index:

- `hasToken(col, 'token')` — one token.
- `hasAllTokens(col, ['t1','t2'])` — all tokens, intersected inside the
  index: 70ms/4.3M rows on a year of `reddit.comments`, where chained
  `hasToken AND hasToken` read 202M rows for the same matches.
- `hasAnyTokens(col, ['t1','t2'])` — any token, one index pass: 349ms
  where the five-way `hasToken` OR took 738ms.

The index stores tokens without positions, so a phrase intersects its
tokens, then refines on the **raw** column (`body ILIKE`) for adjacency —
`LIKE` over token-indexed `search_text_lc` itself is refused — and scopes
time. Both anchors must be present: skip-index pruning weakens for
mid-frequency tokens across many granules, the date predicate restores it
(API-measured 2026-09-04: 6.3s scoped to one year, 68s without — far past
the headerless 15 s deadline):

```sql
SELECT subreddit, score, body
FROM reddit.comments
WHERE created_utc >= '2025-09-01'
  AND hasAllTokens(search_text_lc, ['tacit', 'knowledge'])
  AND body ILIKE '%tacit knowledge%'
ORDER BY score DESC
LIMIT 20
```

Substring probes have a fast door on the big single relations, but only
through the relation's exact indexed expression (surveyed through the API
2026-09-04, same rare unanchored needle); `text ILIKE`,
`positionCaseInsensitive`, and `match` never use it (p50 122s scans),
and match volume still governs — `'%tacit knowledge%'` 17s/36s on
tweets/comments, stop-word phrases doomed on any road. The cliff: counts
and streamed `LIMIT`s stop at the trigram posting lists; a global `ORDER
BY` or an above-count `LIMIT` reads every candidate granule (28.5s on a
29-match needle, still 4× the scan) — count first, retrieve under the
count, sort the page yourself.

| relation | door expression | rare-needle wall |
| --- | --- | --- |
| `twitter.tweets` | `lower(text)` | 0.36s |
| `reddit.comments` | `lower(body)` | 1.0s |
| `reddit.posts` | `lower(concat(title, ' ', selftext))` | 0.4s |
| `hackernews.items` | `lower(concat(title, ' ', payload))` | 0.4s |
| `stackexchange.posts` | `lower(concat(ifNull(title, ''), ' ', ifNull(payload, ''), ' ', ifNull(tags, '')))` | 0.7s |
| `quora.answers` | `lower(concat(question_title, ' ', content))` | 0.4s |
| `courts.china_judgments` | `full_text` (no lower) | 0.4s |
| `crawl.pages` | `lower(ifNull(text, ''))` | 0.16s (one host, 7 days) |

No door: `social.posts` (a union view never reaches the
branch indexes, >150s — anchor with hasToken/hasAllTokens there, 4.2s
measured).

### Vocabulary expansion from the corpus

The corpus itself is the best thesaurus: rows matching a seed term contain the
community's own jargon, spellings, and adjacent handles. Use one bounded
probe — the exact query is served at
`GET /v1/scry/examples?slug=vocabulary-expansion` (0.38s measured): a
month-scoped `hasToken` seed, `arrayJoin(tokens(search_text_lc))`,
`GROUP BY` token, `ORDER BY` count. Skim past stopwords — the raw counts are co-occurrence, not salience. The
yield is the mid-list tokens you did not know to search for: project names,
insider shorthand, author handles. Feed each candidate back through a
selectivity probe and keep the ones with real signal. This turns lexical
fanout from guessing variants into reading them off the data.

#### Prefix lexicon: spelling and morphology variants with counts

The same `arrayJoin(arrayDistinct(tokens(...)))` shape with a prefix
filter (`WHERE t LIKE 'attent%'`) reads the corpus's own lexicon — case
variants, compounds, misspellings, other-language forms — each with its
frequency. Start with a day window and widen only when one day is too
sparse.

#### Background frequencies and salience

To rank co-occurrence candidates by salience instead of raw count, fetch
their corpus-wide document frequencies in one bounded pass (the same
`arrayJoin(arrayDistinct(tokens(...)))` shape with `WHERE t IN (...)`)
and compare against their frequency inside the matched set — a candidate
is jargon when its share inside the match set far exceeds its share
outside.

#### Term trend lines

Per-month counts for one term use one bounded query:

```sql
SELECT toStartOfMonth(original_timestamp) AS m, count() AS hits
FROM hackernews.items
WHERE original_timestamp >= '2026-01-01'
  AND hasToken(search_text_lc, 'mechinterp')
GROUP BY m
ORDER BY m ASC
LIMIT 24
```

Beware the open month: the current month is a partial aggregate and will
read as a collapse next to closed months. Compare closed months only, or
normalize by the month's total row count.

### Twitter follow graph

One edge set, two physical orderings, one denominator table. Filter the
side the relation is keyed on; handle predicates use the lowercase `*_lc`
columns (bloom-indexed):

```sql
-- whom does @sama follow (twitter.following is keyed follower-first)
SELECT followee_id, followee_handle, last_observed
FROM twitter.following
WHERE follower_handle_lc = 'sama'
ORDER BY last_observed DESC LIMIT 50

-- who, among the walked seeds, follows @karpathy (keyed followee-first)
SELECT follower_id, follower_handle
FROM twitter.followers
WHERE followee_handle_lc = 'karpathy' LIMIT 50

-- was this seed's list actually walked, and how completely?
SELECT handle, captured, declared, coverage_ratio, last_observed
FROM twitter.follow_coverage
WHERE direction = 'following' AND handle_lc = 'sama'
```

The follower side is exactly the ~33k walked seeds (`twitter.follow_coverage`
is their roster); the followee side is anyone a seed follows. Absence of an
edge is evidence only for a seed with high `coverage_ratio`.

### Semantic search from text

Load `SCRY_API_KEY`. Mint one named query vector:

```bash
curl -s https://api.scry.io/v1/scry/embed \
  -H "Authorization: Bearer $SCRY_API_KEY" \
  -H "Content-Type: application/json" \
  --data '{"text":"How do communities govern powerful AI systems?","name":"my_query"}'
```

The metered provider call uses `voyage-4-lite` when provider cash covers
it; when the wallet cannot (accounts without a funded wallet hold Scry credit,
which funds queries, not provider spend), the mint runs on the local `voyage-4-nano` lane
and the response says so in `note`: 20 nanodollars a token from account
credit (`insufficient_credits` only when the account holds none). Pass `"model":
"voyage-4-nano"` to take the local lane outright. Either way it stores a
2,048-dimension vector under `my_query`; Voyage-4 models share one ranking
space, so the handle works against every embeddings relation. Trust the
response `model` field. List stored vectors:

```bash
curl -s https://api.scry.io/v1/scry/vectors \
  -H "Authorization: Bearer $SCRY_API_KEY"
```

Use the stored name as the unquoted handle `@my_query` in SQL.

#### Writing the query text: exuberance wins

Embedding search rewards the opposite instinct from keyword search:
spend words. The model places your text in the same space as the
corpus's own paragraphs, so a thin stub gives a direction while a rich
passage gives a location. Most weak semantic recall traces to thin
query text, not to the index. Slow down, get creative, and be
maximalist about phrasings — probes are quick and composition is free.

- **Write the passage you hope to find, not the question you have.**
  The nearest neighbors of a question are other questions. "why did
  Usenet decline?" retrieves people asking; "the September that never
  ended: AOL's 1993 gateway flooded Usenet with newcomers faster than
  its norms could absorb them" retrieves people answering. Draft the
  found paragraph — assert, name names, date it, claim the mechanism —
  and embed that.
- **Vividness is signal, not noise.** Concrete nouns, named actors,
  mechanisms, era diction, even emotional register all position the
  vector. "distributed systems debugging" is a genre; "the replica
  went split-brain at 3am and the on-call engineer traced it to a
  fencing token nobody renewed" is a place in that genre.
- **Fan out registers, one handle per phrasing.** The same idea appears
  in many dialects — academic abstract, forum vernacular, journalist's
  lede, practitioner war story, a primary source's own period diction —
  and each phrasing reaches a different neighborhood of the corpus.
  Mint `@x_academic`, `@x_forum`, `@x_news`, run each, union the
  retrievals.
- **Centroid the phrasings into one anchor.** `POST /v1/scry/embed`
  `{"expression": "scry_centroid([@x_academic, @x_forum, @x_news])",
  "name": "x"}` saves the mean direction — more robust than any single
  phrasing. The response's `input_similarity` diagnostics confirm the
  phrasings cohere around one concept, or reveal you minted two
  different ideas.
- **Sharpen polysemy by contrast.** When the word is ambiguous, embed
  what you mean and what you don't, then compose
  `scry_contrast_axis_balanced(@meant, @not_meant)` and rank along the
  axis (§ Composing embeddings into saved handles).
- **Poles beat definitions.** A vivid exemplar marks a direction better
  than a dictionary definition: hunting for burnout narratives, embed
  an unmistakable one, not "employee burnout".
- **Steal the corpus's vocabulary back.** The best rows of a first
  probe contain the words the community actually uses — re-embed with
  the corpus's own diction and probe again.

The stopping rule is the lexical one (§ Lexical fanout): keep minting
while fresh phrasings surface fresh neighborhoods; two rounds of
nothing new is the stop, never a fixed probe count.

#### Embedding corpus catalog

The live schema is the authority for which embedding relations exist, their
row counts, freshness, and which currently serve ANN (`serves_ann: true`).
Hydration joins for the registered families:

| relation | scope column users filter on | hydration join |
| --- | --- | --- |
| `embeddings.academic_paper_chunks` | exact `paper_key` (no ANN today) | `academic.papers.paper_key = paper_key AND text_sha256 = source_text_sha256` |
| `embeddings.forum_posts` | `post_key` prefix, such as `lesswrong%` | `forums.posts.post_key = post_key` |
| `embeddings.reddit_comments` | `subreddit`, then `kind` | `reddit.comments.id = substring(full_id, 4)` for comments |
| `embeddings.hackernews_items` | exact or ranged `hn_id` | `hackernews.items.hn_id = hn_id` |
| `embeddings.stackexchange_posts` | `site`, then `stackexchange_id` | `(stackexchange.posts.id, stackexchange.posts.site) = (stackexchange_id, site)` |
| `embeddings.mailing_list_messages` | `message_key` prefix, such as `xorg-devel::` | `mailing_lists.messages.message_key = message_key` |

`embeddings.academic_paper_chunks` serves no ANN today (`serves_ann:
false`; `scry_vector_topk_distance` over it is refused with the live
ANN-enabled list in the error). Its vector column is a readable
`embedding`, so rank one paper's chunks exactly:
`scry_cosine_similarity(embedding, @my_query) AS sim … WHERE paper_key =
'<paper-key>' ORDER BY sim DESC LIMIT 5` (measured 2026-09-13: 5 rows,
0.6 s). Unscoped `count()` over it is expensive.

**WHERE under ANN post-filters.** Only the keyed predicates a relation's
contract names scope the search before ranking (`hn_id` on
`embeddings.hackernews_items`, `host` on `embeddings.crawl_pages`,
`arxiv_id` on `embeddings.arxiv_papers`, `tweet_id` on
`embeddings.x_open`). Every other predicate (`post_key LIKE`,
`subreddit =`, `model_name =`, `kind =`) filters a ~400-candidate
nearest-neighbour window after ranking, so a selective filter returns
fewer than k rows, often zero. Put the selectivity into the query text,
or raise `LIMIT` to 100 and filter client-side.

#### Search LessWrong

Rank LessWrong chunks, one row per post:

```sql
SELECT post_key, chunk_index, token_count, model_name,
       scry_vector_topk_distance(embedding_voyage4, @my_query) AS distance
FROM embeddings.forum_posts
WHERE post_key LIKE 'lesswrong%'
ORDER BY distance ASC
LIMIT 1 BY post_key
LIMIT 20
```

Do not filter `model_name`. Candidates and distances always come from the
`voyage-4-lite` vector index and the top-k is already one row per
`(post_key, chunk_index)`; `model_name` only selects which metadata row
hydrates, can only shrink the result, and cost 18 s against 4 s without
it (measured 2026-09-13; the interview form with the filter returned 0
rows). The returned `model_name` column mixes nano, lite, and large rows
for the same ranking. `post_key LIKE 'lesswrong%'` post-filters the
candidate window; it returns a full 20 because LessWrong dominates the
relation, not because the scope is applied first. `LIMIT 1 BY post_key`
collapses chunks of one post; measured 20 rows, 0.3 s.

Hydrate text in a second query. Copy the returned keys into `IN`:

```sql
SELECT post_key, title, original_author, original_timestamp, payload
FROM forums.posts
WHERE post_key IN (
  '<post_key from the ANN result>'
)
LIMIT 20
```

The hydration key is
`forums.posts.post_key = embeddings.forum_posts.post_key`.

#### Search Reddit

A subreddit predicate does not scope the search; it post-filters the
~400-candidate window (measured 2026-09-13: `WHERE subreddit =
'CryptoCurrency' AND kind = 'comment'` returned 0 rows at LIMIT 20 and at
LIMIT 100; `'MachineLearning'` returned 1). Rank unscoped, wide, and
filter the subreddit client-side; an unscoped LIMIT 100 returned 100 rows
across 18 subreddits in 0.6 s:

```sql
SELECT full_id, kind, subreddit, original_timestamp, upvotes,
       chunk_index, token_count, model_name,
       scry_vector_topk_distance(embedding_voyage4, @my_query) AS distance
FROM embeddings.reddit_comments
ORDER BY distance ASC
LIMIT 100
```

When one subreddit must dominate, write its diction into the query text
(§ Writing the query text) rather than into `WHERE`. `kind = 'comment'`
post-filters the same way; drop it and read the `kind` column.

The embedding relation has no text column. Hydrate comment bodies in a second
query. Copy the returned `full_id` values into `substring`:

```sql
SELECT id, subreddit, author, body, created_utc, score
FROM reddit.comments
WHERE subreddit = 'CryptoCurrency'
  AND id IN (
    substring('<full_id from the ANN result>', 4)
  )
LIMIT 20
```

Reddit embedding keys include the thing prefix, such as `t1_112n`. Raw comment
IDs omit it, such as `112n`. The verified hydration key is
`reddit.comments.id = substring(embeddings.reddit_comments.full_id, 4)`.
Keep the subreddit predicate. Add a `created_utc` window from the returned
`original_timestamp` values when hydrating a large result list.

The Reddit embedding corpus is predominantly `voyage-4-nano` with a small
`voyage-4-lite` share. Voyage-4 models share a ranking space, so use the
minted Lite query vector against Nano corpus rows. Check the live schema
freshness metadata before use.

#### Recall audit: semantic sweep over the lexical net

A lexical net cannot measure its own recall. When a question must be
answered exhaustively, close the loop:

1. Run the lexical fanout and keep the matched row IDs.
2. Mint one query vector from the question text (§Semantic search from
   text) and rank the same scope with `scry_vector_topk_distance`.
3. Hydrate the ANN top rows and diff them against the lexical hits.

Check whether the semantic-only rows actually answer the question.
For example, “3 relevant misses among 20 neighbors read” describes the
ranked window, not recall across the archive. Read those misses for
the vocabulary you did not search, then add those terms and probe again.

### Academic metadata joins

`openalex.works` has title, year, authorships, topics, citations,
and `doi_norm` (lowercase bare DOI, bloom-indexed). Full text is in
`academic.papers`, keyed by percent-encoded DOI. The bridge:

```sql
SELECT w.title, w.publication_year, w.cited_by_count, p.text
FROM openalex.works AS w
INNER JOIN academic.papers AS p
  ON w.doi_norm = decodeURLComponent(p.paper_key)
WHERE w.doi_norm = '10.1093/nq/s11-x.256.418b'
LIMIT 1
```

Semantic result hydration composes the same bridge: chunk search returns
`paper_key`; `decodeURLComponent(paper_key)` equals `works.doi_norm`. For
the full estate map and the reviewer-discovery loop, follow
§ Academic papers and reviewer discovery.

### Registered vector helpers

Vector SQL uses registered helpers advertised by `GET /v1/scry/schema`:

- base algebra: `scry_vec_dot`, `scry_cosine_similarity`, `scry_vector_norm`,
  `scry_unit_vector`, `scry_scale_vector`, `scry_project_onto`,
  `scry_debias_vector`, `scry_debias_removed_fraction`, `scry_debias_safe`,
  `scry_contrast_axis`, `scry_contrast_axis_balanced`, and `scry_centroid`
- ranking: `scry_vector_topk_distance`
- diagnostics: `scry_axis_diagnostics`, `scry_debias_audit`,
  `scry_handle_matrix`, and `scry_seed_centroid`

Unquoted `@handles` are owner-scoped. The query runtime binds their 2,048 Float32
values out of band and accepts placeholders only in registered vector argument
positions; quoted `@handle` text remains literal.
The query runtime expands registered `scry_*` helpers only after deterministic
validation; helper SQL outside those admitted shapes is rejected by design.

Registered embedding relations support exactly one
`scry_vector_topk_distance(<vector column>, @handle) AS distance` projection
from one ANN relation, optional `WHERE` predicates, `ORDER BY distance ASC`,
and `LIMIT 1` through `100`. The vector column is `embedding_voyage4` on the
per-corpus `embeddings.*` relations and `embedding` on `embeddings.chunks`
and `embeddings.academic_paper_chunks`. On the per-corpus relations that
name is valid only inside this projection: the vectors are in the vector
index, `scry_cosine_similarity(embedding_voyage4, …)` is refused, and only
`embeddings.chunks` (and `academic_paper_chunks`) keep a readable vector
for row-level math. One row per item on a chunked relation is served as
`ORDER BY distance ASC LIMIT 1 BY <key> LIMIT n` (measured 2026-09-13:
`LIMIT 1 BY hn_id LIMIT 10` on `embeddings.hackernews_items`, 10 rows,
0.5 s); other `LIMIT BY` shapes are refused as `ann_topk_limit_by`. The
set of relations serving ANN moves (a relation leaves while its index
re-materializes); a refused ranking lists the live set. The helper is
ranking-only. Other vector helpers retain their algebra semantics.

`POST /v1/scry/query` with `{"sql": "...", "explain": true}` returns the
plan envelope (`explain`, `ann`, `forecast`, `relations`, `summary`)
without executing it, except that an ANN statement runs its lane search
(`ann.lane_ms`); `?explain=true` on the URL is ignored and the query runs.

Confirm the live signature and columns before use. Do not use
database-specific vector operators or assume that an unregistered embedding
table is queryable.

Vectors are ranking hypotheses. Check nearest rows against lexical evidence,
source coverage, and the intended concept before reporting a
semantic conclusion.

### Composing embeddings into saved handles

`POST /v1/scry/embed` takes `{expression, name}` as the alternative to
`{text, name}`: the expression is the same scry_* vector algebra over your
stored `@handles`, evaluated server-side through the query validator, and the
result is saved as a reusable handle. The expression becomes the handle's
`source_text`. The response
returns diagnostics by default — norm, cosine similarity to every input
handle, and warnings — and refuses degenerate results (NULL from the noise
floor, norm ≤ 0.01, near-duplicate of an input) with the reason instead of
storing them.

Workflow discipline: run the matching diagnostic as a query (`SELECT
scry_axis_diagnostics(@pos, @neg) AS d LIMIT 1`), read its recommendation,
then save. `GET /v1/scry/schema` serves the canonical recipes as
`vector_recipes`. The core pairs:

| goal | diagnostic first | then compose |
| --- | --- | --- |
| contrast axis A vs B | `scry_axis_diagnostics(@pos, @neg)` | `scry_contrast_axis_balanced(@pos, @neg)` |
| concept centroid | `scry_seed_centroid([@s1, @s2, @s3])` | `scry_centroid([@s1, @s2, @s3])` |
| remove a nuisance | `scry_debias_audit(@axis, @nuisance[, max_removal=0.5])` | `scry_debias_safe(@axis, @nuisance[, max_removal=0.5])` |
| shared component | `scry_cosine_similarity(@topic, @axis)` | `scry_project_onto(@topic, @axis)` |
| compare candidates | `scry_handle_matrix([@a, @b, @c])` | keep the healthy one, delete the rest |

The diagnostics come back as one unnamed `Tuple` column, positional, no
field names (measured 2026-09-13). `scry_axis_diagnostics` is
`(pos_norm, neg_norm, pole_similarity, raw_axis_norm, balanced_axis_norm,
recommendation, warnings)`: the recommendation is element 6, one of
`inspect_inputs`, `rebuild_poles` (poles near-duplicate or the axis is
noise), `tighten_shared_context` (poles share too little to cancel
anything), `contrast_axis_balanced` (one pole's magnitude would dominate),
`contrast_axis`. `scry_debias_audit` is `(axis_norm, nuisance_norm,
similarity_before, removed_fraction, unsafe_norm, safe_norm,
similarity_after_unsafe, similarity_after_safe, cap_applied,
unsafe_vector, safe_vector, warnings)`: a removed fraction above 0.5 means
the axis mostly was the nuisance; a tiny safe norm means nothing survives.
`tupleElement(scry_axis_diagnostics(@pos, @neg), 6) AS recommendation` is
served when only one field is wanted. A wrong arity is refused as
`vector_helper_arguments`. The compose response, by contrast, is named:
`diagnostics.norm`, `diagnostics.input_similarity.<handle>`,
`diagnostics.warnings`.

```bash
curl -s https://api.scry.io/v1/scry/embed \
  -H "Authorization: Bearer $SCRY_API_KEY" \
  -H "Content-Type: application/json" \
  --data '{"expression":"scry_contrast_axis_balanced(@pos, @neg)","name":"my_axis"}'
```

A composed point (centroid, projection, debiased handle) ranks rows exactly
like a minted one: `scry_vector_topk_distance(embedding_voyage4, @my_concept)`.
An axis is a direction, not a point: ANN top-k by `@my_axis` returns junk
(measured 2026-09-13 on `embeddings.hackernews_items`: generic
"feel-good" one-liners at distance 0.59). Score a candidate set along the
axis instead, where a readable vector column exists:

```sql
SELECT target_key, chunk_index,
       scry_cosine_similarity(embedding, @my_axis) AS sim
FROM embeddings.chunks
WHERE source = 'forum_posts'
  AND target_key LIKE 'eaforum%'
ORDER BY sim DESC
LIMIT 10
```

Measured 2026-09-13: 10 rows, 63k vectors read, 0.9 s. The candidate set
is a `WHERE` on `embeddings.chunks` (`embeddings.sources` lists its
`source` values; Hacker News and Reddit are not among them today), or the
keys from an ANN top-k by a topic handle. The same form on a per-corpus
relation (`scry_cosine_similarity(embedding_voyage4, @my_axis) FROM
embeddings.hackernews_items`) is refused: that column is not readable.
Composition costs no embedding tokens.

### Failure recovery

| Status | First move |
| --- | --- |
| `400` | Re-read `/v1/scry/schema`; fix the SQL syntax, relation, columns, or missing `LIMIT`. |
| `401` | Reload `SCRY_API_KEY` and remove whitespace. |
| `402` | Inspect account, pricing, and funding state. |
| `403` | Use a key with Scry scope; do not probe engine catalogs. |
| `429` | Respect `Retry-After`. |
| `503` | Tighten the query or retry later. |

If a relation or helper is absent from `/v1/scry/schema`, it is unavailable.
Choose another registered surface or report the coverage gap. Never route the
query to a fallback database.

#### Known failure modes

- A 408 (`runtime_deadline_exceeded`; `request_timeout` on embed) and every other
  kill includes `error.details` — branch on it, never the prose: `kill_source`
  (`deadline` | `memory` | `exposure` | `wallet` | `watchdog`), `authorized_seconds`
  (the deadline that applied; at 2000 shard by an indexed time window instead),
  `partial_possible` (true only for a deadline kill of a statement that neither
  aggregates nor sorts: without `x-scry-max-staleness` its rows are served in
  place of the error), `elapsed_ms`, `burden_nanodollars` when metered, and
  `spend_nanodollars` (what the failed run settled at) once it settled.
- The parser accepts the standard `WITH <name> AS (SELECT ...)` CTE form.
  The scalar `WITH <expr> AS <name>` form fails as a parse error. Inline the
  expression or use the standard CTE form.
- `query_exposure_exhausted`: raise the per-query ceiling with an
  `x-scry-budget: <nanodollars>` header (e.g. `1000000000` = $1). HTTP 400
  when your own ceiling stopped the run; 402 only for an exhausted x402
  prepaid allowance.
- An admission denial (`invalid_request`, message `query denied (<tag>): …`)
  has the same `<tag>` as `error.details.tag`; branch on the field.
- A relation can appear in the schema `surfaces` list yet be denied as
  unregistered at query time; trust the relation list inside the denial error.
- Parallel queries on one key can return `429` above the per-account
  concurrency gate (24). Obey `Retry-After` on retry.
- `hasToken` retrieval cost is in row reads + ORDER BY, not in matching:
  a common token over a broad window can run for minutes under any `ORDER BY`,
  while the same predicate is suitable for a count-only shape probe. Count
  first; read a retrieval timeout as "match set too wide", then narrow the
  window or predicates before retrying.
- An `OR` between `doi_norm` and `hasToken` predicates on
  `openalex.works` defeats index pruning and times out. Run the exact
  `doi_norm` query first, then the token query as a separate fallback.
- Result rows are plain JSON arrays in column order. An occasional edge `502` with body `error code: 502` is
  transient; retry once.

## Academic papers and reviewer discovery

The academic estate joins scholarly metadata, the citation graph, author
profiles, full text, and full-text embeddings in one SQL surface. Its
premier journey is reviewer discovery: given a paper or topic, find **all**
strong candidate reviewers — not a handful — then screen and rank them.
Confirm every relation and column against `/v1/scry/schema` before use.

### The estate

Row counts, coverage, and freshness come from `GET /v1/scry/schema` and each
query's coverage block — read them there before stating any denominator.

| Relation | What it contains |
| --- | --- |
| `openalex.works` | Title, venue, year, DOI, authorships (author id, name, ORCID, institutions), topics, concepts, funders, OA locations, `cited_by_count`, `referenced_works` citation graph. Physical rows can outnumber unique works while background merges run — count works with `uniq(id)`, never `count()`. |
| `openalex.authors` | Names + alternatives, ORCID, `works_count`, `cited_by_count`, h-index (`summary_stats`), affiliation history, per-topic counts and shares, yearly output. |
| `academic.papers` | One deterministic full-text revision per source paper, keyed by DOI. Filter `quality_label = 'good'` for faithful text. |
| `embeddings.academic_paper_chunks` | voyage-4-nano semantic chunks over current full text; check the live schema freshness metadata. |

Join keys:

- **Metadata ↔ full text (the DOI bridge):**
  `works.doi_norm = decodeURLComponent(papers.paper_key)`.
  `doi_norm` is the lowercase bare DOI (bloom-indexed). Bridge reliability is
  directional. Full text → metadata: near-total (4999/5000 in a live sample).
  Metadata → full text: most works have no full text — the full-text corpus
  covers a minority of DOI-bearing works and skews toward older long-tail
  literature. Expect zero full-text rows for many recent papers, and treat
  zero as "not in the full-text corpus."
- **Work ↔ author:** authorship author ids equal `authors.id`
  (`https://openalex.org/A...`).
- **ORCID:** `authors.orcid_norm` is the uppercase bare id.

Flatten nested authorships with the arrayJoin *function* in a subquery —
the reliable path; the `ARRAY JOIN` clause is accepted only in one
restricted `LEFT ARRAY JOIN` form:

```sql
SELECT
  tupleElement(tupleElement(a, 'author'), 'id') AS author_id,
  tupleElement(tupleElement(a, 'author'), 'display_name') AS name,
  tupleElement(tupleElement(a, 'author'), 'orcid') AS orcid
FROM (
  SELECT arrayJoin(authorships) AS a
  FROM openalex.works
  WHERE doi_norm = '10.1016/j.cell.2021.04.048'
)
LIMIT 50
```

### Finding a paper comfortably

- **By DOI:** `WHERE doi_norm = '<lowercase-bare-doi>'` on works. `paper_key`
  is the lowercase DOI with the first slash literal and every later slash
  percent-encoded lowercase (`%2f`), for example
  `10.18653/v1%2f2024.acl-long.331`. Build it client-side from the DOI. The
  exact-key predicate `WHERE paper_key = '<paper-key>'` uses the bloom index;
  `WHERE decodeURLComponent(paper_key) = '<doi>'` forces a full scan.
- **By title:** `WHERE hasToken(search_text_lc, '<lowercase-token>')` on
  works; add `publication_year` bounds and `ORDER BY cited_by_count DESC`.
- **By content:** `hasToken(text, '<token>')` on `papers` (token-indexed;
  rare method terms work best), or exact cosine ranking of one paper's
  chunks in `embeddings.academic_paper_chunks` under a `paper_key` scope
  (no ANN there today; § Embedding corpus catalog).
- **Abstract:** `abstract_inverted_index` is an OpenAlex word→positions
  JSON map, not prose. Read title + full text instead when you need clean
  words; decode the map only when the abstract is all you have.

### Reviewer discovery is a coverage problem

The corpus advantage is exhaustiveness. A top-k query answers "some
reviewers"; the journey demands "all strong candidates, then ranked."
Treat it like the deep-research loop: enumerate pools, measure
denominators, keep a ledger, and stop only when new lanes stop yielding.

1. **Bound the paper's territory.** Pull its works row: `primary_topic`,
   `topics`, `referenced_works`, authorships (for conflicts). Pull its
   full text or abstract for method vocabulary. If it is not in the
   corpus, build the territory from its closest indexed neighbors.
2. **Enumerate every candidate pool, with denominators.** One lane per
   pool; record each pool's size before sampling from it:
   - *Topical cohort:* authors of well-cited recent works sharing the
     paper's topics.
   - *Citation neighborhood:* authors of `referenced_works`, and authors
     of works whose `referenced_works` include the paper or its key
     references (inbound citers).
   - *Semantic neighbors:* nearest full-text chunks → `paper_key` →
     DOI bridge → works → authors. State the live embedded-coverage
     denominator (read it from the schema; the chunk row count is not a
     unique-paper count).
   - *Lexical method cohort:* rare method/term tokens over full text —
     catches work the topic taxonomy misses.
   - *Venue cohort:* frequent authors in the same journals or
     proceedings (`primary_location` source ids).
3. **Union into a candidate ledger.** One row per (author_id, lane,
   evidence work ids). An author returned by three independent lanes is
   a different object than one returned by one.
4. **Screen independence.** Drop recent coauthors (shared works within
   ~5y), same-institution candidates (`last_known_institutions` vs the
   paper's authorship institutions), and the paper's own authors.
5. **Rank with explicit axes.** Topical affinity (`topic_share`),
   authority (`summary_stats.h_index`, citations of their cohort works),
   recency (`counts_by_year` — active in the last 2–3 years), and lane
   multiplicity from the ledger. Report the axes with the shortlist.
6. **Stop on exhaustion, not on count.** Fresh lanes or term variants
   that produce no new candidates two rounds running end the search.
   Report pool sizes and coverage limits with the result — the
   denominators are the evidence that the search dominated the space.

### Worked pool queries

Topical cohort (topic → recent cited works → flattened authors):

```sql
SELECT
  tupleElement(tupleElement(a, 'author'), 'id') AS author_id,
  count(DISTINCT work_id) AS works_in_pool,
  max(cited) AS best_citations
FROM (
  SELECT id AS work_id, cited_by_count AS cited, arrayJoin(authorships) AS a
  FROM openalex.works
  WHERE hasToken(search_text_lc, 'interpretability')
    AND publication_year >= 2021 AND cited_by_count >= 25
)
GROUP BY author_id
ORDER BY works_in_pool DESC, best_citations DESC
LIMIT 100
```

Citation neighborhood (who the paper builds on). Outbound references are
inexpensive (one id lookup then a bounded id set). Inbound citers come keyed
from `openalex.cited_by` (`cited_work_id` → `citing_work_id`, with the citing
work's `publication_date`) in milliseconds; a scan of `referenced_works` for
the same answer is the slow path and wants a `publication_year` pre-filter.
The references a paper builds on, by author:

```sql
SELECT
  tupleElement(tupleElement(a, 'author'), 'display_name') AS name,
  count() AS referenced_works_authored
FROM (
  SELECT arrayJoin(authorships) AS a
  FROM openalex.works
  WHERE id IN (
    SELECT arrayJoin(referenced_works)
    FROM openalex.works
    WHERE doi_norm = '<lowercase-doi>'
  )
)
GROUP BY name
ORDER BY referenced_works_authored DESC
LIMIT 100
```

Candidate hydration (profile, activity, authority):

```sql
SELECT id, display_name, orcid_norm, works_count, cited_by_count,
       tupleElement(summary_stats, 'h_index') AS h_index,
       last_known_institutions
FROM openalex.authors
WHERE id IN ('https://openalex.org/A...', 'https://openalex.org/A...')
```

### Digital signals

ORCID is the bridge out of academia: `authors.orcid_norm` joins curated
external ids (Google Scholar, Twitter/X, GitHub, Mastodon) as identity
relations become available — check `/v1/scry/schema` for what is
registered today. Already queryable now: candidate names and handles over
`mastodon.profiles`, `hackernews.items`, `forums.posts`, and
`stackexchange.posts` — treat name-based matches as
leads, not identities, and say so in the report.
