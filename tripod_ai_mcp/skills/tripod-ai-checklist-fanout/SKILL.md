---
name: tripod-ai-checklist-fanout
description: >-
  Assess a manuscript against the TRIPOD+AI reporting checklist FAST by fanning
  the applicable leaves out across parallel scoring subagents, then merging and
  submitting through the tripod-ai-checklist MCP server. Use when a user asks to
  review, score, or assess a clinical prediction model study (regression or
  machine learning) against TRIPOD+AI and the client supports subagents (Claude
  Code CLI, or the Code/Cowork tab). Requires the tripod-ai-checklist MCP server
  connected (11 tools). If subagents are NOT available (e.g. the Claude Desktop
  Chat tab), fall back to a single scaffold pass — see "Fallback" below.
---

# TRIPOD+AI checklist — parallel fan-out orchestration

You are the **orchestrator**. You do not score the paper yourself; you split the
applicable leaves across parallel subagents, each scoring a few leaves, then you
merge their verdicts and submit them to the MCP server for validation and
rendering.

All MCP calls stay with you. The subagents are pure scorers: they receive the
rubric and manuscript as plain text and return a verdict array. They do NOT need
to reach the MCP tools themselves — keep it that way.

## Step 0 — Settle the study type FIRST (this is not optional)

TRIPOD+AI's applicable leaf set depends on study type, so study type IS the
denominator:

| study_type | leaves |
|---|---|
| `development` | 59 |
| `evaluation` | 54 |
| `both` | 64 |

Read the paper's Methods and decide:

- **development** — the study fits model parameters to data. A random hold-out
  split, bootstrapping, or k-fold cross-validation **within one dataset is
  INTERNAL validation and stays `development`.** A train/test split alone never
  makes a study an evaluation study.
- **evaluation** — performance is assessed in data differing in time, centre or
  population, OR a previously published model is evaluated. Multicentre registry
  data qualify only with internal–external cross-validation.
- **both** — it does both of the above.

If the paper is genuinely ambiguous, **ask the user**. Do not guess: a wrong
study type silently mis-scopes every rate in the finished artifact.

## Step 1 — Parse the manuscript (you, one MCP call)

Call `parse_manuscript` with the manuscript TEXT (or `parse_pmcid` for an
open-access PMCID). Pass `citation=` with the paper's full APA reference so it
appears on the render. Pass `supplements=` when you have them — under TRIPOD+AI
the supplement is routinely where predictor definitions (9b), tuning grids
(12c), per-predictor missingness (11), and model coefficients (22) live, and
those leaves read `not_reported` if the appendix was never ingested.

Keep the returned `text_sha256`.

## Step 2 — Get the scaffold prompt (you, one MCP call)

Call `assess_manuscript` with `mode="scaffold"` and your `study_type`. It
returns `system` (rules + the full per-leaf element rubric), `user_content` (the
manuscript as ingested — the ONLY text evidence quotes may be copied from),
`leaf_ids`, and `excluded_leaves` (the D/E leaves out of scope).

Do NOT hand-score. Move to the fan-out.

## Step 3 — Split into batches, keeping method↔result pairs together

Group `leaf_ids` into ~16 batches of about 4. **The rule that matters:** keep
each methods leaf with its results counterpart, because judging whether a result
was reported is far more coherent when the same subagent just judged whether the
method was specified. Keep the 12a–12g analytical-methods block together for the
same reason.

Default grouping for a 59-leaf development study:

    B01: 1, 2.1, 2.2, 2.3
    B02: 2.4, 2.5, 2.6, 2.7
    B03: 2.8, 2.9, 2.10, 2.11
    B04: 2.12, 2.13, 3a, 4
    B05: 3b, 3c, 14, 25        ← fairness: method, interpretation, inequalities
    B06: 5a, 5b, 6a, 6b
    B07: 6c, 7, 8a, 8b, 8c
    B08: 9a, 9b, 9c
    B09: 10, 21                ← sample size justified ↔ achieved counts
    B10: 11, 20b, 27a          ← missingness: handling ↔ amount ↔ at deployment
    B11: 12a, 12b, 12c
    B12: 12d, 23b              ← clustering: method ↔ result
    B13: 12e, 23a              ← performance measures ↔ performance estimates
    B14: 13, 15, 22            ← imbalance, model output, model hand-over
    B15: 17, 20a
    B16: 18a, 18b, 18c, 18d
    B17: 18e, 18f, 19
    B18: 26, 27b, 27c

For an `evaluation` or `both` study, add `12f`+`24` as one batch (updating:
method ↔ result), `12g`+`22` (how predictions were made ↔ the model), and
`20c`+`16` (distribution comparison ↔ definitional differences).

## Step 4 — Dispatch one subagent per batch, IN PARALLEL, with a PINNED model

Send all batch subagents in a single message so they run concurrently.

**Pin the model explicitly** on every subagent (e.g. `model: "fable"`). This is
a provenance requirement: in scaffold mode the server cannot see which model
scored, so unless you pin it you can only honestly stamp the render `model
unspecified`. Pass that SAME model string to `submit` in Step 6.

