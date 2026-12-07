# Decision log

Load-bearing decisions for the TRIPOD+AI Checklist MCP server, with rationale, so
a future session (or contributor) doesn't re-litigate them. Newest first.

Format: **what** — why — status.

This server was forked from the TARGET Checklist MCP server
([target-mcp](https://github.com/Black-Swan-Causal-Labs/target-mcp), Apache-2.0, same authors), which is why
the ingestion, rendering, corpus and validation layers arrive mature. Decisions
inherited from that fork are kept below the divider marked INHERITED, unchanged,
because they still explain why those layers look the way they do. Decisions above
it are TRIPOD+AI's own.

---

## 2026-12-07 · Public-repo tidy-up

**Removed `docs/METHODS.md` and `docs/INGESTION-AND-SCORING-DESIGN.md`** — both
were TARGET-server documents carried over by the fork, each headed by a banner
saying its guideline-specific content was wrong for TRIPOD+AI. In a public repo
they mislead more than they help; the README now carries the methods summary and
this log carries the rationale. Both remain in git history and in
[target-mcp](https://github.com/Black-Swan-Causal-Labs/target-mcp).
**CONTRIBUTING.md rewritten** (it still described TARGET and a CC BY-ND
`OFFICIAL_TEXT` that this server does not use). **STATUS.md cut to a short
public snapshot**; the long internal handoff is in git history. **README facts
corrected**: 136 required elements (not 167) and 26 binary leaves (not six).
— Status: done.

## 2026-12-07 · 0.3.0 contents: ingestion fixes from building TRIPOD-LLM and TRIPOD-SRMA

Besides serving the fan-out skill over MCP (entry below), 0.3.0 carries fixes
to the shared ingestion and runner code found while test-running the two new
sibling servers ([tripod-llm-mcp](https://github.com/Black-Swan-Causal-Labs/tripod-llm-mcp),
[tripod-srma-mcp](https://github.com/Black-Swan-Causal-Labs/tripod-srma-mcp))
on six published papers. Each has a regression test.

1. Tables and figures parked in `<floats-group>` (NIHMS author manuscripts)
   were dropped.
2. JAMA papers carry several `<abstract>`s; the key-points box was ingested and
   the real structured abstract dropped.
3. JAMA's Article Information (funding, role of funder, conflicts, data
   sharing) lives in `<author-notes>` and was dropped. The correspondence block
   is explicitly excluded: contact details never enter the scored text.
4. Lancet-family "Research in context" panels were read as abstract text;
   journal panels now go to the back matter.
5. A short research letter with no headings was gated as abstract-only. A
   short document is now abstract-only only if it has an Abstract heading or
   is abstract-length (<3k characters).
6. `corpus_run` never passed `study_type` to the judge, so every real batch
   run failed (broken in the published 0.2.x). The CLI now requires
   `--study-type`.

`INGEST_VERSION` 0.4.0 -> 0.5.0, since PMCID-derived text changes for JAMA,
Lancet-family and NIHMS papers. Spec and prompt are unchanged
(tripod-ai-0.2.1 / judge-prompt 0.2.1), so verdicts on unchanged text are
unchanged.

## 2026-11-30 · 0.3.0: the fan-out skill is served over MCP (Skills extension)

The fan-out orchestration skill used to ship only in the repo
(`.claude/skills/`), so a `pip install` user never got it and ran the slow
single pass. SEP-2640 (`io.modelcontextprotocol/skills`, Final 2026-09-13; an
open MCP standard, not OpenAI's, though OpenAI shipped client support early)
lets a server publish skills: `skills/list` + `skills/get`, files at
`skill://<name>/SKILL.md` read through `resources/read`.

- **SDK move.** The mcp Python SDK (2.3.0) has not released the extension;
  standalone FastMCP 4.2.6 has (`fastmcp.skills.provider`). The server moves
  from `mcp.server.fastmcp` (mcp<2) to `fastmcp>=4.2.6,<5`, which brings mcp
  2.x. The decorator API carried over unchanged; tests now go through a real
  in-memory `fastmcp.Client`. The old deprecated resource-only providers
  (removed in 4.3) are not used.
- **One source of truth.** The skill moved to
  `tripod_ai_mcp/skills/tripod-ai-checklist-fanout/` (package data, so it is in
  the wheel); `.claude/skills/...` is a symlink to it, guarded by a test.
- **Graceful degradation.** Clients without the extension see the same file
  as a plain resource; the server instructions name the URI so any agent can
  read it.
- **Verified** in-memory, over real stdio, and in Claude Code (desktop,
  bundled 2.1.331), which listed `skill://tripod-ai-checklist-fanout/SKILL.md`
  after reconnecting. 94 tests pass.
- This is the first piece of the shared core for the TRIPOD family (AI, LLM,
  SRMA): each server serves its own fan-out skill the same way.

## 2026-11-30 · 0.2.2: PMCID ingestion fixes from the first real-world test runs

After publishing 0.2.1 we scored three fresh open-access papers outside the
Zamagni corpus, end to end, the way a user would (fan-out, pinned
claude-sonnet-5-5, stamped render): SMART-HPV (Lancet Reg Health W Pac 2025,
PMC11802380, `both`), Liang & Luo (Front Med 2025, PMC11802579, `development`)
and EL kati et al. (PeerJ CS 2024, PMC11784758, `development`). Renders are in
`../test-runs/`. The scoring held up; the **JATS flattener did not**:

1. **Back matter and tables were dropped.** `jats_to_text` read only `<body>`
   sections, so every table and every `<back>` statement (funding, COI, ethics,
   data availability) vanished. On Liang & Luo, leaves 17 and 18a-18e scored
   not_reported on a paper that reports them. Tables carry what items 20-23 ask
   for. Fix: tables flattened row-per-line (" | " cells), figure captions kept,
   back matter emitted under a `Declarations` heading (filed as `other`),
   reference list still excluded.
2. **Nested back-matter footnotes.** PeerJ puts COI and data-availability
   `<fn-group>`s inside a back `<sec>`; the walker skipped them. Fix: `block()`
   handles `fn-group` anywhere (abbreviation / edited-by notes skipped).
3. **Duplicate LaTeX.** `<alternatives>` carried MathML plus a full LaTeX
   document per formula; on PeerJ that was ~45% of the text (96k -> 51k chars).
   Fix: `<tex-math>` skipped, MathML kept.
4. **Europe PMC outage.** EPMC returned 502s, hangs and trickling downloads for
   the whole session, so `parse_pmcid` failed outright. Fix: main text falls
   back to NCBI E-utilities (same JATS, source tagged `ncbi-pmc:`); EPMC main
   fetch capped at 20 s; supplement download capped at 30 s wall-clock (a
   trickle never trips httpx's per-read timeout - observed 4 min 45 s); any
   supplement failure degrades to `not_retrieved` with a warning, never
   `none_exists`. Live re-test: 21 s via NCBI, identical text.
5. **"60 leaves" wording.** Leaf 16 moved to E in 0.2.0, so development is 59;
   server instructions, docstrings, README and the fan-out skill still said 60
   (the skill also batched 16 for development). Corrected. Wording only - the
   prompt text and prompt hash are unchanged.

`INGEST_VERSION` 0.3.0 -> 0.4.0 because PMCID-derived text (and so
`text_sha256`) changes; old and new stamps stay distinguishable. Spec and prompt
are unchanged (tripod-ai-0.2.1 / judge-prompt 0.2.1). Pasted text and PDFs are
unaffected. A paper also surfaced a real reporting error the tool caught:
Liang & Luo state 19.03% early mortality in the text but 1,999 (15.99%) in
Table 1.

## 2026-11-17 · Spec 0.2.1: four corrections from the finished adjudication
The user approved all four spec changes recommended after the 72-cell
adjudication. Element ids, kinds and counts are unchanged (tested), so the
one-to-one correspondence with the de Kanter tool holds. 0.2.0 and 0.1.0 stay
loadable; 0.2.1 is the default.

- **11** — imputation software, variables and number of datasets (e2-e4) are
  required only when MULTIPLE imputation was used, which is the official tool's
  own trigger. A single fill (mean, regression, moving average) is credited under
  e1 alone. Fixes Pini (reference), Tao and Vasilache (neither).
- **23a** — the assessor note called bare point estimates `partial`, contradicting
  the grid and the tool (an interval on every measure). Now: they fail e1 and e3,
  and are `partial` only if calibration or a triggered e4 is met.
- **5b** — a window defined by delivery (or outcome-ascertainment) date, with
  follow-up ending at that event, states the end of follow-up (Li, reference).
- **27c** — a qualifying next step names a population/setting, a study design, or
  a readiness judgement; method exploration and new outcomes for the same
  predictors do not count. This flips Kuhle 27c from `instrument` to `neither`
  (corrected `not_reported`), joining Crockart and Odendaal.

Item 15's two open questions (SVM cut-offs; risk groups formed from a probability)
stay documented ambiguities, not rule changes.

Verified by a targeted blind re-score (run 5, `../zamagni-corpus/compare_021.py`):
all 7 targeted errors fixed in both independent passes. Run 5 also showed prompt
rule 12's stratified-split clause being read two ways on leaf 21. The user chose
the STRICT reading (prompt 0.2.1): a count is recoverable only if stated or an
exact whole-number product; stratification does not make expected event counts
stated. Vasilache 21 therefore moved from `neither` to `instrument`. Final tally:
53 instrument, 7 both, 7 reference, 5 neither. — **status: done**

## 2026-10-09 · The three leaf-21 defects are fixed as cross-leaf PROMPT rules
Re-examined before fixing, two of the three turned out to be rule choices rather
than plain bugs, so the user decided them:

- **"Recoverable" = exact arithmetic only.** A total × a stated split ratio
  gives partition sizes exactly; a percentage of a stated denominator gives a
  count exactly. Overall events × a split ratio gives only the EXPECTED
  per-partition count under a random split, so it does not count unless the
  split is stated to be stratified on the outcome. This is why the original
  "asymmetry" was right in substance — it was just unwritten. One rule, every
  element. Rejected: strict (would have reversed four of the user's leaf-21
  `instrument` decisions) and lenient.
- **Outcome-type triggers are judged per analysis.** The STATUS note said Tao
  predicts a continuous outcome so `21.e2` should not trigger. On re-reading,
  Tao also classifies its predictions into SGA/AGA/LGA and reports accuracy for
  them; the official tool skips the element only "if outcomes are continuous".
  Any binary, categorical or time-to-event analysis triggers it. Tao stays
  `partial`, matching the user's `instrument` adjudication. The STATUS note was
  the error.
- **Evidence must cohere with the grid** (Pini, Taeidi). A quote containing
  what an absent element asks for must be either credited or explained in the
  rationale. Prompt rule; the server cannot check it semantically.

Put in the scaffold prompt (rules 11–13), not in leaf 21's `assessor_notes`,
because all three apply wherever counts or outcome-type triggers occur (`2.9`,
`20a`, `21`, …), and because leaving `tripod-ai-0.2.0.yaml` untouched keeps the
archived 0.2.0 runs comparable. `PROMPT_TEMPLATE_VERSION` → `0.2.0`, which
changes `prompt_hash` and so every new stamp. **No verdict changes on leaf 21
under these rules**, so the archived runs need no re-score for these three;
re-scoring is still owed after the rest of the adjudication. **Status: done, 1
test.**

## 2026-08-27 · Adjudication needs a FOURTH answer: "neither"
The worksheet first offered three verdicts per cell - the instrument is right,
the reference review is right, both are defensible. Adjudicating leaf `21`
showed that is not enough. On Kuhle the instrument said `partial`, the review
said `not_reported`, and the correct answer is arguably `reported`: neither side
had it. With only three options that cell would have been recorded as a
difference of definition when it is actually an instrument defect.

`neither` now exists, and choosing it asks for the verdict that SHOULD have
applied. The distinction is load-bearing for the headline claim:

- an `instrument` / `reference` / `both` cell is a difference of DEFINITION and
  belongs in the disagreement rate, documented;
- a `neither` cell is a BUG and belongs in a bug list, not in a rate.

**The attribution analysis cannot tell them apart, and this is its limit.** It
classifies a cell as definitional when both blind passes agree with each other
and differ from the gold coding — but two passes of the same rubric sharing a
blind spot agree exactly as reliably as two passes being right. Reproducibility
is not correctness. FINDINGS says so in as many words; leaf 21 is that sentence
biting. **Status: done.** Consequence: the "87% of disagreement is definitional"
headline must be RECOMPUTED from the finished adjudication rather than carried
over from the run-3/run-4 attribution.

## 2026-08-27 · What one adjudicated leaf found: three defects, one pattern
Leaf `21` (participants and outcome events per analysis) was the first leaf
adjudicated, and it produced more than a verdict:

- **Evidence filed under the wrong element.** On `08_pini_2021` the scorer cited
  "160 healthy and 102 late IUGR fetuses" as evidence that PARTICIPANTS were
  reported, while marking the outcome-events element absent — the event count is
  inside the sentence it quoted. Same shape on `17_taeidi_2023` ("712 women …
  out of 8,888"). The verdict survives; the rationale does not, and the rationale
  is what a reader of the render sees.
- **A trigger firing on the wrong outcome type.** `10_tao_2021` predicts
  birthweight, a continuous outcome. `21.e2` triggers only for binary,
  categorical or time-to-event outcomes, so it should have read `not_triggered`
  and the leaf `reported`.
- **"Recoverable" credited asymmetrically.** The instrument accepts a total plus
  a split ratio as stating per-partition participant counts, then refuses a total
  plus an outcome percentage as stating event counts. One arithmetic, two
  answers, inside a single cell.

**Status: found, NOT fixed.** All three are recorded in STATUS under the
adjudication section. The general lesson for the remaining 64 cells: check
whether the cited evidence actually supports the element it is filed under, and
whether conditional triggers match the study's outcome type, before treating a
disagreement as definitional.

## 2026-08-27 · The adjudication worksheet is a self-publishing artifact
The 72 cells are adjudicated in a published Artifact that saves decisions by
publishing new versions of ITSELF (`artifact` capability), rather than in
browser storage: the record has to survive a device change and be shareable, and
`localStorage` is neither.
https://claude.ai/code/artifact/7d7286e1-8ad6-4ddf-a7f4-a8213d9cd9b4

Consequences a future session must know:
- **Any local copy is stale within seconds of the user clicking.** Always read
  the live artifact (`action: "read"`) before republishing it, and merge; never
  publish a remembered copy.
- The decisions are mirrored into
  `../../zamagni-corpus/adjudication/definitional-cells.csv` and
  `decisions-backup.json`. The artifact is authoritative; those are snapshots.
- The page rebuilds itself from constants and the state JSON, never from the
  live DOM, so progress numbers cannot be baked into a saved version.

**Status: in use, 8 of 72 cells adjudicated.**

## 2026-08-24 · The provenance stamp now binds the VERDICTS, not just the inputs
Found by validation runs 3 and 4, which scored the same nine papers under the
same spec, reached different verdicts, and produced **identical stamps on all
nine**. Kuhle read 40.4% in one run and 43.9% in the other, both stamped
`TPD-508F0222226C`. The basis was `spec_version | text_sha256 | prompt_hash |
INSTRUMENT` - which attests WHICH MANUSCRIPT was parsed under which spec and
prompt, and says nothing about what the assessment concluded. Anyone holding
those three public inputs could compute a valid-looking stamp and attach it to
any set of verdicts, including hand-edited ones. `render.py` claimed the stamp
let a consumer "detect a hand-assembled report masquerading as instrument
output"; it could not.

Fixed: the basis is now `spec | text_sha | prompt_hash | model | content_digest
| INSTRUMENT`, where `content_digest` is a SHA-256 over the assessment content a
render displays - per leaf, in checklist order: leaf id, verdict, every element
id with its status, rationale, not_applicable condition, and each evidence
quote. It deliberately EXCLUDES `assessed_at`, so two runs of identical content
still stamp identically and a third party can verify. The digest is exposed as
`content_sha256` on the provenance block and printed in every artifact footer.

**Status: done, 5 tests.** They pin what actually matters: the stamp changes when
a verdict changes, when an element status changes, when the model changes, and
when an evidence quote changes; and it does NOT change when only the timestamp
does. Verified against the corpus - stamp collisions between runs 3 and 4 went
from **9/9 to 0/9**. All 36 archived artifacts were re-rendered, since every
previously issued stamp is one the current code would not reproduce.

Consequence accepted: stamps issued before this change are not reproducible and
should be treated as void. Nothing was published, so nothing is invalidated in
the wild.

## 2026-08-24 · DONE: spec 0.2.0 is the re-base, and the correspondence is TESTED
Executed the entry below. `specs/tripod-ai-0.2.0.yaml` is now the default:
**64 leaves, 136 required elements — 131 corresponding one-to-one with the
official tool's adherence elements, in its order, plus 5 declared departures.**

- **Study types: development 59 / evaluation 54 / both 64.** Leaf `16`
  (differences between development and evaluation data) moved from `D;E` to
  `E`, following the tool. A development-only study has no evaluation data to
  differ from, so the leaf is now out of scope rather than scored
  `not_applicable` - which is what both scorers had been recording anyway.
- **26 leaves are now BINARY, up from 6.** The official decomposition is far
  more all-or-nothing than 0.1.0's was. This is the largest behavioural change
  in the release and it will move every rate: `partial` is arithmetically
  unreachable on 26 of 64 leaves.
- `core` vs `conditional` is no longer a judgement: it is read off whether the
  tool permits NA for that element. 35 of 136 elements are conditional.

**The five departures, each carrying its own `departure:` justification:**
- `2.1.e1`-`e4` — the tool scores "is this a prediction model study, for whom,
  for which outcome" on the TITLE only (its item 1) and has no abstract
  counterpart, which is why Kuijten report a merged `1 / 2.1` row. TRIPOD+AI for
  Abstracts nonetheless makes this its own item, and this instrument scores the
  abstract as a self-contained unit, so it is scored in both places.
- `20b.e4` — per-predictor missing-data amounts. Not a separate element in the
  tool, but TRIPOD+AI's own item-20b wording names "amount of missing data" and
  the Kuijten review operationalises it there.

**Enforcement, which is the point:** four new tests pin the claim. Every element
must match the tool's per-item element count or declare a departure; every
departure must carry a real justification; `conditional` implies a trigger and
`core` forbids one; and 0.1.0 must still load, because the archived validation
runs were scored under it. A checked-in fixture
(`tests/gold/dekanter-2026-tool-shape.json`) holds the tool's per-item element
COUNTS and D/E scope - structural facts, no wording - so drift fails the suite
rather than passing silently.

**Status: done, 76 tests green.** Authored by eleven parallel subagents against a
per-item worksheet, then merged and validated; one batch was corrected by hand
where it had relabelled leaves `2.1` and `2.5` to absorb an unmatched element,
which would have broken correspondence with the published abstracts-checklist
numbering.

## 2026-08-24 · The scaffold prompt now says how to submit `not_applicable`
The interface defect found by validation run 2 is fixed: rule 3 of the scaffold
system prompt states that a leaf judged inapplicable takes an EMPTY element
array plus `not_applicable_condition`, and must NOT be expressed by marking core
elements `not_triggered`. A test asserts the prompt says so, because the failure
mode is silent - a scorer who guesses wrong has the entire submission rejected.
**Status: done.**

## 2026-08-24 · THE OFFICIAL ADHERENCE TOOL EXISTS — re-base the spec on it
de Kanter E, Kaul T, Heus P, de Groot TM, Kuijten RH, Reitsma JB, Collins GS,
Hooft L, Moons KGM, Damen JAA. "Adherence to TRIPOD+AI guideline: an updated
reporting assessment tool." J Clin Epidemiol 2026;112118. Authored by the
TRIPOD+AI statement's own authors (Collins, Moons) with the Kuijten review team,
and published BEFORE this server was built. **37 main items, 136 adherence
elements, separate instruments for development / evaluation / both, and
automated scoring rules.**

Its composition rule is *"Score 1 if all elements are scored Y or NA"* - which is
`derive_verdict`, arrived at independently. Its element values are Y/N/NA, which
is present/absent/not_triggered. Its study-type gating is three sheets, which is
the `study_type` parameter. The architecture converged; the DECOMPOSITION did
not, and on decomposition the tool is the authority.

Three divergences already identified, all three previously argued the other way
in this log and now corrected:
- **`11.e1` (per-predictor missing counts) must go.** The tool's item 11 has no
  such element, and this spec already carries the same requirement at `20b.e2` -
  a double count that makes leaf 11 unreachable.
- **`5a.e3` must become unconditional.** The tool's 5a-iii is Y/N with no NA.
- **Leaf 15's trigger fix is confirmed**, not inferred: the tool says "If the
  model output is not a classification, score Not applicable."

**Status: OPEN, and it is the highest-value change available.** Recommendation:
spec **0.2.0** re-based item-for-item and element-for-element on the tool, with
every deliberate departure recorded as a departure. That turns the server from
"a defensible reading of TRIPOD+AI" into "an executable implementation of the
published adherence tool" - which is the claim that survives peer review, and
the first question any user will ask.

**Licensing constraint: the paper is NOT open access.** Its supplements are in
`../../dekanter-tool/`, outside this repo, and none of its wording may be copied
into the spec - the same rule already applied to the checklist text. Re-express,
map, and cite.

## 2026-08-24 · The element grid cannot express `not_applicable` on an all-core leaf
Found by validation run 2, and it is a real interface defect rather than a
scorer failure. **36 of run 2's `not_applicable` judgements arrived as a grid
with every element marked `not_triggered`.** That is exactly what the verdict
means arithmetically - `derive_verdict` maps "nothing triggered" to
`not_applicable` - and exactly what the scaffold prompt forbids two rules
earlier, because a core element may never be `not_triggered`. On leaves `13`,
`16` and `23b`, whose elements are ALL core, the two rules contradict each other
outright: the leaf states a conditional applicability rule the grid has no legal
way to invoke.

The sanctioned encoding is an EMPTY element array plus
`not_applicable_condition`. `score_paper.py` has always used it; the scaffold
prompt has never said so, which is why an independent scorer could not find it.

**Status: diagnosed, run 2 repaired by transcription (no verdict changed - the
condition text was already supplied in all 36 cases), prompt fix NOT yet
applied.** The fix is one sentence in rule 3 of the scaffold system prompt in
`assess.py`: say that a leaf judged inapplicable is submitted with an empty
element grid and the condition named, never by marking its elements
`not_triggered`. Worth a test that asserts the prompt says so, because the
failure is silent - a scorer who guesses wrong has the whole submission
rejected.

## 2026-08-24 · Leaf 15's trigger is ambiguous, and it is the one defect run 2 found
`15.e2` triggers on "the model output is a classification or risk group". Run 1
read that as satisfied wherever thresholded performance metrics were reported
(8 of 9 papers); run 2 read it as satisfied only where the paper says the model
emits a class. Raw agreement between the two passes on leaf `15` is **0.11**,
the worst of all 60 leaves, and the leaf is simultaneously the largest
calibration gap against Kuijten (11% here against their 95%).

The guideline settles it. The E&E Light says "Most models output a probability
estimate for an individual, whilst some models turn the output INTO a
classification (e.g., into low- or high-risk groups), this should be clearly
stated. IF classification or risk groups have been created, then the
rationale...". The trigger is the form of the model's stated output, not the
presence of a cut-off in the performance table - which belongs to items 12e/23a.
Kuijten's denominator for the same requirement is 3 of 80 studies, consistent
with that reading.

**Status: OPEN, fix specified, deliberately not applied.** Rewriting the trigger
changes scoring, so it needs a spec version bump and a re-score of both archived
passes; applying it now would destroy the run-1/run-2 comparability that the
attribution analysis in `../../zamagni-corpus/FINDINGS.md` rests on. Do it as the
first change of the next spec version, together with the `5a.e3` split below.

## 2026-08-24 · Adjudicated: leaves 11 and 5a, against the E&E and not against either referee
Run 1 flagged these two as the only low-AC1 leaves that looked like genuine
noise. Adjudicated against the Expanded Checklist text:

**SUPERSEDED IN PART by the entry above: the `11` conclusion below is wrong.**
The official tool does not put per-predictor counts under item 11, and this spec
carries them twice. What survives is the finding that leaf 11 is not scorer
noise, and the two run-1 cell errors.

- **`11` is not noise** ~~and needs no change~~. The E&E for item 11 opens
  "Authors should report for each predictor being considered for inclusion in
  the model the number of missing values" - `11.e1` is that sentence, and it is
  correctly core. The two-way disagreement with Zamagni is the instrument
  sitting at `partial` (7 of 9 papers) against a bimodal human Likert, not an
  inconsistent rule. Kuijten score the same requirement under item 20b instead,
  which is a placement difference between two faithful readings. Run 2
  reproduces 6 of the 9 leaf-11 disagreements. **Two run-1 cell errors were
  found and are recorded in FINDINGS** (Tao 2021 missed an imputation paragraph;
  Odendaal 2021 credited "how much data was missing" as a handling method).
- **`5a`'s trigger is faithful; its element is over-bundled.** The E&E makes
  rationale and representativeness conditional on data reuse in so many words
  ("Where existing data are being used..."), so the conditional trigger is right
  and Kuijten's unconditional 93/93 denominators are stricter than the guideline
  they cite. But `5a.e3` bundles rationale, suitability AND representativeness
  into one element, so any one of the three satisfies all three - which is how
  three papers were credited on evidence that gives a rationale and no
  representativeness comment. **Recommended: split into `5a.e3a` (rationale) and
  `5a.e3b` (suitability and representativeness), keeping the trigger.** Same
  precedent as the twelve leaves already split.

**Status: adjudicated; neither change applied yet**, for the version-bump reason
in the entry above. Of the 5 "instrument more lenient" cells run 1 flagged on
`5a`, 2 are correct by rule (prospective studies, trigger genuinely unmet) and 3
are over-credits the split would fix.

## 2026-08-24 · Kuijten Appendix C is element-level, and that makes it the better reference
Retrieved from the Elsevier CDN as six .docx supplements (`mmc1`-`mmc6` =
Appendices A-F) at `1-s2.0-S0895435626003148-mmcN.docx`; the article is CC BY but
is not in PMC or Europe PMC, so the CDN path is the only route. Kept in
`../../kuijten-appendix/`, deliberately outside this repo, with the parsed table
as `kuijten-appendixC.json`.

Appendix C Table 1 turned out to be much more than the per-item rates STATUS
expected: it reports completeness **per element within each item** - 129
elements against this spec's 167 - and states the same composition rule this
instrument uses (an item counts only when every applicable element is reported).
That makes it comparable at the level this instrument actually operates on, and
it is what let the `11`, `5a` and `15` adjudications be settled with numbers
rather than argument.

**Status: done, comparison run** (`../../zamagni-corpus/kuijten_calibration.py`).
Result: no leaf contradicts at the extremes in the dangerous direction, 15 floor
leaves and 3 ceiling leaves agree, 4 of 5 pre-registered targets hit, and the
fifth (`15`) is the defect above.

## 2026-08-24 · Registered as `tripod-ai-checklist` in ~/.claude.json
Added alongside `target-checklist` and `dag-studio`, pointing at the project
venv's python and `-m tripod_ai_mcp.server`. Verified by driving a real MCP
stdio handshake against the exact registered command - `initialize`,
`tools/list`, then a `get_checklist` call - which reports server
`tripod-ai-checklist` 1.29.0 and all **11 tools**. A backup of the previous
config was written alongside it. **Status: done.** Note that a running Claude
Code session loads its MCP servers at startup, so the server appears in a
session started after registration, not in the one that registered it.

## 2026-08-24 · OPEN: is applicability a property of the STUDY or of the MANUSCRIPT?
Surfaced by validation run 1 and not yet settled. Crockart 2021 and Odendaal 2021
analyse the SAME Safe Passage Study data, but leaf 12d (cluster heterogeneity)
was scored `not_applicable` for Crockart, which names Cape Town, and
`not_reported` for Odendaal, which never states a site. Same data, different
verdict.

That is the encoded rule working as written - `not_applicable` only when the
data are DEMONSTRABLY unclustered - but it makes applicability depend on what the
paper happens to say rather than on what is true of the study.

**Provisional position, to be confirmed: the MANUSCRIPT is the right locus.** The
instrument measures reporting, and a paper that never says where its data came
from should not be credited with a single-site design no reader can verify. The
alternative - judging applicability from the world - would require the assessor
to import knowledge the manuscript does not contain, which is exactly what this
instrument is built not to do.

**Status: OPEN.** If confirmed, say so explicitly in the `applicability_rule`
text of every conditional leaf, because the same question governs 8b, 9c, 12d,
13 and 23b.

**Evidence added by validation run 2 (2026-08-24):** the rule as written is
applied consistently by an independent blind scorer - 38 `not_applicable` cells
in pass 1 against 36 in pass 2, agreeing to within one cell on every conditional
leaf (`8b` 3/3, `8c` 3/3, `9c` 3/3, `13` 6/6, `16` 9/9, `12d` 7/6, `23b` 7/6).
Whatever else is unsettled, the manuscript locus is not a source of scorer
disagreement, so this can be closed on its merits rather than on reliability
grounds. Until then, expect the occasional pair of companion papers to score
differently on these leaves, and treat that as informative rather than as a bug.

## 2026-08-24 · Structured abstracts were destroying the section map
The worst ingestion bug found so far, and it took a real paper to expose it.
A structured abstract prints its own **Background / Methods / Results**
subheadings. The section builder kept the FIRST occurrence of each canonical
name, so those subheadings claimed the names and the real body headings were
then discarded as duplicates. On Kuhle 2018 (BMC Pregnancy Childbirth) this left
a **19-character abstract**, mapped the real Introduction and Methods inside
`results`, and flagged all 13 abstract leaves as off-section because their
evidence could not resolve inside a 19-character span.

Fix: before dedup, drop a heading as an abstract subheading when BOTH hold - it
sits within 5000 characters of the Abstract heading, and the same CANONICAL name
recurs at least 400 characters later. The recurrence condition is the safeguard:
the last occurrence of a name is never dropped, so a paper whose only Methods
heading falls early keeps it. Where no literal "Abstract" heading exists the
journal styles it as front matter, so the dropper anchors at offset 0.
**Status: done, four regression tests.**

Two consequences unlocked by it:
- `conclusions?` could finally join the discussion family, closing the item left
  open earlier today. It is safe now precisely because the dropper keys on
  canonical name: an abstract's "Conclusions" recurs as the body's "Discussion"
  (same canonical) and is dropped before dedup. Odendaal 2021 and Tao 2021 both
  needed this.
- "Results and discussion" as one heading is now recognised, mapped to
  `results`. Tao 2021 exposed this: because that compound form was unmatched,
  the abstract's "Results" had no recurrence, survived, claimed the name, and
  then the real Background and Methods were rejected as out-of-order. One
  unmatched heading form cascaded into three missing sections.

All 9 retrieved corpus papers now section completely; before this work, 3 of 9
lost Methods and 2 lost Discussion.

## 2026-08-24 · Heading vocabulary: singular "Material and methods" and colon-suffixed compounds
Found by ingesting the 8 open-access papers of the Zamagni validation corpus: 3
of 8 lost their Methods section. Two forms were missing from the detector -
"Material and methods" with a singular *Material* (Crockart 2021,
Dieste-Perez 2022), and a colon-suffixed compound heading, "Methods: Features
and Radial Basis Function Support Vector Machines" (Pini 2021, which is
Frontiers house style). Both added; the colon branch caps the tail at 60
characters so a structured abstract's "Methods:" sentence cannot be promoted to
a body heading. **Status: done.** 6 of 8 now section completely.

## 2026-08-24 · CLOSED (same day): "Conclusions" as a discussion-family heading
Odendaal 2021 and Tao 2021 print no Discussion heading at all - they go
Results -> Conclusion(s). Their discussion leaves (25, 26, 27a-c) therefore
resolved to `other`. **Status: FIXED later the same day**, once the
structured-abstract dropper made it safe - see the entry above. The naive fix
(add `conclusions?` to the discussion pattern) is unsafe: "Conclusions" is also
a structured-abstract subheading, and both of these papers carry one, so the
pattern would split the abstract at the wrong offset. Doing it properly means
taking the ordering/`rank` logic into account so an in-abstract match cannot
open a body section. Scoring still works meanwhile - `select_leaves` gates on
document length, not on detected headings, so the only cost is a less precise
"Location reported" column on five leaves for these two papers.

## 2026-08-24 · Forked from target-mcp; the spec is the new work
Reused wholesale: `ingest.py` (PDF/section mapping, quote resolution, supplement
bundling), `retrieve.py`, `render*.py`, `validate.py`, `corpus*.py`, the
scaffold/judge split, and the provenance stamp. Rewritten: the spec YAML, the
study-type gate, the element grid, the TRIPOD section vocabulary, and the
structural detectors. **Status: done.** The alternative — starting clean — would
have re-litigated two dozen ingestion bugs that the TARGET log below already
records fixes for.

## 2026-08-24 · Verdicts are DERIVED from an element grid, not asserted
TRIPOD+AI, unlike TARGET, ships an official expanded checklist ("Explanation &
Elaboration Light") that enumerates what each item requires. Those enumerations
are encoded as 167 `required_elements` across the 64 leaves, each `core` or
`conditional` with a `trigger`. The assessor marks every element
present/absent/not_triggered; `derive_verdict()` computes the verdict; and
`finalize_assessment` REJECTS a submitted verdict that contradicts its own grid.
**Status: done, enforced, tested.** Why it matters: TARGET could only offer prose
verdict boundaries and hope the assessor held the line. Here the rule is
arithmetic, and a `partial` has to name which element is missing — which is also
the sentence a reader of the render actually wants.

Consequence accepted: the scaffold system prompt is ~92 KB for a 60-leaf
development study, because every element text ships in it. That is fine for a
single pass and cheap under prompt caching in a fan-out.

## 2026-08-24 · `study_type` is a required parameter, never inferred
The published D/E tags make the applicable leaf set depend on study type:
development 60 leaves, evaluation 54, both 64. Study type therefore IS the
denominator. `assess_manuscript` and `submit_scaffold_verdicts` both require it
positionally; there is no default. The classification rule is encoded verbatim-in-
intent as `study_type_rubric` from Kuijten et al. (J Clin Epidemiol
2026;199:112438) — notably that a hold-out split, bootstrap, or k-fold CV within
one dataset is INTERNAL validation and does not make a study an evaluation study.
**Status: done.** Rejected alternative: infer from signal terms and let the agent
override. A silently-wrong denominator is the single most consequential error this
instrument can make, and an inferred default would make it the quiet path.

## 2026-08-24 · Out-of-scope leaves render as `not_in_scope`, not `not_assessed`
The render carries all 64 leaves always, so a reader sees the entire published
checklist. But "this item was never in your study's checklist" and "we could not
assess this item" are different claims, and reading the first as the second
inflates the apparent failure count. `build_rows` now distinguishes them from the
`cause` field on each excluded leaf (`study_type` vs `abstract_only`), and
completeness reports `applicable` (64 − out of scope) and `denominator`
(applicable − not assessed − N/A) separately from `total_leaves`.
**Status: done.** This also fixed a bug the fork introduced: `full_text_available`
was computed as "no excluded leaves", which became permanently False once
study-type exclusions existed.

## 2026-08-24 · Item 2 expands into the 13 abstracts leaves, as a sub-block
TRIPOD+AI item 2 is entirely "See TRIPOD+AI for Abstracts checklist". Encoding it
as one leaf would make the abstract a single binary judgement over 13 distinct
requirements. Encoded instead as leaves `2.1`–`2.13` under `item_no: 2` — a
sub-block of the one spec, not a second spec and not a config flag. Rolling up by
`item_no` reproduces the 52-leaf view for free, which is what Kuijten's abstract
section rate is comparable to. **Status: done.** Note the two abstract leaves
marked D-only (`2.7`, `2.10`): that comes from the dagger footnote in statement
Table 3, not from the main checklist's D/E column.

Cost accepted: no official elaboration exists for the abstract items, so those 13
leaves carry `elements_source: checklist_only` and their rubric says the
boundaries are softer. The prompt tells the assessor as much.

## 2026-08-24 · Six leaves are BINARY by construction, and the spec must say so
Found by the enforcement rejecting a real submission: leaf `2.13` was scored
`partial`, which is arithmetically impossible on a single-element leaf. Twelve
leaves that genuinely packed several requirements into one element were split
(`2.1`, `2.2`, `2.3`, `2.5`, `2.13`, `3c`, `12d`, `12f`, `16`, `18d`, `20c`,
`23b`), taking the element count from 154 to 167. The six that remain genuinely
single (`2.4`, `2.8`, `2.10`, `2.12`, `18b`, `27c`) had their rubrics rewritten to
say `partial` is unreachable, and `spec.py` now REFUSES to load a single-element
leaf whose notes don't contain "BINARY". **Status: done, invariant enforced.**
Lesson worth keeping: the enforcement caught an authoring error in the spec, not
just a scorer error. That is the argument for enforcement.

## 2026-08-24 · No verbatim checklist wording is redistributed
`target-mcp` reproduces the TARGET item wording in `OFFICIAL_TEXT` under the
checklist's explicit CC BY-ND grant. No comparable explicit redistribution licence
for the TRIPOD+AI checklist could be verified from the materials to hand, so
`OFFICIAL_TEXT` here is deliberately EMPTY and the render falls back to the
spec's own re-worded `label` for every row, states that it is not a substitute for
the published checklist, and links tripod-statement.org.
**Status: done, revisit if the licence is confirmed.** Populating the map is the
only change needed to switch over; NOTICE and `render.py`'s LICENSE string must be
updated in the same commit. Consequence: no TRIPOD banner is bundled either, so
the .docx `logo` parameter is a permanent no-op kept for interface parity.

## 2026-08-24 · Abstract leaves are scored on the abstract alone
TRIPOD+AI treats the abstract as a self-contained reporting unit — that is the
whole point of a separate abstracts checklist. So evidence for an `abstract`-
section leaf must resolve inside the abstract span; a quote landing in the body is
recorded with `in_scored_section: False` and collected into
`off_section_evidence_leaves`. **Status: done, non-fatal by design.** Non-fatal
because the check is only enforceable when an abstract was actually detected, and
a sectioner miss should not invalidate a submission — but it must be visible.

## 2026-08-24 · External artifacts are scored on the pointer, never fetched
Leaves 18c–18f, 22 and 12g can be satisfied by pointing outside the manuscript.
The server has no network access to the artifact and will not acquire one:
`external_resource_policy` in the spec scores whether the pointer is specific and
resolvable (URL, DOI, accession, registration number, or a named repository with
retrieval conditions). "Available on reasonable request" is named in the guideline
itself as a platitude to avoid, and fails the element. Every render prints the
limit. **Status: done.** Kuijten et al. allowed "a clearly cited external
resource" to satisfy an item, so this is aligned with the gold standard's own rule.

## 2026-08-24 · Structural detectors retargeted from TARGET to TRIPOD
TARGET's protocol-table detector (specification↔emulation tables) was deleted. In
its place, three detectors that each serve a specific leaf: a participant-
characteristics table (20b), a calibration display (12e, 23a), and a model
hand-over artifact — coefficients, nomogram, calculator, repository (22, 12g,
18f). **Status: done.** They record what the document CONTAINS so a scorer is not
left guessing whether a missing element is genuinely absent or merely lived in a
figure that did not survive extraction. None is evidence on its own.

## 2026-08-24 · Two section vocabularies, kept apart
A leaf's `section` is its grouping in the published checklist — which for
TRIPOD+AI includes OPEN SCIENCE and PATIENT & PUBLIC INVOLVEMENT, headings no
manuscript prints. Where the evidence actually lives is a different question,
answered by the ingester's canonical manuscript sections. `EVIDENCE_SECTIONS` in
`spec.py` maps one to the other and is derived from `section`, not duplicated onto
64 leaves. **Status: done.** The fork conflated them, which would have told an
assessor to look for funding disclosures in a section called "open_science".

## 2026-08-24 · Conditional applicability is deliberately NARROWER than Zamagni's
Eleven leaves can legitimately be `not_applicable`: 6c, 8b, 8c, 9c, 12b, 12d,
12f, 13, 16, 23b, 24. Zamagni et al. coded 6c, 8b and 8c as N/A for all 20 papers
in their review; the rules encoded here make them apply whenever a human judged
the outcome or a predictor, or treatment plausibly intervenes.
**Status: done, disagreement expected and flagged.** The affected leaves say so in
their own `assessor_notes` under "Reference-review note", so the Phase-2 agreement
run will surface these as adjudication targets rather than as instrument error.
The general principle: a requirement the authors never considered is
`not_reported`; `not_applicable` is for a requirement that could not apply.

## 2026-08-24 · Validation is a prerequisite for any reported rate
`build_coding_sheet` and `validate_against_gold` are wired and tested but have not
been RUN. Two reference datasets exist: Zamagni Table 3 (cell-level, 20 papers ×
38 leaves, Likert 1–4, machine-parseable from the published PDF) and Kuijten
Table 2 + Appendix C (aggregate, 93 papers). The Likert collapse the instrument
is calibrated against is 1→not_reported, 2–3→partial, 4→reported, dash→
not_applicable, with 3→reported as a sensitivity analysis.
**Status: NOT DONE — Phase 2.** Known in advance: eight leaves (12d, 14, 16, 20c,
23b, 24, 27a, 27b) are constant at the floor across all 20 Zamagni papers, so
kappa is undefined for them and Gwet's AC1 is the statistic to read. Do not quote
completeness rates from this instrument until the agreement run exists.

---
--------------------------------------------------------------------------------
INHERITED from target-mcp — kept because they still explain the ingestion,
render, and corpus layers this server reuses. Read "TARGET" as "the sibling
server" and `target_mcp` as `tripod_ai_mcp` throughout.
--------------------------------------------------------------------------------

## 2026-08-23 · The heading vocabulary does not match Wiley's numbered-pipe form (`2 | Methods`)
Found while parsing two newly-obtained Wiley papers for the 20-paper batch
(41983711, *Respirology*; 42098911, *Diabetes Obes Metab*). Both return
`Sections not detected: ['methods', 'results']` and a section map of only
`abstract / introduction / other`.
- **The gap.** Wiley's journal PDFs print body headings as `2   |   Methods`,
  `3   |   Results`, `4   |   Discussion`. The numeric prefix in
  `_HEADING_PATTERNS` (`ingest.py:39-45`) is `(?:\d+\.?\s*)?`, which accepts
  `2 ` and `2. ` but has no alternative for a `|` separator, nor for the padded
  whitespace around it, nor for multi-level numbering (`2.10 | Sensitivity …`).
  The heading *text* matches the existing vocabulary fine; only the prefix
  fails. Nothing here is a glyph-extraction artifact.
- **Why it matters.** Methods and Results collapse into `other`, so the
  checklist's Location column is wrong for every leaf that cites them, and
  scorers receive Methods prose under a `<<SECTION other>>` marker. This is the
  same failure class as the paper-20 "Participants and Methods" miss fixed in
  `4e10b21` (PR #2).
- **Why earlier Wiley papers passed.** 41804189, 42175665, 42170888 and 42449494
  are also Wiley but were ingested from PMC-hosted renditions, which do not
  carry the `N |` typography. The defect only surfaces on publisher PDFs.
- **Fix:** the six patterns now share a named `_NUM_PREFIX` constant,
  `(?:\d+(?:\.\d+)*\s*[.|]?\s*)?` — optional multi-level numbering followed by
  an optional `.` or `|` with surrounding whitespace. Applied to all six, not
  just methods/results, because Wiley numbers Introduction and Discussion the
  same way. **Only the prefix widened; the heading vocabulary stays a closed
  list**, so no journal style can promote arbitrary prose to a section boundary.
  Hoisting it to a constant also removes six copies of the old prefix that had
  already drifted once.
- **Verified.** Four new tests in `tests/test_core.py`: the Wiley pipe form
  segments correctly; the pre-existing forms (bare, `2 `, `2. `, `2.1 `) still
  match, so the branch is additive; subsection numbering (`2.1`, `2.10`) does
  not create a false top-level boundary; and a numbered-pipe heading outside the
  vocabulary (`2.4 | Statistical Analysis`) is still refused. Full suite 61
  passed. On the real papers, 41983711 and 42098911 now map all six sections
  with **zero warnings**, where both previously reported
  `Sections not detected: ['methods', 'results']`.
- **No effect on already-shipped work.** Re-parsed 41786223 and 42240667 after
  the change: identical section offsets, and 41786223's bundle `text_sha256` is
  byte-identical (`6c4c5815…`), so the two reports stamped earlier on 2026-08-23
  stand unchanged and need no re-score.
- **Status: fixed, unreleased.** Open question for the user, not decided here:
  whether this warrants a patch release or rides along with the mcp 2.x port.
  Batch-side record in `../TARGET-batch-2026-08/FINDINGS.md` (2026-08-23).

---

## 2026-08-22 · `mcp[cli]>=1.0` was unbounded, and mcp 2.0 broke the published package
Caught by installing the release candidate into a clean venv before uploading —
not by any test, because the project's own `.venv` holds mcp 1.28.1 and the test
suite therefore passes on a version no new user gets.
- **The break.** `server.py` imports `from mcp.server.fastmcp import FastMCP` at
  module scope. mcp 2.0 removed that module (its `mcp.server` now exposes
  `mcpserver`, not `fastmcp`). With no upper bound, a fresh install resolves to
  2.x and the package raises `ModuleNotFoundError` on import — every tool, not a
  degraded subset.
- **It is not hypothetical and not limited to the new release.** `pip install
  target-mcp` from PyPI was verified BROKEN in a clean venv on 2026-08-22: it
  installs the published 0.1.2, pulls mcp 2.0.0, and fails to import. The
  launched package has been broken for new users since mcp 2.0 shipped. Existing
  users with a pinned or older resolution are unaffected, which is exactly why
  it went unnoticed.
- **Fix:** `"mcp[cli]>=1.0,<2"`, with a comment at the constraint saying the
  bound is load-bearing and may only be lifted alongside a port to the 2.x
  server API. Pinning only the dependency that actually broke; blanket upper
  bounds on the rest would trade this failure for dependency-resolution pain.
- **Verified:** clean venv install of the 0.2.0 wheel resolves mcp 1.29.0,
  imports, and — driven over stdio as a subprocess — initializes and lists all
  11 tools. That end-to-end check, not a grep, is what makes the artifact
  trustworthy.
- **Deliberately NOT done:** porting to the mcp 2.x server API. That is a real
  piece of work with its own risk, and it should not ride along with a release
  whose job is to restore installability.
- Status: **fixed in 0.2.0**, unreleased at time of writing. Publishing 0.2.0 is
  what actually repairs `pip install target-mcp` for new users; until then PyPI's
  latest remains the broken 0.1.2.

**Lesson worth keeping:** a green test suite says the code works against the
dependency versions already in the dev venv. It says nothing about what a user
gets. Install the built artifact into a clean environment and run it before
every upload.

---

## 2026-08-22 · An operator-supplied section boundary, for the case no rule can reach
PMID 41834103 (*Br J Dermatol*, OUP) prints no "Introduction" heading AND
interposes a **"Lay summary"** box between the abstract and the unheaded
introduction. The abstract section ran 6,564 chars and ended on introduction
prose.
- **Why the automatic split could not do it:** the lay summary is ordinary
  prose. Structurally it is indistinguishable from introduction prose — only
  register and citation superscripts separate them, which are semantic cues.
  Tested: adding "lay summary" to the front-matter markers cuts INSIDE the box
  at offset 4762 and labels the box as the introduction, which is worse than not
  splitting at all. `_split_unheaded_introduction` correctly declined.
- **First fix — say so.** A long abstract (>4,000 chars) with no introduction
  anywhere now warns: "may have swallowed an unheaded introduction — check the
  boundary before scoring". Verified it fires on 41834103 and on none of the 12
  completed-paper inputs or the other 4 queued PDFs.
- **Second fix — `section_hints`.** `parse_manuscript(section_hints={'introduction':
  6543})` splits whichever section contains that offset. A human reads the paper,
  finds the boundary, and states it; the machine stops guessing.
- **Why this is not a back door:** a hint NEVER edits the text, so `text_sha256`
  is unchanged and a hinted parse is the same document — asserted by test. The
  hinted section carries an empty heading, like any unheaded section, so the
  Location column cannot claim a heading the paper does not print. Hints raise
  rather than pass silently on an unknown section name, an out-of-range offset,
  an offset in no section, or a section the detector ALREADY found — that last
  guard is what stops a hint from quietly overriding real detection.
- **Harness:** `bin/scaffold.py --hint introduction=6543`, and the same flag on
  `bin/finalize.py`, which re-parses at submit time — a mismatch between the two
  would render a Location column that does not correspond to what was scored.
- Status: done, 57 tests (4 new). Unreleased; rides with the other ingest fixes.

---

## 2026-08-22 · A heading whose leading capital was stranded by PDF glyph positioning
Parsing PMID 42061686 (*J Infect*, Elsevier) warned `Sections not detected:
['results']`, with `methods` spanning 18,741 chars — it had swallowed Results.
- **Root cause:** the heading extracts as **`"R esults"`**. Elsevier positions
  glyphs individually and this one stranded the capital from the rest of the
  word. The heading vocabulary cannot match it, and unlike the two earlier
  heading defects this is not a vocabulary gap at all — the page prints
  "Results".
- **Fix:** `_repair_split_letters` removes a stranded single letter before a
  heading candidate is tested. The repaired form is used ONLY to test the
  candidate, and is recorded only if it then matches the closed vocabulary, so
  the repair cannot rewrite prose or invent a section.
- **Why the repaired heading is recorded, not the literal:** the earlier rule —
  never rewrite a paper's heading, because `Section.heading` feeds the Location
  column — is about headings the paper really prints. `"R esults"` is OUR
  extraction artifact. Recording it would make the artifact of record report a
  typographical error the journal never made; recording `"Results"` reports what
  the page says.
- **Blast radius checked:** patched vs HEAD across all 12 completed-paper inputs
  (10 JATS/text mains plus Hamad's two publisher PDFs) — identical section maps
  and identical `text_sha256`. Of the 5 queued PDFs only 42061686 changes. 51
  tests (2 new), including one asserting a stranded capital that does NOT
  resolve to the vocabulary ("R andomisation") never becomes a boundary.
- **Related harness change:** `bin/scaffold.py` aborted on ANY parse warning.
  `"No 'Abstract' heading; front matter mapped as abstract"` is informational —
  common in publisher PDFs and the correct reading — so it now prints as a note
  and only genuine warnings block. `Sections not detected` still aborts.
- Status: done, unreleased. Rides with whatever carries the introduction fix.

---

## 2026-08-22 · Journals that print no "Introduction" heading had it swallowed by the abstract
Parsing the British Journal of Anaesthesia PDF for PMID 42509157 produced **no
warnings** but a section map with no `introduction`: the abstract section ran
7,320 chars and ended on "Our objectives were to estimate clinical
noninferiority…" — plainly introduction prose.
- **Root cause:** the word "Introduction" appears nowhere in the PDF. BJA house
  style runs the introduction unheaded after the abstract's front matter. The
  detector opens a section only on a heading, so there was nothing to match.
  This is NOT the closed-list problem fixed earlier the same day — widening the
  heading vocabulary cannot detect a heading that does not exist.
- **Why it mattered more than a mislabel:** `assess.py::_manuscript_block` emits
  `<<SECTION abstract>>` around that text, and TARGET items 1a/1b are *abstract*
  items. A scorer could credit an abstract requirement using introduction prose —
  a wrong verdict, not merely a wrong Location.
- **Fix:** `_split_unheaded_introduction` in `ingest.py`. When an `abstract` is
  present and `introduction` is not, find the last front-matter line in the
  abstract span (Keywords / Received / copyright / licence / masthead / a
  key-points bullet) and cut at the first paragraph start after it — a line
  opening with a capital following a line that closed a sentence. Below 800
  chars of introduction or 200 chars of retained abstract, no split is made.
- **What stays with the abstract, deliberately:** journal front matter and any
  key-points box. Of the canonical sections, `abstract` is the closest fit for
  journal-produced summary content, and the alternative — inventing a heading —
  is what the 2026-08-22 methods-heading entry rules out.
- **The introduction gets `heading == ""`,** because the paper prints none.
  Reporting a heading the document does not have would misstate the Location
  column; an empty heading says "unheaded run", which is the truth. This matches
  the existing front-matter-as-abstract behaviour.
- **No warning is emitted.** In this pipeline a warning means "fix ingestion
  before scoring" and aborts `bin/scaffold.py`; a successful split is not a
  defect. The recovered section is visible in the section map the operator
  already reads.
- **Blast radius checked, not assumed:** patched and unpatched `ingest.py` were
  loaded side by side against all 10 completed papers — **10/10 byte-identical
  section maps and identical `text_sha256`**, including Hamad, the one completed
  paper scored from a publisher PDF. No issued assessment is disturbed. Of the 5
  queued PDFs, 3 recover their introduction (42509157, 42155916, 41713828), 1
  already had a real heading (42061686), and 1 (41834103) finds no confident
  boundary and is left exactly as before — the conservative fallback.
- **Follow-up (same day), drop caps:** the first cut rule landed a paragraph late
  on PMID 42155916 (*Fertil Steril*), leaving the introduction's opening
  paragraph inside the abstract. Cause: Elsevier sets a section's first letter
  large, and it extracts alone on its own line — `"U"` then
  `"terine fibroids (leiomyomas) are common..."`. A lone capital followed by a
  lower-case continuation is now recognised as a paragraph start, which is a
  strong signal precisely because a drop cap opens a section. A test pins the
  converse: a lone capital followed by an UPPER-case line (an author initial,
  `"J" / "DiTosto"`) must not be read as one. This also improved 41713828, whose
  introduction opens `"C" / "alculous biliary diseases..."`.
- Status: done, 53 tests (5 new). **Not yet released** — see the open question in
  the 0.1.3 entry below.

---

## 2026-08-22 · Section detector's methods vocabulary was missing "Participants and Methods"
A real run on a Wiley paper (PMC13369797, *Pharmacoepidemiol Drug Saf*) returned
`Sections not detected: ['methods']`, with `introduction` spanning 17,710 chars —
it had swallowed the entire Methods section.
- **Root cause:** the methods entry in `_HEADING_PATTERNS` (`ingest.py:42`)
  matched only `methods` / `materials and methods` / `patients and methods` /
  `study design and methods`. The paper heads its methods **"Participants and
  Methods"**. The heading vocabulary is a closed list and this variant was absent.
- **Fix:** added `participants and methods`, `subjects and methods`, and
  `methods and materials` to the alternation.
- **Why not normalize the heading upstream in the extractor:** `Section.heading`
  carries the paper's literal heading text and feeds the rendered checklist's
  Location column. Rewriting "Participants and Methods" → "Methods" in an
  extractor would make the artifact of record misreport the paper. The defect was
  in the reader's vocabulary, not in the document.
- **Blast radius checked, not assumed:** patched and unpatched `ingest.py` were
  loaded side by side and used to parse the three papers then in flight. Two
  (PMC12784257, PMC13288736) produced **byte-identical section maps**; the third
  gained `('methods', 'Participants and Methods')` and cleared its warning. All
  three produced **identical `text_sha256`** — section detection does not feed the
  hash, so no already-scored assessment is disturbed and no re-scoring is implied.
  46 tests pass.
- **Consequence for scoring, worth knowing:** `assess.py::_manuscript_block`
  embeds `<<SECTION {name} — {heading}>>` markers in `user_content`, so a
  mis-segmented parse doesn't merely mislabel the Location column — it hands the
  scoring model a mislabeled manuscript. This class of bug is silent and belongs
  in the "fix before scoring, don't score around it" category.
- **Operational note for anyone fixing ingestion:** a long-lived MCP server
  process holds `target_mcp` already imported and will NOT pick up the edit
  without a reconnect. Verify through a fresh process (the batch harness added
  `bin/scaffold.py` for exactly this).
- **Open question — INGEST_VERSION:** left at 0.3.0. The change alters the section
  map but not extracted text or hashes, so it is not an extraction change in the
  sense the stamp was designed to track; bumping it would also make future
  re-renders of already-issued checklists carry a different stamp for identical
  text. Flagging rather than deciding unilaterally.
- Status: **shipped in 0.1.3** (2026-08-22). Committed as `4e10b21`, merged via
  PR #2. INGEST_VERSION deliberately left at 0.3.0 per the open question above.
- **RESOLVED (2026-08-22) — 0.1.3 is abandoned; the release is 0.2.0.** The open
  question below was decided by the user after the facts were checked rather
  than inherited:
  - **0.1.3 was never published.** PyPI carries only 0.1.0, 0.1.1 and 0.1.2, and
    the repo has NO git tags, so nothing immutable referenced the number and it
    was free to reuse. It is being retired anyway, so that "0.1.3" means exactly
    one thing: a release that never shipped.
  - **0.2.0, not 0.1.4**, because `c1665b3` adds `section_hints` — a new public
    parameter on the `parse_manuscript` tool. That is a feature, and burying a
    public API addition in a patch bump misdescribes it. The addition is
    backward-compatible; the bump signals it, it does not warn of a break.
  - **Six commits post-dated the 0.1.3 build**, not the five previously recorded
    here. `4e10b21` (methods-heading variants) was already IN 0.1.3 — merged at
    10:29, version-bumped at 10:31 — and `c2ebf64` (stranded leading capital)
    had been omitted from the list. The unreleased code is `28f24a8`, `c2ebf64`,
    `fde5e3e`, `24b3f07`, `c1665b3`, plus docs-only `fc689d8`.
  - **The stale-artifact warning was correct and is now moot.** The built
    `dist/target_mcp-0.1.3*` wheel was verified to contain NONE of the above:
    zero occurrences of `section_hints`, `_split_unheaded_introduction`,
    `_repair_split_letters` or `_LONG_ABSTRACT`. Those artifacts have been
    removed rather than left next to the new ones, so there is nothing stale to
    upload by accident.
  - **Known-open at release time, deliberately not held for:** the glyph-split
    repair gap (`_space_starved` catches only MISSING spaces, not spaces
    inserted inside words) and CID-0/NUL normalisation. Both are recorded in the
    batch's FINDINGS.md. Shipping the five verified commits was preferred over
    rushing a detector whose naive form false-positives on ordinary English.

---

## 2026-08-18 · Ingestion repairs lost word boundaries; the bundle stamp tells the truth
A real run on a JAMA Network Open paper rendered every evidence quote as
run-together text (`Weconductedacomparativeeffectivenessstudy`). That publisher
positions each glyph instead of emitting space characters, so both pypdf and
pdfplumber-at-default return spaceless text.
- **Why the existing fallback missed it:** `_too_sparse` triggers on *character
  count*, and the text was plentiful — just spaceless. Verdicts were unaffected
  (a model reads it fine); the damage landed entirely on the rendered artifact of
  record, which quotes the ingested text verbatim.
- **Fix:** `_space_starved` (space fraction < 0.08 — English prose runs 0.13–0.18,
  the broken extraction ~0.02–0.03) triggers one repair re-extraction via
  pdfplumber `x_tolerance=1.0, use_text_flow=True`, adopted only if it is not
  sparse *and* improves spacing. Engine stamped `pdfplumber/x_tol=1.0+flow`.
- **Both settings must ship together:** `x_tolerance` alone position-sorts the
  page and interleaved a Key Points sidebar mid-sentence into the abstract;
  `use_text_flow` preserves the PDF's own content-stream order.
- **PyMuPDF rejected:** it solves this cleanly but is AGPL; this package is
  Apache-2.0.
- **A healthy document is never re-extracted,** so a tighter tolerance cannot
  introduce spurious mid-word splits where nothing was wrong. Validated at 99.84%
  word-level agreement against a PyMuPDF ground truth (only diff: a rotated
  Kaplan–Meier axis label).
- **Separate provenance bug fixed in the same pass:** `build_bundle` hardcoded
  `extractor_version=EXTRACTOR_VERSION`, so *every* supplement merge mislabelled
  the engine that actually read the main text. It now carries
  `main.extractor_version`.
- **Consequence:** ingested text changes → `text_sha256` and the provenance stamp
  change. Re-issuing an earlier assessment yields a new stamp with identical
  verdicts; that is correct, not drift.
- Status: **shipped in 0.1.3** (2026-08-22), `INGEST_VERSION` 0.2.0 → 0.3.0, 46
  tests. It sat unreleased in-tree from 2026-08-18 until 0.1.3 carried it out.

## 2026-07-20 · Launched: Apache-2.0, PyPI, DNS-namespaced MCP registry
Went public on GitHub + PyPI (`target-mcp`) + the MCP registry
(`com.blackswancausallabs/target-mcp`).
- **License:** Apache-2.0 (patent grant fits a lab shipping an instrument);
  checklist wording stays CC BY-ND (see NOTICE). PEP 639 SPDX
  `license = "Apache-2.0"` in pyproject so PyPI shows a clean label, not the full
  text (that fix drove the 0.1.0→0.1.1 bump).
- **Registry namespace = DNS, not GitHub.** Chose `com.blackswancausallabs/*`
  (DNS-verified, already used for `dagstudio-mcp`) over `io.github.*`, which 403'd
  because it needs *public* GitHub org membership. DNS auth uses the ECDSA P-384
  key at `~/.config/mcp-publisher/bscl-mcp-dns-key.pem`.
- **Gotchas hit, so a future publish doesn't:** description ≤100 chars; `$schema`
  must be the current `.../2025-12-11/server.schema.json` (date + filename both
  moved); registry JWT expires fast (login right before publish); **PyPI ownership
  proof** = `<!-- mcp-name: … -->` must be in the PyPI package README, and PyPI is
  immutable so that meant a 0.1.2 re-upload before the registry accepted it.
- Status: done. Next = promotional (video + LinkedIn), then gold-standard validation.

## 2026-07-20 · Batch corpus runs are a headless CLI, not an MCP tool
`target-mcp-corpus` (`corpus_run.py`) runs concurrent fetch+judge over a PMCID
list; `run_corpus()` uses a bounded ThreadPoolExecutor (both `retrieve_bundle`
and `run_judge` build their own client per call → thread-safe), isolates
per-paper failures, retries transient errors, and rolls up via `aggregate_corpus`.
- **Why a CLI, not a tool:** a 300-paper run is 1–1.5h; a multi-hour MCP tool
  call would blow the client's request timeout (same failure class as the render
  bundle). Interactive re-roll-up stays available via `aggregate_corpus`.
- **Why now:** judge is ~a few min/paper (one API call, ~7k output tokens) — the
  "20 min/paper" fear was the *interactive scaffold* experience. The real gap was
  that nothing ran concurrently (serial ~10–20h). `fetch_fn`/`judge_fn` are
  injectable — testable without net/API, and the seam for a Message-Batches judge.
- Status: done; 44 tests.

## 2026-07-20 · Parallel fan-out is a client-side skill, not a server feature
The validated parallel scoring (split 39 leaves across subagents, ~2 min vs ~20)
is packaged as a Claude Code skill (`.claude/skills/target-checklist-fanout/`),
not baked into the server.
- **Why:** subagent fan-out is a client capability (Claude Code CLI / Desktop
  Code+Cowork tabs) — it doesn't exist in the Desktop Chat tab or non-Claude MCP
  clients, so it can't be a portable server guarantee. The skill is an accelerator
  with a single-pass fallback; all MCP calls stay with the orchestrator so
  subagents need no server reachability. The portable version is the future
  server-side parallel judge (which can also stamp the model truthfully).
- **Provenance rule baked in:** pin the subagent model + attest the same one to
  `submit`, else scaffold can only honestly say `model unspecified`.
- Status: done (skill + README packaging); 44 tests.

## 2026-07-20 · Full APA reference of the assessed manuscript on every render
Renders identified the paper only by the short `manuscript_id` (e.g. a PMCID),
which is not a citation. New `SectionMap.citation` field flows parse →
assessment → report; all three renderers show "Manuscript assessed: <APA>",
falling back to `manuscript_id` when absent.
- **Sourcing:** agent-supplied on `parse_manuscript` (`citation=`, docstring
  instructs APA from the paper in hand); auto-built from JATS `article-meta` on
  `parse_pmcid` (`citation_from_jats`, best-effort — returns "" rather than
  raising; `citation=` overrides). JATS author markup varies (contrib-type on
  the contrib vs content-type on the group); both handled, verified live on
  PMC8693691 + PMC9989554.
- Status: done; 37 tests.

## 2026-07-20 · Inline report bundle slimmed to HTML-only by default
`submit_scaffold_verdicts` now renders only HTML into `report` unless the caller
passes `report_formats=` (any of `html`/`markdown`/`docx`).
- **Why:** in real Claude Desktop use the triple-format bundle (a) caused a
  4-minute client timeout on the first `submit` call — the same call with
  `render=false` plus a separate render succeeded immediately — and (b) burned
  the agent's context window: the docx base64 blob alone is 10–30k tokens of
  noise the model drags through every later turn, and markdown duplicated the
  HTML's content. Chat-side context is the scarce resource in scaffold mode
  (the manuscript already transits it up to three times).
- **Anti-drift preserved:** exactly one sanctioned, stamped render still falls
  out of validation; markdown/docx are one `render_checklist` /
  `render_checklist_docx` call away from the same stamped artifact.
- Status: done; 35 tests.

## 2026-07-20 · HTML renderer + structural anti-drift safeguards
An agent, reviewing a paper, hand-built its own Word document instead of calling
the sanctioned renderer — a richer analytic memo that nonetheless inherited the
checklist's authority without its provenance. Root cause: rendering was a
separate, optional, forgettable call (and the renderer wasn't even in the agent's
loaded toolset). Fix is STRUCTURAL, not advisory (tool instructions are the
weakest layer — the agent had the right instruction and drifted anyway):
- **The deliverable falls out of validation.** `submit_scaffold_verdicts` now
  returns the finished, rendered artifact inline in `report` — Markdown + HTML +
  .docx bytes — so there is no separate render step to skip. `render=False` opts
  out. This is the highest-leverage change: the right path is the only path.
- **Self-attesting provenance stamp.** `render.provenance()` derives a short
  `stamp` (TGT-XXXXXXXXXXXX) from spec version + ingested-text sha256 + prompt
  hash. Every render carries it: Markdown/HTML footer, HTML `<meta>` tags, and
  .docx **core properties** (keywords=stamp, comments=hashes) + footer. A
  hand-built document cannot carry the correct stamp, so drift is detectable at
  point of use — worth having for a regulatory-grade instrument regardless.
- **Tool language as the belt, not the fix.** submit/instructions now state the
  stamped `report` is the ARTIFACT OF RECORD; the `items` verdicts are an
  intermediate object; do not present a hand-assembled report as instrument
  output. Explicitly PERMITS an analytic memo but requires it be labeled
  commentary that cites the stamp — separating the narrative from the canonical
  form rather than banning it (the memo was real added value; the problem was it
  masqueraded as the assessment).
- **Honest boundary:** a server cannot stop a client agent from calling docx-js.
  These make the sanctioned path cheaper (inline render), make deviation
  detectable (stamp), or are advisory (language). Full removal of discretion is
  only the inline-render piece. A client-side pinned skill/workflow is the
  complementary lever for the user's own runs.
- **`render_checklist_html` tool** (new, 11th): self-contained single-file HTML
  page (`render_html.py`), committed single light-canvas theme (no dark variant,
  so it never flips to black in a dark-mode viewer), styled to the BSCL registry
  identity (canvas #F4F1E8, black divider bar, teal #15655A accent, oxblood
  #9B3A2E). Returns the HTML string + base64. Renders identically on any host
  (Claude, OpenAI, plain file) — only the Artifact hosting layer is Anthropic-only.
- Status: done. 35 tests pass (was 30).

## 2026-07-20 · Report header restructured (user preference)
The completed-checklist header (Markdown + .docx, both views) now reads:
- **Title:** "Transparent Reporting of Observational Studies Emulating a Target
  Trial (TARGET) Checklist" (the published guideline's full name), replacing
  "TARGET reporting checklist — completed assessment".
- **Citation** directly under the title (moved up from the footer; footer keeps
  the CC BY-ND license line only).
- **One instrument line:** "Instrument: TARGET MCP (Black Swan Causal Labs), spec
  <v> · <mode> mode · model <model> · assessed <YYYY-MM-DD> · supplement:
  <status>" — consolidates the old spec/mode/model prov line + separate
  supplement-status line. Date is truncated to the day; supplement underscores
  shown as hyphens; an `external:` model prefix is stripped for display.
- **Removed** the "third-party reading … not an author self-report … verdicts
  assess completeness not quality" note (`INSTRUMENT_NOTE`, and
  `attribution.instrument_note`) — the instrument line already signals it's a
  tool-produced assessment. User found the note unnecessary.
- **Completeness** line capitalized (Reported/Partial/Not reported/N/A/Not
  assessed) and the "(of N leaves)" parenthetical dropped.
- **Subtitle + "third-party" scrub (later same day):** the agent was labeling
  the enriched output "TARGET Checklist — Third-Party Reporting-Completeness
  Assessment" — its own synthesis, not our render (our title spells TARGET out).
  Added `render.SUBTITLE = "Black Swan Causal Labs — Completeness Assessment"`
  under the title in both renderers, and removed the "third-party" framing from
  the tool/docstring language (logo-gating text now says "the enriched view" /
  "machine-generated assessment") so the agent stops producing that phrase.
- Shared helpers `render.TITLE`, `render.SUBTITLE`, `render.instrument_line()`,
  `render.completeness_line()` drive both renderers.
- Status: done. 31 tests pass (assert subtitle present + no "third-party" in output).

## 2026-07-20 · Agent-boundary fixes from a second real-use bug report
A second run (agent-in-a-chat, files on a different filesystem) surfaced I/O-
boundary bugs plus the root cause of the submit serialization crash.
- **docx deliverable now returns its bytes.** `render_checklist_docx` wrote to
  the server's filesystem and returned a server-side `path` the caller couldn't
  read — making the one tool whose job is the submission-ready deliverable
  unusable from a chat/agent context. The return now carries `content_base64`
  (+ `content_type`, `filename`); `path` is documented as server-local only.
- **submit serialization crash — root-caused and fixed.** "None is not of type
  'object'" was NOT the not_reported/empty-evidence path (the reporter's guess).
  `total=False` makes every field emit `default: null` in the generated schema;
  `usage` is a plain `dict` present only in judge mode, so scaffold returns omit
  it and a validator that fills defaults injects `usage: null`, which fails
  `type: object`. Fixed by typing `usage: dict | None` so the null-default is
  valid. (Only manifests under SDKs that fill defaults, which is why it repro'd
  for the reporter but not locally.) The write always succeeded; only the
  response validation failed — the dangerous "success looks like failure" shape.
- **Tool descriptions lead with text/PMCID, not path.** `document` paths must be
  readable on the SERVER host; an agent's uploaded files (mounts, sandboxes) are
  not. parse_manuscript + top-level instructions now lead with "paste the text /
  use a PMCID" and flag that a path is server-local only.
- **protocol_table_detected content fallback.** Was structure-keyed (needed the
  literal word "table"), so raw-text/docx ingestion (which #3 pushes callers
  onto) blinded it even with a canonical spec↔emulation table present. Added
  `_PROTOCOL_TABLE_HEADER_RE`: a column-header signature requiring a pipe/tab
  separator between "target trial"/"component"/"specification" and "emulat", so
  delimited tables register without false-positiving on prose.
- **get_checklist marked optional.** It duplicates the rubric that
  assess_manuscript already embeds; docstring + instructions now say it's
  introspection-only, not a required step (avoids a large duplicate payload).
- Status: done. 31 tests pass (was 28).

## 2026-07-19 · Robustness fixes from a real-use bug report
Fixed a batch of ingestion/serialization bugs surfaced by running the server on
a live paper. Most were silent-failure bugs (the worst kind).
- **Silent path truncation → loud raise.** `parse_document` treated any string
  that wasn't an existing file as raw text, so a mistyped or relative path (the
  server's cwd under Claude Desktop is often `/`) was ingested as its own
  ~30-char "manuscript." Now a string that *looks like* a path (single line, a
  doc extension or a separator) but doesn't resolve raises `FileNotFoundError`
  naming the cwd. Genuine inline text still parses.
- **No-text-layer PDFs → extractor fallback + loud raise.** pypdf returned
  near-nothing on an accepted-manuscript proof that pdfplumber read cleanly.
  Added a pypdf → pdfplumber fallback (`_extract_pdf`) and `_assert_plausible`,
  which raises `ExtractionError` when a paged doc resolves to <100 chars (scanned
  / watermarked, needs OCR) instead of assessing near-empty content. pdfplumber
  is now a dependency; the extractor stamp records which engine ran (bumped to
  `target-mcp-ingest/0.2.0`).
- **Section-order gating relaxed.** `select_leaves` excluded 36/39 leaves
  whenever Methods/Results headings weren't detected — which happens for valid
  layouts (Methods after Discussion in Nature-family proofs). Now a substantial
  body (>= 6000 chars) also unlocks the full checklist; the section map is a hint
  for locating evidence, not a gate on whether content exists. This also removes
  the need to manually reorder text, which was the source of the "spec leaf
  stamped Discussion" wrong-provenance complaint.
- **Unresolved quotes carry a reason.** An evidence quote that doesn't resolve
  now gets an actionable `reason` (paraphrased / not verbatim / possibly in an
  un-ingested supplement) so the in-loop agent can fix the quote instead of
  facing an opaque flag. (Note: `locate()` uses `.find`, which takes the first
  match, so *ambiguity* was never the failure mode — *no verbatim match* was.)
- **docx default path → temp dir.** `render_checklist_docx` defaulted to a bare
  relative filename, which resolved against cwd `/` and failed. Now defaults into
  `tempfile.gettempdir()`.
- **Parse cache survives a restart.** `submit_scaffold_verdicts` now accepts
  `document=` to re-parse transparently when the in-process `text_sha256` cache
  has been wiped by a restart, with a clearer error otherwise — so staged
  verdicts aren't lost.
- **Could not reproduce** the `None is not of type 'object'` submit crash in
  current code — an unresolvable quote now returns cleanly and flags the leaf, so
  it was likely pre-structured-I/O. The unresolved-reason work covers the
  actionable core of that report.
- Status: done. 28 tests pass (was 21).

## 2026-07-19 · Removed the critical floor entirely (reverses all prior floor decisions)
Deleted the critical-floor overlay root and branch: `governance.py`, the
`check_critical_floor` tool, the `critical_floor` block + per-leaf flags in the
spec YAML, the floor distribution in `aggregate_corpus`, the `critical_floor`
markers in `corpus.py`/`validate.py`, the render banner + ⚑ markers, and the
`SUPPLEMENT_CONFIDENT` / indeterminate-gating machinery that existed only to
qualify floor failures. The tool now outputs the 39 verdicts + evidence + a
completeness tally, and makes no pass/fail claim.
- **Why:** the floor was a BSCL invention, not part of published TARGET (which
  deliberately tiers no items). In a tool whose value proposition is faithfully
  completing the TARGET checklist, a non-TARGET pass/fail gate was off-message
  and actively confusing in testing — it read as a *quality/adequacy* judgment
  layered on top of *reporting-completeness* scoring, two different registers.
  It also added no information: it was a derived rule over six verdicts a reader
  can already see in the table. The user hit exactly this confusion on a real
  paper and chose full removal over demote-to-opt-in.
- **What was preserved:** the substantive causal-inference insight (time zero,
  estimand, identifying assumptions are the causal spine) still lives in the
  leaf `assessor_notes`; the "absence ≠ finding" safeguard now rests on
  `supplement_status` being surfaced on every render (a reader can discount a
  not_reported that may reflect an un-ingested appendix) rather than on the
  floor's indeterminate gating.
- **This supersedes** the earlier floor decisions below (strict floor, floor as
  BSCL overlay, indeterminate-gating). They are kept as history; the floor no
  longer exists.
- Status: done. 21 tests pass (was 24; three floor-specific tests removed, their
  non-floor coverage folded into the finalize/aggregate/render tests).

## 2026-07-19 · Structured tool I/O (inputs + output schemas)
Replaced JSON-string tool parameters with structured array/object inputs
(`submit_scaffold_verdicts(items=[...])`, `check_critical_floor(assessment={...})`,
`aggregate_corpus`/`build_coding_sheet(assessments=[...])`,
`validate_against_gold(instrument=[...], human_codings=[...])`) and declared
`outputSchema` on all nine tools via `total=False` TypedDicts.
- **Why:** the JSON-string params were a workaround; the 2026-07-28 MCP spec
  lifts tool in/output to full JSON Schema 2020-12, and the current SDK (1.28.1)
  already supports structured I/O. Cleaner, host-validatable.
- **Gotcha recorded:** the SDK *strictly validates* returns against the schema —
  a missing required field is a hard error. Hence `total=False` (optional keys)
  **and** `X | None` on nullable fields (`n_pages`, `temperature`,
  `pooled_*`, `critical_floor_distribution`). `total=False` alone does not allow
  a present-but-null value.
- Status: done, committed. `assess_manuscript` left as `dict` (polymorphic
  scaffold-vs-judge return).

## 2026-07-19 · Keep judge mode; going open source
Judge mode stays (not deleted) even though it is not used in the interactive
review case.
- **Why:** it will be reused by the separate corpus/batch project, and the
  two-mode architecture is intentional. Project will be published open source.
- **Open-source prep still TODO:** LICENSE (code license distinct from the
  CC BY-ND checklist provenance note), git-history secret scan, CONTRIBUTING.
  `.anthropic-api-key` is git-ignored and was never committed.
- Status: decision recorded; prep not yet done.

## 2026-07-19 · Scaffold is the default assessment mode
`assess_manuscript` defaults to `mode="scaffold"`; the tool is framed around
reviewing one publication.
- **Why:** the everyday case is an agent reviewing a single paper, where the LLM
  is already in the loop — so it should be the scorer. Judge mode (server makes
  its own pinned model call) is redundant there; it earns its keep only in the
  headless/batch corpus case, which lives in a separate project.
- **Judge's actual value** (for the record): pins the whole measurement process
  (model + settings + hashed prompt) server-side, so a corpus result is
  caller-independent, reproducible, and truthfully provenanced — not
  bit-determinism (LLMs aren't bit-deterministic even so).
- Status: done, committed.

## 2026-07-19 · `parse_manuscript` is the primary entry point
Framing across docs/tool descriptions leads with `parse_manuscript` (file-in);
`parse_pmcid` is the corpus/batch or OA-supplement-fetch convenience path.
- **Why:** in practice you are handed a manuscript, not a PMCID. Corollary: when
  given a manuscript, also expect its **supplement** — floor-critical content
  lives there, and `parse_manuscript` takes `supplements=`.
- Status: done, committed.

## 2026-07-08 · Supplement handling + indeterminate-gating
Multi-document ingestion with source-tagged evidence spans; Europe PMC retrieval
(JATS + PMC-hosted supplements); and the rule that a critical-floor failure with
**no supplement ingested** is reported `indeterminate`, not `fail`.
- **Why (empirical):** the Dickerman NEJM exemplar *failed* the floor on its main
  text but its estimand and identifying assumptions were in Table S1 — adding the
  supplement flipped the verdicts. High-impact journals exile methods to
  supplements, so scoring main-text-only systematically under-rates rigorous
  papers. "Absence must never look like a finding."
- `SUPPLEMENT_CONFIDENT = {retrieved, user_provided, none_exists}`; otherwise a
  floor failure is `pending_supplement`.
- Status: done, committed. (The design note it cites was a TARGET-era document, removed 2026-12-07; it is in git history and in target-mcp.)

## 2026-07-08 · Materiality layer deferred; floor kept strict
Did **not** loosen completeness verdicts for "obvious" estimands; deferred a
separate materiality/design-risk scorer to a later release.
- **Why:** letting the model decide an estimand is "obvious enough" reintroduces
  the caller-dependent judgment the pinned design exists to remove. Completeness
  (did they report it?) and materiality (how much does the omission matter?) are
  different axes; keep the first pure and reproducible. Floor calibration is a
  BSCL decision, revisitable once gold-standard data exists.
- Status: deferred by user sign-off.

## 2026-07-08 · Pilot corpus run (n=12) as a shakedown, not a claim
Ran the full pipeline over 12 OA studies to prove it end-to-end and measure
coverage — explicitly *not* to estimate literature-wide reporting rates.
- **Finding:** time zero well reported (7d 0.92), estimand/identifying
  assumptions systematically absent (6g 0.00) — the gap TARGET targets.
- **Guardrail:** the numbers are not gold-standard calibrated; the validation
  harness must run before any such number is a claim.
- Status: done. `docs/pilot-2026-07-08.md`; dashboard artifact.

## 2026-07-07 · The critical floor is a BSCL overlay, not TARGET
The six-leaf non-waivable floor (time zero 6d/7d, estimand 6f/7f, identifying
assumptions 6g/7g.i) is a Black Swan Causal Labs governance overlay.
- **Why:** published TARGET presents all 21 items as essential with **no
  tiering**. Stamped `provenance: bscl_overlay` and kept structurally separable
  so a corpus result never misrepresents TARGET as tiering its own items.
- Status: foundational; enforced in the spec and every floor result.

## 2026-07-07 · Foundational build choices
- **Python + FastMCP** (`mcp[cli]`) — best PDF/scientific tooling, natural fit
  for the batch pipeline.
- **39 leaf subitems**, not 21 items — items 1/6/7 have lettered/roman subitems;
  the leaf is the unit of assessment, grouped back by `item_no`. Makes the 6x↔7x
  specification/emulation pairing machine-checkable.
- **Mandatory verbatim evidence resolved to spans** for every reported/partial
  verdict — makes results auditable and gold-standard adjudication tractable.
- **Own-words re-encoding** of item intent, never the copyrighted checklist text
  (CC BY-ND 4.0). Commons hygiene.
- Status: foundational.
