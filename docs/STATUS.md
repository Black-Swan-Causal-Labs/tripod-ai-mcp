# Status & handoff

Snapshot for picking the project back up cold. Last updated 2026-08-24.

## Where this is

**Phase 0 complete and green. Not published anywhere. Not validated.**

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

1. **Build the Zamagni gold fixture.** Table 3 of the AJOG MFM paper is a
   20-paper × 38-leaf Likert matrix and it is machine-parseable straight out of
   the PDF text layer — a regex on `^\s*((?:\d\s?)+[a-g]?)\s+([1-4-]{10})\s+([1-4-]{10})\s*$`
   yields 760 cells (60 of them N/A). Collapse: 1→not_reported, 2–3→partial,
   4→reported, dash→not_applicable; run 3→reported as sensitivity.
2. **Get the 20 papers.** Zamagni Table 1 names all of them (author + year +
   title). Most should be retrievable; record any that are not, since a missing
   paper is a coverage caveat not a silent drop.
3. **Run and report per-leaf agreement.** Gwet's AC1 for the eight floor leaves
   (12d, 14, 16, 20c, 23b, 24, 27a, 27b) where kappa is undefined. Expect
   disagreement on 6c, 8b, 8c by design — see the DECISIONS entry on narrower
   applicability — and adjudicate rather than "fix" the instrument to match.
4. **Fetch Kuijten Appendix C Table 1** (per-item rates; the paper is CC BY but
   the appendix is not in the local PDF) and check calibration against it: PPI
   0%, sample size 4%, data preparation 5%, fairness 6%, model output 95%.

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
