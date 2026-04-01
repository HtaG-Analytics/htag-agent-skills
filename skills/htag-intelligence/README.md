# htag-intelligence

**MCP skill for Australian property data via HtAG Analytics.**

This skill teaches AI agents how to use the full suite of HtAG MCP tools — from resolving a suburb name to producing a complete market analysis with correctly interpreted metrics.

## What It Does

When loaded, the agent gains the ability to:

- **Resolve locations** — Convert suburb names and LGA names into the correct area IDs, handling ambiguity automatically
- **Batch API calls** — Fire all independent market endpoints in parallel after the lookup step
- **Interpret metrics** — Apply the correct thresholds to supply, demand, growth, risk, and scoring data
- **Handle edge cases** — Null property estimates, zero values, vacancy calculation limits, confidence levels
- **Format responses** — Structure output with headlines, tables, interpretation, and investment takeaways

## Integration Patterns

The skill covers five core workflows:

| Pattern | Use Case | Example Prompt |
|---------|----------|----------------|
| **Full Suburb Analysis** | Market overview | "What's the market like in Paddington QLD?" |
| **Property Valuation** | Address-level estimate | "How much is 42 Smith St, Brisbane worth?" |
| **Trend Analysis** | Time-series data | "How have prices changed in Bondi over 5 years?" |
| **Supply-Demand Deep Dive** | Market balance | "Is supply tightening in Melbourne's inner west?" |
| **Risk Assessment** | Hazard and economic risk | "What are the risks for investing in Cairns?" |

## Key Metrics Covered

- **RCS Scores** (Capital Growth, Cashflow, Lower Risk, Overall)
- **Growth Rate Cycle (GRC)** and Price Index
- **Growth Pattern Deviation (GPD)** and Spillover Potential (GSP)
- **Typical Price**, Gross Yield, Volatility Index
- **Stock on Market**, Inventory, Building Approvals, Hold Period
- **Days on Market**, Vacancy Rate, Clearance Rate, Search Index
- **IRSAD**, RO Ratio, EDI, MAD Index, Affordability Index

## Prerequisites

This skill requires an active connection to the **HtAG MCP Server**. Visit [htag.com.au](https://www.htag.com.au) for access.

## Installation

```bash
# Copy to Claude Code skills directory
cp SKILL.md ~/.claude/skills/htag-intelligence.md
```

See the [main README](../../README.md) for alternative installation methods.
