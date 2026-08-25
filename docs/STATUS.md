# Status & handoff

Snapshot for picking the project back up cold. Last updated 2026-08-24.

## Where this is

**Spec 0.2.0 is a RE-BASE on the official TRIPOD+AI adherence tool (de Kanter et
al. 2026): 131 of its 136 elements correspond one-to-one with that tool's, and
the correspondence is enforced by tests. Four validation runs done: two under the
superseded 0.1.0, two under 0.2.0. **Test-retest between independent blind
scorers is 0.966** (505 cells) and 89% of the residual disagreement with the
human reference review is definitional rather than noise. Not published
anywhere.**

Forked from `target-mcp` on 2026-08-24 and retargeted to TRIPOD+AI. The spec is
authored, the study-type gate and element-grid enforcement work, the full tool
surface round-trips to a stamped artifact, and 81 tests pass.

- **Not on GitHub.** No remote configured; `git init` was run, nothing pushed.
- **Not on PyPI.** `pyproject.toml` says `tripod-ai-mcp` 0.1.0; never built.
- **Not in the MCP registry.** `server.json` is filled in but unpublished.
- **Registered locally (2026-08-24).** `~/.claude.json` now lists
  `tripod-ai-checklist` alongside `target-checklist` and `dag-studio`; a real
  stdio handshake against the registered command returns all 11 tools. A session
  loads MCP servers at startup, so it appears in sessions started after
  registration.

## What is built

| Layer | State |
|---|---|
| Spec (`specs/tripod-ai-0.2.0.yaml`) | 64 leaves, 136 required elements, re-based on the official adherence tool; 0.1.0 retained and still loadable |
| Study-type gate | `development` 59 / `evaluation` 54 / `both` 64; declared, never inferred |
| Element grid + derived verdict | enforced; contradictions rejected with actionable messages |
| Ingestion | inherited; heading vocabulary extended; 3 TRIPOD structural detectors |
| Renders (md / html / docx) | working, stamped `TPD-…`, 8 TRIPOD checklist sections |
| Corpus + validation tools | run twice on real data; see `../../zamagni-corpus/FINDINGS.md` |
| Fan-out skill | `.claude/skills/tripod-ai-checklist-fanout/` |
| Tests | 81 passing (`.venv/bin/python -m pytest tests/ -q`) |

## Proof it works end to end

A hand-scored synthetic development study (a plausible NELA 30-day mortality
model) round-trips through `parse_manuscript` → `assess_manuscript` →
`submit_scaffold_verdicts` to a stamped HTML/Markdown artifact:

```
STAMP: TPD-002CB0E7A3AC
29 reported · 16 partial · 7 not reported · 8 N/A · 4 out of scope
applicable 60 · denominator 52 · 55.8% fully reported
unresolved evidence: none · off-section abstract evidence: none
```

55.8% on a deliberately well-written paper sits sensibly above Kuijten's 45%
median for real orthopaedic ML papers, which is the only sanity check available
until Phase 2.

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

0. ~~**Re-base the spec on the official adherence tool**~~ **DONE** — spec
   0.2.0 shipped, runs 3 and 4 re-scored against it, numbers in
   `../../zamagni-corpus/FINDINGS.md`. What follows is the remaining path to
   release, in order.

0b. ~~**Bind the provenance stamp to the verdicts.**~~ **DONE** — the basis now
   covers the model and a digest of the assessment content (verdicts, element
   statuses, rationales, evidence quotes), excluding the timestamp so identical
   content still stamps identically. Stamp collisions between runs 3 and 4 went
   from 9/9 to 0/9; all 36 archived artifacts were re-rendered. Stamps issued
   before this change are void.

~~0-old. Re-base the spec on the official adherence tool** (de Kanter et al. 2026,
   J Clin Epidemiol 112118 — 37 items, 136 elements, by the TRIPOD+AI authors).
   This supersedes the two fixes below and is the single highest-value change:
   it converts the server from a defensible reading of the guideline into an
   executable implementation of the published tool. Ship spec **0.2.0**.
   Not open access — map and cite, never copy.
   (de Kanter et al. 2026 — 37 items, 136 elements, by the TRIPOD+AI authors).~~
   All three element fixes landed with it: leaf `15`'s trigger, `5a.e3`
   unconditional, `11.e1` deleted as a double count of `20b.e2`.

1. **Human adjudication of the 72 definitional cells.** Two model passes
   agreeing is not the same as being right, and this is the last thing between
   the instrument and a defensible published rate. Worksheet ready at
   `../../zamagni-corpus/adjudication/definitional-cells.{md,csv}` — grouped by
   leaf, because settling a leaf usually settles every paper under it.
2. **One sentence in the scaffold prompt** on how to submit `not_applicable`,
   with a test asserting the prompt says it.
3. The remaining 11 corpus papers; `9c`, `12d`, `13`, `23b` still rest on n=2–6.
4. A human adjudicator on the 54 definitional cells. Two model passes agreeing is
   not the same as being right.
5. Publish (GitHub → PyPI → MCP registry), following the `target-mcp` launch
   entry in DECISIONS.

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