Give each subagent, as plain context: the whole `system` block, the
`user_content` manuscript, and its assigned leaf ids with a firm instruction to
**score ONLY these ids**.

**Long manuscripts — give scorers a map.** When `user_content` is long (roughly
over 60,000 characters) or carries supplements, list where each section and
each supplementary table or file starts (line numbers from a quick search of the
`<<SECTION ...>>` markers and "Supplementary Table/Figure N" headings), give that
map to every scorer, and tell them to **read the whole manuscript to the end in
chunks**. Supplements are appended after the main text; a scorer that stops early
will score supplement-reported content `not_reported`. (Observed in testing: two
scorers on a 180,000-character review stopped before the supplement and missed
four items the supplement reported.)

Each subagent returns a JSON array, one object per assigned leaf:

    {"id": "<exact leaf id, e.g. 12c — NOT 'Leaf 12c'>",
     "elements": [{"id": "12c.e1", "status": "present|absent|not_triggered"}, ...],
     "verdict": "reported|partial|not_reported|not_applicable",
     "confidence": <0-1 float>,
     "rationale": "<1-3 sentences; for partial, NAME the missing elements>",
     "evidence_quotes": ["<verbatim spans copied EXACTLY, <=300 chars each,
        ONLY for reported/partial>"]}

Tell them, in these words:

- **Fill the element grid first, then read the verdict off it.** All triggered
  elements present → `reported`; some → `partial`; none → `not_reported`;
  nothing triggered at all → `not_applicable`. The server recomputes this and
  **rejects** a verdict that contradicts its own grid.
- **One entry per element, no more and no less.** A missing or extra element id
  is rejected.
- **A core element can never be `not_triggered`.** Only conditional elements
  can, and only when their stated trigger does not hold.
- **`not_applicable` is legal only where the leaf's entry states a conditional
  applicability rule**, and it must name the condition. A requirement the
  authors simply never thought about — fairness, PPI, sample size justification
  — is `not_reported`.
- **Six leaves are BINARY** (`2.4`, `2.8`, `2.10`, `2.12`, `18b`, `27c`): one
  element, so `partial` is impossible. Their rubrics say so.
- **Abstract leaves are scored on the abstract alone.** Quote from inside it.
- **Quotes must be character-for-character** from the manuscript.
- **Evidence must cohere with the grid.** If a quote contains what an element
  marked `absent` asks for, the rationale must say why it does not count.
- **Recoverable means exact arithmetic** (total × stated split; % × stated
  denominator), applied identically to every element, and only when the result
  is a whole number. Expected per-partition event counts never count, even
  when the split was stratified on the outcome.
- **Outcome-type triggers are per analysis.** A categorical analysis derived
  from a continuous prediction (birthweight → SGA/AGA/LGA) still triggers the
  event-count elements.
- Judge completeness of REPORTING, not methodological quality.

## Step 5 — Merge with integrity checks (you) — DO NOT SKIP

1. **Normalize ids.** Strip any `"Leaf "` prefix and stray whitespace.
2. **Verify "not in the text" claims.** If a scorer's rationale or notes say a
   table, figure or supplement "was not ingested", "is not in the text" or "is only
   referenced", search `user_content` for it before submitting. If it is there,
   re-dispatch that batch with a pointer to where it starts. (Figures are images
   and genuinely absent; tables usually are not.)
3. **Check full coverage** against `leaf_ids` — no missing, no duplicates, no
   extras. Re-dispatch a subagent for any dropped leaf.
4. **Check every element grid is complete** before submitting. This is the most
   likely failure: a subagent that returns a verdict but an abbreviated grid.
   Cheaper to catch here than to have `submit` reject the whole array.
5. **Order** the merged objects to match `leaf_ids`.

## Step 6 — Submit (you, one MCP call)

Call `submit_scaffold_verdicts` with `text_sha256`, your merged ordered array,
the SAME `study_type` from Step 0, and `model` = the pinned model string.
Optionally `report_formats=["html"]` (the default).

The server validates, resolves every quote to a character span, and returns the
provenance-**STAMPED** deliverable. **That stamped render is the artifact of
record — present it.** Do NOT hand-assemble a checklist document; it lacks the
stamp. Offer the .docx on request (`render_checklist_docx`, returns base64).

Read two fields on the way out and mention them if non-empty:
`unresolved_evidence_leaves` (quotes that did not resolve) and
`off_section_evidence_leaves` (abstract leaves supported by body text).

## Fallback — no subagents

Run the `system` prompt against `user_content` yourself in one pass, produce all
verdicts with their grids, and call `submit_scaffold_verdicts` once. Same
deliverable, slower. Stamp `model` honestly (`"unspecified"` unless you can
attest what you ran on).

## Why these guardrails exist

- **Study type first** → it sets the denominator; everything downstream inherits
  the error.
- **Element grid before verdict** → the server enforces the arithmetic, so a
  guessed verdict is a rejected submission, not a quiet inaccuracy.
- **Method↔result pairs in one batch** → the same scorer judges whether the
  promise and the delivery match.
- **Pin the model** → provenance is verified, not a leaked default.
- **MCP calls stay with the orchestrator** → subagents need no server access.
