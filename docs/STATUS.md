# Status

Last updated 2026-12-07.

**tripod-ai-mcp 0.3.0.** Spec `tripod-ai-0.2.1` (default): 64 leaves (27 items,
with item 2 expanded into the 13 TRIPOD+AI for Abstracts items), 136 required
elements, scoped by declared study type (development 59 / evaluation 54 /
both 64). Specs 0.2.0 and 0.1.0 still load, so earlier stamped results stay
reproducible. 100 tests pass (`.venv/bin/python -m pytest -q`).

- **Releases:** 0.2.1 and 0.2.2 are on PyPI and the MCP registry
  (`com.blackswancausallabs/tripod-ai-mcp`). 0.3.0 moves to FastMCP 4, serves
  the fan-out skill over MCP (Skills extension, SEP-2640) and carries shared
  ingestion fixes; it ships with the TRIPOD bundle release (December 2026).
- **Validation:** against human reference coding on 9 papers (Zamagni et al.
  2026): two blind scorers agree on 0.966 of cells; raw agreement with the
  reviewers about 0.68, with the disagreements adjudicated (72% definitional,
  14% instrument error, now fixed in 0.2.1, 13% noise). See the README caveats.
- **Next:** validation on a broader corpus (more clinical areas and model
  families) before any corpus rate is quoted.
- **Siblings:** [tripod-llm-mcp](https://github.com/Black-Swan-Causal-Labs/tripod-llm-mcp)
  and [tripod-srma-mcp](https://github.com/Black-Swan-Causal-Labs/tripod-srma-mcp)
  share this architecture.
