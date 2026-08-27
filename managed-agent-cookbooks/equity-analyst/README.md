# Equity Analyst — managed-agent template

## Overview

Single-name stock review — business model, financials, valuation, DCF (data permitting), peer comps, bull/base/bear scenarios, catalysts and risks, thesis, and a final attractive / fairly valued / overvalued rating. Same source as the [`equity-analyst`](../../plugins/agent-plugins/equity-analyst) Cowork plugin — this directory is the Managed Agent cookbook for `POST /v1/agents`.

## Deploy

```bash
export ANTHROPIC_API_KEY=sk-ant-...
export CAPIQ_MCP_URL=... FACTSET_MCP_URL=... DALOOPA_MCP_URL=...
../../scripts/deploy-managed-agent.sh equity-analyst
```

## Steering events

See [`steering-examples.json`](./steering-examples.json). Fan out across a coverage list from your orchestration layer — one session per ticker.

## Security & handoffs

Filings, transcripts, and web-fetched content are untrusted. Three-tier isolation:

| Tier | Touches untrusted docs? | Tools | Connectors |
|---|---|---|---|
| **`filing-reader`** | **Yes** | `Read`, `Grep` only | None |
| `analysis-runner` / Orchestrator | No | `Read`, `Grep`, `Glob`, `Agent` | CapIQ, FactSet, Daloopa (read-only) |
| **`note-writer`** (Write-holder) | No | `Read`, `Write`, `Edit` | None |

`filing-reader` returns length-capped, schema-validated JSON — only facts explicitly present in the source, never an inferred figure. `analysis-runner` enforces the DCF data gate: if the minimum inputs aren't available, it returns `dcf.performed = false` with the specific missing input rather than a placeholder valuation. `note-writer` produces `./out/equity-review-<ticker>.md` (and an Excel workbook via `comps-analysis`/`dcf-model` only if the steering event asks for one).

**Discipline carried into every tier:** facts, external estimates (consensus/guidance), and the analyst's own assumptions and conclusions stay labeled and separated end to end — no tier is permitted to collapse that distinction to save a step, and no tier fills a data gap with an invented number.

**Handoff:** for a full 30-50 page institutional initiation report or a live Excel model as the primary deliverable, emit a `handoff_request` for the `initiating-coverage` skill's owning workflow; `scripts/orchestrate.py` routes it. For a post-earnings update on a name already reviewed, hand off to `earnings-reviewer` instead of re-running this agent from scratch.

**Not guaranteed:** this is research work product for a qualified professional's review — it is not investment, legal, tax, or accounting advice, and does not size or place trades.
