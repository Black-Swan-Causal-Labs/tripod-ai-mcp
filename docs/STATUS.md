# Status & handoff

Snapshot for picking the project back up cold. Last updated 2026-12-07.

## Where this is

**Spec 0.2.1 is the default** (four corrections from the finished human
adjudication; 0.2.0 and 0.1.0 still load). **The adjudication of all 72
definitional cells is FINISHED** (53 instrument, 7 both, 7 reference, 5 neither):
of the 83 disagreements with Zamagni's coding, 72% are definitional, 14%
instrument error, 13% noise. A targeted blind re-score under 0.2.1 (run 5) fixes
all 7 errors the spec and prompt rules target. Prompt rule 12 is now strict
(prompt 0.2.1). **0.2.1 is published** (GitHub, PyPI, MCP registry, 2026-11-30); **0.2.2** (live) fixes PMCID ingestion found in the first real-world test runs; **0.3.0** (staged 2026-12-07 for the TRIPOD bundle release) moves to FastMCP 4, serves the fan-out skill over MCP, and carries the ingestion fixes found building the TRIPOD-LLM and TRIPOD-SRMA siblings (see DECISIONS). See `../zamagni-corpus/FINDINGS.md` for every number.

Forked from `target-mcp` on 2026-08-24 and retargeted to TRIPOD+AI. 100 tests
pass (`.venv/bin/python -m pytest tests/ -q`).

- **GitHub:** https://github.com/Black-Swan-Causal-Labs/tripod-ai-mcp (public).
- **PyPI:** `tripod-ai-mcp` — 0.2.2 live 2026-11-30 (0.3.0 not yet built).
- **MCP registry:** `com.blackswancausallabs/tripod-ai-mcp` (DNS namespace, NOT
  io.github.*) — 0.2.2 live.
- **Release slot:** tentatively 9 Dec 2026, "12 Days of Black Swan".
- **Registered locally** as `tripod-ai-checklist` in `~/.claude.json`; verified
  by a real stdio handshake returning all 11 tools.

## What is built

| Layer | State |
|---|---|
| Spec (`specs/tripod-ai-0.2.1.yaml`) | 64 leaves, 136 required elements, re-based on the official adherence tool; 0.2.1 = 0.2.0 + four adjudication corrections; 0.2.0 and 0.1.0 retained and loadable |
| Study-type gate | `development` 59 / `evaluation` 54 / `both` 64; declared, never inferred |
| Element grid + derived verdict | enforced; contradictions rejected. 26 leaves are BINARY |
| Provenance stamp | binds spec, text, prompt, model AND a digest of the verdicts |
| Ingestion | inherited; heading vocabulary extended; 3 TRIPOD structural detectors |
| Renders (md / html / docx) | working, stamped `TPD-…`, 8 TRIPOD checklist sections |
| Corpus + validation tools | run four times; see `../../zamagni-corpus/FINDINGS.md` |
| Fan-out skill | `.claude/skills/tripod-ai-checklist-fanout/` |
| Tests | 88 passing |

## The adjudication — FINISHED 2026-11-17 (kept for the record)

72 cells where BOTH 0.2.0 blind passes agreed with each other and differed from
Zamagni et al.'s human coding. Scorer noise is excluded by construction, so each
one is either a real difference of definition or a defect both passes share.

**Worksheet (live, decisions save into it):**
https://claude.ai/code/artifact/7d7286e1-8ad6-4ddf-a7f4-a8213d9cd9b4

Four options per cell: `instrument` (its reading is right — record the
difference and keep it), `reference` (the review is right — the spec changes),
`both` (genuinely ambiguous), `neither` (BOTH are wrong — pick the verdict that
should have applied; these are instrument DEFECTS and belong in a bug list, not
in a disagreement rate).

**Done: 72 of 72** (worksheet Version 18). Corrected verdicts are filled in for all 5 `neither` cells.

The same data lives three places, in this order of authority:
1. the artifact (what the user is editing)
2. `../../zamagni-corpus/adjudication/definitional-cells.csv` — merged copy,
   columns `adjudication`, `corrected_verdict`, `note`
3. `../../zamagni-corpus/adjudication/decisions-backup.json` — raw state dump

