# Status & handoff

Snapshot for picking the project back up cold. Last updated 2026-08-24.

## Where this is

**Phase 0 complete and green. First validation run done (n=9). Not published
anywhere. No rate from this instrument is reportable yet.**

Forked from `target-mcp` on 2026-08-24 and retargeted to TRIPOD+AI. The spec is
authored, the study-type gate and element-grid enforcement work, the full tool
surface round-trips to a stamped artifact, and 64 tests pass.

- **Not on GitHub.** No remote configured; `git init` was run, nothing pushed.
- **Not on PyPI.** `pyproject.toml` says `tripod-ai-mcp` 0.1.0; never built.
- **Not in the MCP registry.** `server.json` is filled in but unpublished.
- **Not registered with any client.** `~/.claude.json` still lists only
  `target-checklist` and `dag-studio`. To use it here, add:
  `"tripod-ai-checklist": {"command": ".../tripod-ai-mcp/.venv/bin/python",
  "args": ["-m", "tripod_ai_mcp.server"]}`

## What is built

| Layer | State |
|---|---|
| Spec (`specs/tripod-ai-0.1.0.yaml`, 2700+ lines) | 64 leaves, 167 required elements, authored from the checklist + E&E Light |
| Study-type gate | `development` 60 / `evaluation` 54 / `both` 64; declared, never inferred |
| Element grid + derived verdict | enforced; contradictions rejected with actionable messages |
| Ingestion | inherited; heading vocabulary extended; 3 TRIPOD structural detectors |
| Renders (md / html / docx) | working, stamped `TPD-…`, 8 TRIPOD checklist sections |
| Corpus + validation tools | inherited, wired, tested — **never run on real data** |
| Fan-out skill | `.claude/skills/tripod-ai-checklist-fanout/` |
| Tests | 64 passing (`.venv/bin/python -m pytest tests/ -q`) |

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

## Next: Phase 2 is the priority

Everything else is polish; this is the thing that makes the instrument
reportable.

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
3. ~~**Run and report per-leaf agreement.**~~ **DONE for the retrieved 9** —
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
4. **Fetch Kuijten Appendix C Table 1** (per-item rates; the paper is CC BY but
   the appendix is not in the local PDF) and check calibration against it: PPI
   0%, sample size 4%, data preparation 5%, fairness 6%, model output 95%.

## Agreed next steps (chosen 2026-08-24, for a fresh session)

Three tracks, in the order they were agreed. All three are independent of each
other; the second is two minutes and unblocks day-to-day use.

### 1. Kuijten calibration check, then adjudicate leaves 11 and 5a
Fetch Kuijten et al. Appendix C Table 1 (per-item completeness across 93
studies; the paper is CC BY, the appendix is not in the local PDF). Compare
against the rates this instrument produced on the 9-paper corpus. This tests
something the Zamagni comparison structurally cannot: whether the RATES are
right at scale. Two targets already match (PPI 0%, sample size 0% vs their 4%);
the appendix gives all 27 items instead of the five section-level figures in
Table 2.

Then adjudicate `11` (missing data) and `5a` (data sources) against the source
papers. These are the only two low-AC1 leaves that look like genuine noise:
`11` disagrees in BOTH directions, the signature of an inconsistent rule rather
than a systematic offset, and `5a` is the one leaf where the instrument is
consistently MORE lenient than the reviewers (5/5). Do not touch `25`, `27c`,
`10` or `20a` - see the judgement call below.

### 2. Register the server locally
It is not in `~/.claude.json` yet, so it cannot be used outside the scripts in
`../zamagni-corpus/`. Add:

```json
"tripod-ai-checklist": {
  "command": "/Users/jddmacbook/Desktop/Testing Folder for AI/TRIPOD Reporting Checklist/tripod-ai-mcp/.venv/bin/python",
  "args": ["-m", "tripod_ai_mcp.server"]
}
```

### 3. Second independent scorer
Everything in validation run 1 is ONE scorer, so nothing in it separates
instrument error from scorer error. Fan out subagents to re-score the 9 papers
blind against the same scaffold, then compare to `../zamagni-corpus/assessments/`.
The fan-out skill in `.claude/skills/tripod-ai-checklist-fanout/` has the
batching. Pin the model explicitly - the render can only name what scored if you
do.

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

## Then

- Publish (GitHub → PyPI → MCP registry), following the `target-mcp` launch
  entry in DECISIONS.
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
