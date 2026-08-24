# TRIPOD+AI Checklist MCP

An MCP server that operationalizes the **TRIPOD+AI** reporting guideline
(Collins et al., *BMJ* 2024;385:e078378) as a deterministic, provenanced
instrument for measuring how completely a clinical prediction model study
reports what the checklist requires — whether the model was built with
regression or with machine learning.

It answers one question, per item, with evidence: *did this paper report this?*
It does **not** judge whether the study was well done. A clearly reported bad
choice is `reported`.

## What makes this different from a rubric

**Verdicts are derived, not asserted.** TRIPOD+AI ships an official expanded
checklist (the "Explanation & Elaboration Light" supplement) that enumerates
what each item actually requires. Those enumerations are encoded per leaf as
**167 required elements**. The assessor marks every element
`present` / `absent` / `not_triggered`, and the server computes the verdict:

| element grid | verdict |
|---|---|
| every triggered element present | `reported` |
| some present, some absent | `partial` |
| every triggered element absent | `not_reported` |
| nothing triggered at all | `not_applicable` |

A verdict that contradicts its own grid is **rejected** with a message naming
the contradiction. This is the difference between a rubric an assessor can
drift against and an instrument that enforces its own rule.

## Structure

27 published items → **64 scoreable leaves**. Item 2 (Abstract) delegates
entirely to the *TRIPOD+AI for Abstracts* checklist, so it is expanded into its
13 constituent leaves (`2.1`–`2.13`) — which also means an item-2 roll-up
reproduces the 52-leaf view on demand.

**Study type sets the denominator.** The published D / E / D;E tags mean the
applicable leaf set depends on what kind of study this is:

| `study_type` | applicable leaves |
|---|---|
| `development` | 60 |
| `evaluation` | 54 |
| `both` | 64 |

This is **declared, never inferred**. A train/test split, bootstrap, or k-fold
cross-validation inside a single dataset is *internal validation* and makes a
study `development`; `evaluation` requires data differing in time, centre or
population, or a previously published model. (Encoded from Kuijten et al.,
*J Clin Epidemiol* 2026;199:112438, whose definition both reference reviews
applied.) Getting it wrong silently mis-scopes every rate you compute.

Leaves excluded by study type render as **out of scope**, visibly distinct from
`not_reported` — a reader sees the whole published checklist and why each item
carries no verdict.

## Review flow

```
parse_manuscript      → SectionMap with character-offset, source-tagged spans
assess_manuscript     → the rubric + prompt for YOU to run (scaffold mode)
submit_scaffold_verdicts → validates, resolves evidence, returns the STAMPED artifact
```

The stamped render returned in `report` is the **artifact of record**. Do not
hand-assemble a checklist document: it will lack the provenance stamp, which is
derived from the spec version, the hash of the exact ingested text, and the
prompt hash, and is therefore not forgeable by a document that was not produced
by this renderer.

Eleven tools: `get_checklist`, `parse_manuscript`, `parse_pmcid`,
`assess_manuscript`, `submit_scaffold_verdicts`, `render_checklist`,
`render_checklist_docx`, `render_checklist_html`, `aggregate_corpus`,
`build_coding_sheet`, `validate_against_gold`.

## Install

```bash
pip install tripod-ai-mcp
```

```json
{
  "mcpServers": {
    "tripod-ai-checklist": {
      "command": "tripod-ai-mcp"
    }
  }
}
```

## Deliberate design choices

**Evidence is confined to the scored section for abstract leaves.** The
abstract is a self-contained reporting unit under TRIPOD+AI, so a quote that
resolves outside it does not satisfy an abstract leaf; such quotes are flagged
in `off_section_evidence_leaves`.

**External artifacts are judged on the pointer, not the contents.** Several
leaves (18c–18f, 22, 12g) are satisfiable by pointing at a repository,
protocol, registration, model object or API. The server never fetches those.
It scores whether the pointer is specific and resolvable — a URL, DOI,
accession, or registration number. "Data available upon reasonable request" is
named in the guideline itself as a platitude to avoid, and does not satisfy the
element. Every render states this limit.

**Six leaves are binary by construction.** `2.4`, `2.8`, `2.10`, `2.12`, `18b`
and `27c` carry a single required element, so `partial` is arithmetically
unreachable for them. Their rubrics say so explicitly, and a spec-load
invariant enforces that they keep saying so.

**Item wording is ours, not the guideline's.** The render shows this
instrument's own re-worded item labels, not the published checklist wording,
because no explicit redistribution licence for the TRIPOD+AI checklist could be
verified when this was built. The render says so and points at
[tripod-statement.org](https://www.tripod-statement.org/) for the authoritative
text. If that licence is confirmed, populating `OFFICIAL_TEXT` in
`render.py` switches the item column over with no other change.

## Validation status

**Not yet validated against the gold standard.** The instrument produces a
scientific claim ("X% of prediction model studies report item Y"), so it has to
be validated as a measurement instrument before any corpus run is reportable.
Two reference datasets are available and neither has been run yet:

- **Cell-level** — Zamagni et al. (*Am J Obstet Gynecol MFM* 2026;8:101862)
  Table 3 is a 20-paper × 38-leaf matrix on a 1–4 Likert scale with explicit
  N/A. Eight of those leaves are constant at the floor across all 20 papers, so
  kappa is undefined there and Gwet's AC1 is the statistic to read.
- **Aggregate** — Kuijten et al. (*J Clin Epidemiol* 2026;199:112438) report
  per-section completeness across 93 studies, usable as a calibration check.

`build_coding_sheet` and `validate_against_gold` exist for this and are tested,
but no agreement figures have been computed. Do not quote rates from this
instrument until they have.

## Attribution

TRIPOD+AI is the work of Collins, Moons, Dhiman, Riley and colleagues. This
server is an independent implementation and is not endorsed by the TRIPOD
group. The encoded spec re-words item intent and requirements in its own words
and is **not a substitute for the published checklist**.

Sibling servers built on the same architecture: `target-mcp` (TARGET, for
target-trial emulations) and `robins-i-mcp`.

Apache-2.0.