**To resume: read the artifact's `id="state"` JSON** (Artifact tool,
`action: "read"`, that URL), then re-run the merge that produced the CSV. Do NOT
republish the artifact without re-reading first — the page publishes new versions
of itself every time a decision is recorded, so any local copy goes stale within
seconds of the user clicking.

## Leaf-21 bugs — FIXED 2026-10-09 (prompt rules 11–13, see DECISIONS)

Resolved as: exact-arithmetic-only "recoverable", per-analysis outcome-type
triggers (Tao IS triggered — note 2 below was wrong), and evidence/grid
coherence. Original notes kept for the record:

Adjudicating one leaf surfaced three defects. They are not hypothetical; each was
confirmed against the source text:

1. **Evidence-selection defects on `08_pini_2021` and `17_taeidi_2023`.** The
   scorer cited a sentence containing the outcome-event count as evidence that
   PARTICIPANTS were reported, then marked the events element absent. Pini's own
   quote reads "160 healthy and 102 late IUGR fetuses"; Taeidi's reads "712 women
   … out of 8,888". The verdict `partial` may still be right (per-analysis counts
   genuinely are not given) but the RATIONALE is wrong and would mislead a reader
   of the render. The user adjudicated both `instrument`, endorsing the verdict,
   not the reasoning.
2. **Trigger fires on a continuous outcome — `10_tao_2021`.** Leaf `21.e2`
   triggers unless the outcome is continuous. Tao predicts BIRTHWEIGHT, a
   continuous outcome, so the element should read `not_triggered` and the leaf
   `reported`. It scored `partial`.
3. **"Recoverable" is applied asymmetrically.** The instrument credits `21.e1`
   from a total plus a split ratio (arithmetic), then refuses `21.e2` from a
   total plus an outcome percentage (the same arithmetic). Whatever rule is
   chosen, it must apply to both elements — and the same question governs Tao
   (80/20), Taeidi (70/30), Pini (60/40) and Li (2:8).

## Phase 2 — the record

This is what made the instrument reportable. All four items are now closed;
`../../zamagni-corpus/FINDINGS.md` carries the numbers.

1. ~~**Build the Zamagni gold fixture.**~~ **DONE** —
   `tests/gold/zamagni-2026-table3.json`, 20 papers × 38 leaves, 760 cells,
   both Likert collapses, guarded by three tests.
2. ~~**Get the 20 papers.**~~ **PARTLY DONE** — `../zamagni-corpus/`, see its
   `manifest.json`. **9 of 20 retrieved** as full text (8 as JATS XML from
   Europe PMC / NCBI efetch, 1 as a CC BY PDF). Of the 11 outstanding, **2 are
   open access but MDPI blocks scripted download** (Aslam 2022,
   Gómez-Jemes 2022 — a browser download finishes those in a minute) and **9
   need institutional access**. Every one of the 20 is identified with PMID
   and/or DOI, so nothing needs re-searching. File names carry the Zamagni
   study id as a prefix, which is what keys each paper to its Table 3 column —
   keep it.
3. ~~**Run and report per-leaf agreement.**~~ **DONE for the retrieved 9, twice** —
   see `../zamagni-corpus/FINDINGS.md`. Raw agreement **0.737** over 306 cells
   (9 papers x 34 comparable leaves); as a detector of "fully reported",
   sensitivity 0.60 and specificity 0.93, i.e. the instrument is stricter than
   the reference review. Kappa collapses as predicted (0.000 at 0.89 raw
   agreement on several leaves); AC1 is the statistic to quote. Six leaves have
   AC1 < 0.35 and every one has an identifiable cause; four of the six are
   definitional differences to keep, not errors to tune away. `11` and `5a` are
   the two that warrant adjudication. Gwet's AC1 for the eight floor leaves
   (12d, 14, 16, 20c, 23b, 24, 27a, 27b) where kappa is undefined. Expect
   disagreement on 6c, 8b, 8c by design — see the DECISIONS entry on narrower
   applicability — and adjudicate rather than "fix" the instrument to match.
4. ~~**Fetch Kuijten Appendix C Table 1**~~ **DONE** — retrieved from the
   Elsevier CDN (`../../kuijten-appendix/`), and it is element-level, not just
   per-item. Four of the five predicted targets hit (PPI 0%, sample size 4%,
   data preparation 5%, fairness 6%); model output 95% is the one miss and is
   a genuine defect in leaf `15`.

