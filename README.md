<p align="center">
  <img src="docs/htag_logo_blue.svg" alt="HtAG Analytics" width="80" />
</p>

<h1 align="center">HtAG Agent Skills</h1>

<p align="center">
  <strong>Open-source skills that bring Australian property intelligence into your AI agent.</strong>
</p>

<p align="center">
  <a href="https://www.htag.com.au">Website</a> &middot;
  <a href="#available-skills">Skills</a> &middot;
  <a href="#installation">Installation</a> &middot;
  <a href="#licence">Licence</a>
</p>

---

## What is this?

This repository contains **agent skills** — structured knowledge files that teach AI coding assistants how to use [HtAG Analytics](https://www.htag.com.au) tools correctly and effectively.

Each skill is a self-contained instruction set. When loaded into a compatible agent (Claude Code, Cursor, Windsurf, or any tool that supports the skill/rules format), the agent gains domain expertise: it knows which endpoints to call, how to interpret the data, and how to present results clearly.

**No SDK. No wrapper library. Just knowledge — ready to drop in.**

## About HtAG

[HtAG Analytics](https://www.htag.com.au) (Higher than Average Growth) is an Australian property intelligence platform. We process **150+ metrics** across **5,000+ suburbs** and **400+ LGAs** using machine learning and proprietary methodologies to deliver forward-looking market insights — free from bias, hype, or personal influence.

Core capabilities include:

- **RCS Scores** — Relative Composite Scores ranking suburbs by capital growth, cashflow, and risk
- **Typical Price** — ML-fitted pricing that's more resilient than rolling medians
- **Growth Rate Cycle (GRC)** — Momentum indicators showing where a market sits in its cycle
- **Supply & Demand** — Real-time stock on market, vacancy, days on market, and search indices
- **Property Estimates** — Index-adjusted valuations anchored to actual transaction data
- **Risk & Fundamentals** — Flood, bushfire, economic diversity, socio-economic indicators

---

## Available Skills

| Skill | Description | Requires |
|-------|-------------|----------|
| **[htag-intelligence](skills/htag-intelligence/)** | Full MCP integration skill — location resolution, parallel endpoint batching, metric interpretation, and response formatting for all HtAG property data tools. | [HtAG MCP Server](https://www.htag.com.au) |

> More skills coming soon.

---

## Installation

### Claude Code

Copy the skill file into your Claude Code configuration:

```bash
# From the repo root
cp skills/htag-intelligence/SKILL.md ~/.claude/skills/htag-intelligence.md
```

Or symlink it to stay up to date:

```bash
mkdir -p ~/.claude/skills
ln -s "$(pwd)/skills/htag-intelligence/SKILL.md" ~/.claude/skills/htag-intelligence.md
```

### Other Agents

Each skill is a standard Markdown file with YAML frontmatter. It can be used as:

- A **custom instruction** or **rules file** in Cursor, Windsurf, or similar editors
- A **system prompt** or **context document** for any LLM-based workflow
- A **reference document** loaded into your agent's context window

Simply copy the `SKILL.md` content into whatever format your tool expects.

---

## Repository Structure

```
htag-agent-skills/
  docs/                          # Assets and documentation
    htag_logo_blue.svg           # HtAG logo
  skills/                        # All published skills
    htag-intelligence/           # Property intelligence MCP skill
      SKILL.md                   # The skill definition
      README.md                  # Skill-specific documentation
  README.md                      # This file
```

---

## What's Inside a Skill?

Each skill file (`SKILL.md`) contains:

- **Frontmatter** — name, description, and trigger conditions so agents know when to load it
- **Integration patterns** — step-by-step workflows (e.g., "Full Suburb Analysis", "Property Valuation")
- **Metric interpretation** — thresholds, scales, and what the numbers actually mean
- **Response formatting** — how to structure output so it's useful, not just raw data
- **Edge case handling** — null values, disambiguation, confidence indicators

The goal: an agent that loads this skill should produce the same quality of analysis as someone who has studied the platform for months.

---

## Contributing

We welcome contributions. If you build a skill that extends HtAG's capabilities or improves an existing one:

1. Fork this repository
2. Create your skill under `skills/<skill-name>/`
3. Include a `SKILL.md` and a `README.md`
4. Open a pull request

---

## Licence

This project is licensed under the [MIT Licence](LICENCE).

---

<p align="center">
  Built by <a href="https://www.htag.com.au">HtAG Analytics</a> — Australian property intelligence, powered by data.
</p>