## Those three tracks are DONE (2026-08-24)

All three completed in one session. Full numbers in
`../../zamagni-corpus/FINDINGS.md`; the load-bearing results:

### 1. Kuijten calibration — done, and the appendix was better than expected
Appendix C Table 1 reports completeness **per element as well as per item** (129
elements against this spec's 167), using the same composition rule this
instrument uses. Retrieved from the Elsevier CDN (`mmc1`–`mmc6.docx`; the paper
is CC BY but is in neither PMC nor Europe PMC), parsed to
`../../kuijten-appendix/kuijten-appendixC.json`, compared by
`../../zamagni-corpus/kuijten_calibration.py`.

**No leaf contradicts in the dangerous direction** — nothing near-universal here
and zero there. 15 leaves sit at the floor on both sides, 3 at the ceiling.
**Four of five pre-registered targets hit** (PPI 0/0, sample size 0/4, data prep
0/5, fairness 0/6). The fifth, model output `15` (11% here against 95%), is a
real defect — see below.

### 2. Server registered — done
Verified by an actual MCP stdio handshake, not by reading the config back.

### 3. Second independent scorer — done, and this is the important one
18 blind subagents (Opus 5, pinned), two batches per paper, no access to run 1,
the gold fixture or FINDINGS. All 9 papers validated and stamped in
`../../zamagni-corpus/assessments2/`, with zero unresolved quotes.

| comparison | cells | raw agreement |
|---|---|---|
| **pass 1 vs pass 2** (test–retest) | 540 | **0.865** |
| pass 1 vs Zamagni gold | 247 | 0.737 |
| pass 2 vs Zamagni gold | 249 | 0.675 |

**83% of run 1's disagreement with the gold standard is structural.** Of the 65
cells where run 1 differed from Zamagni, 54 are reproduced by an independent
scorer, and they concentrate on `20a` `25` `11` `27c` `10` `5a` — the four
"do not tune" leaves plus the two adjudication targets. Only 11 cells are
pass-1 scorer idiosyncrasy.

### What run 2 found that run 1 could not
- **Leaf `15` is defective** — 0.11 agreement between passes, and the trigger on
  `15.e2` is read two ways. The E&E settles it: the trigger is the form of the
  model's stated output, not the presence of a cut-off in a performance table.
- **`not_applicable` is unexpressible through the grid on all-core leaves**
  (`13`, `16`, `23b`). 36 of run 2's NA judgements arrived as an all-`not_triggered`
  grid — the arithmetic meaning of the verdict, and forbidden by the prompt.
  Fix is one sentence in the scaffold prompt.
- **Adjudication of `11` and `5a` is complete.** `11` needs no change and its
  "noisy" label is withdrawn; `5a.e3` is over-bundled and should be split. Two
  genuine run-1 cell errors were found (Tao 2021, Odendaal 2021) and recorded.

## Next, in order

Everything before this point is done. This is the remaining path to release.

1. **Finish the adjudication — 64 cells left.** See the section at the top. The
   leaf order in the worksheet is by cell count, so the next five leaves
   (`25` 8, `20a` 7, `15` 6, `11` 6, `27c` 5) clear 32 more.
2. **Fix the three leaf-21 defects** listed above, and check the same three
   patterns on every other leaf before re-scoring: evidence that supports a
   different element than the one it is filed under, triggers firing on the
   wrong outcome type, and "recoverable" being credited asymmetrically.
3. **Re-score after any spec change**, both passes, and recompute. A spec change
   invalidates the archived runs for comparison purposes; 0.1.0 and 0.2.0 both
   stay loadable precisely so old assessments remain readable.
4. **Rewrite the FINDINGS headline if the adjudication warrants it.** "87% of
   disagreement is definitional" assumes the reproducible cells are definitional.
   Every `neither` decision moves a cell out of that column and into a bug list,
   so the sentence must be recomputed from the finished adjudication, not
   asserted from the run-3/run-4 attribution.
5. **Then publish** (GitHub → PyPI → MCP registry), following the `target-mcp`
   launch entry in DECISIONS. The README must carry the strictness caveat: rates
   from this instrument are NOT interchangeable with rates published by human
   reporting reviews — it is systematically stricter, in a known direction, on
   requirements a reviewer can infer from context.
6. The remaining 11 corpus papers; `9c`, `12d`, `13`, `23b` still rest on n=2–6.

## THE JUDGEMENT CALL TO PRESERVE

Of the six leaves with AC1 < 0.35, **four are definitional differences that must
be kept, not tuned away**:

- `25` - the instrument requires the fairness element that TRIPOD+AI item 25
  explicitly names ("including issues of fairness"); the review's Likert scale
  did not ask for it. The instrument is right and the gold standard is looser.
- `27c` - single-element BINARY leaf, so `partial` is unreachable; the review
  used middle grades. Structural, not judgement.
- `10` - sits exactly on the Likert-2 collapse boundary; agrees under the
  stricter collapse. A mapping artifact.
- `20a` - the instrument demands counts with AND without the outcome; the review
  credited a flow description alone.

Tuning the instrument to match a gold standard it deliberately disagrees with
would be fitting the referee rather than the guideline. Record disagreement;
do not chase it.

**Validation run 2 vindicated this.** A blind second scorer reproduced the
disagreement on all four leaves — they carry 26 of the 54 cells where both
passes agree with each other and differ from the gold standard. They are
properties of the instrument's definitions, exactly as claimed, and not
artefacts of one scorer. Leaf `15` is the counter-example that proves the rule:
it is the one leaf where the two passes did NOT agree with each other, and it is
the one that genuinely needs fixing.

## Later

- TRIPOD-LLM as a second spec. Its applicability is a two-axis grid (research
  design × LLM task: QA/IR/DG/SS/MT/C/OF), which the current single `dev_eval`
  axis cannot express — that is a real design task, not a copy.
- PROBAST+AI cross-walk (Kuijten Table 4 / Appendix F) as a bridge to the
  `robins-i-mcp` server.

## Traps worth remembering

- **The parse cache dies with the server.** `submit_scaffold_verdicts` takes
  `document=` to re-parse; use it rather than re-running the whole review.
- **`study_type` must match** between `assess_manuscript` and
  `submit_scaffold_verdicts`, or leaf coverage fails validation.
- **Output TypedDicts filter the payload.** Three separate times during the
  build, a new field was silently dropped from a tool result because it was not
  declared in the corresponding `TypedDict` in `server.py`
  (`characteristics_table_detected`, `study_type`,
  `off_section_evidence_leaves`). If a field you know is set does not arrive,
  look there first.
- **Evidence quotes die on curly punctuation.** Scoring the corpus, the single
  most common submission failure was a quote copied with a straight apostrophe
  or hyphen where the source has a curly one, an en-dash, or a diaeresis
  (`Hadlock's`, `under-sampled -- using`, `naive Bayes`). The pre-flight check in
  `../zamagni-corpus/score_paper.py` catches these before a wasted submit; keep
  using it, and prefer quote fragments with no punctuation at all.
- **PDF-extracted text can be space-starved.** Li 2023 came out of pypdf with
  words run together (`AprospectivestudywasconductedintheObstetrics...`). Quotes
  must match the ingested form, run-together and all. Prefer publisher XML over
  PDF wherever it exists - 8 of the 9 corpus papers were taken as JATS XML for
  exactly this reason.

- **An artifact that publishes itself must emit the placeholder it renders
  INTO, not the rendered result.** The adjudication worksheet renders its
  masthead into `<div id="mast">`; its first self-published version emitted the
  rendered masthead instead, so the next load found no `#mast`, threw on
  `null.outerHTML`, and showed a blank page under a correct header. Any
  self-reproducing page needs a round-trip test: rebuild the document from what
  the page would publish, re-extract its parts, and assert they are identical.
- **Never regex over a file that contains its own template.** Patching the
  worksheet's state block with
  `re.sub(r'(<script ... id="state">).*?(</script>)', ...)` matched a SECOND
  time inside the page's own `buildDoc()` template string and ate every
  function after it. The file looked fine and was 60% gone. Use indexed,
  count-asserted string replacement on generated files.
- **Supplementary material was audited and is NOT a live limitation for this
  corpus** — eight of nine papers have no supplements at all (Europe PMC
  `hasSuppl=N`, Crossref for the ninth), and Kuhle's eleven files are ROC
  figures plus tuning and AUC tables carrying no counts, no model and no code.
  Re-check for any new corpus; do not assume it carries over.
