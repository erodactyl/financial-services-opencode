# Financial Services for OpenCode

Skills, commands, agents, and MCP integrations that turn [OpenCode](https://opencode.ai) into a specialist for financial services — investment banking, equity research, private equity, wealth management, and financial analysis.

Migrated from [anthropics/financial-services-plugins](https://github.com/anthropics/financial-services-plugins) (originally built for Claude Cowork / Claude Code).

## Quick Start

```bash
# Clone the repo
git clone <your-repo-url>
cd financial-services-opencode

# Run OpenCode — agents, skills, and commands are discovered automatically
opencode
```

All 7 domain agents, 53 skills, and 53 commands are available immediately. MCP data providers are configured in `opencode.json`.

## How It Works

The project provides **7 domain agents**, each specializing in a different area of finance. You interact with them in three ways:

### 1. TAB — Switch Between Domain Agents

Press **Tab** to cycle through the available agents. Each agent has a scoped set of skills and a focused system prompt for its domain:

| Agent | Domain | Color |
|-------|--------|-------|
| `financial-analysis` | Core valuation & modeling | Blue |
| `investment-banking` | M&A advisory & deal execution | Dark Blue |
| `equity-research` | Sell-side research & ideas | Green |
| `private-equity` | PE deal lifecycle | Purple |
| `wealth-management` | Client advisory & portfolios | Teal |
| `lseg` | Fixed income, FX & macro (LSEG data) | Orange |
| `spglobal` | S&P Global / Kensho data | Red |

### 2. Slash Commands (fastest for specific tasks)

Every command routes to the right domain agent automatically:

```
/dcf AAPL                      → financial-analysis builds a DCF model
/ic-memo Project Alpha          → private-equity drafts an IC memo
/analyze-bond-basis FGBLc1      → lseg runs bond futures basis analysis
/tear-sheet MSFT                → spglobal generates a company tearsheet
```

### 3. @Mention an Agent

For open-ended tasks, mention the agent directly:

```
@equity-research what are the key catalysts for NVDA this quarter?
@wealth-management prepare a rebalancing plan for a 60/40 portfolio
@investment-banking who would be interested in acquiring a mid-market SaaS company?
```

## Commands Reference

### Core Financial Analysis

| Command | Description |
|---------|-------------|
| `/3-statements` | Fill out a 3-statement financial model template |
| `/comps [company]` | Comparable company analysis with trading multiples |
| `/dcf [company]` | DCF valuation model with comps-informed terminal multiples |
| `/lbo [company]` | LBO model for a PE acquisition |
| `/competitive-analysis [company]` | Competitive landscape analysis |
| `/check-deck` | QC a presentation deck |
| `/debug-model` | Audit a financial model for errors |
| `/ppt-template` | Create a reusable PPT template |

### Investment Banking

| Command | Description |
|---------|-------------|
| `/buyer-list [company]` | Build a buyer universe for sell-side |
| `/cim [company]` | Draft a Confidential Information Memorandum |
| `/teaser [company]` | Anonymous one-page investment teaser |
| `/merger-model [target] [acquirer]` | Accretion/dilution merger model |
| `/deal-tracker` | Track live deal pipeline |
| `/process-letter` | Draft bid instructions |
| `/one-pager [company]` | One-page company strip profile |
| `/datapack [company]` | Assemble a data pack for due diligence |
| `/pitch-deck [topic]` | Create a pitch book |

### Equity Research

| Command | Description |
|---------|-------------|
| `/earnings [company] [quarter]` | Post-earnings analysis and update |
| `/earnings-preview [company]` | Pre-earnings preview with scenarios |
| `/initiate [company]` | Initiating coverage report |
| `/model-update [company]` | Update financial model with new data |
| `/morning-note` | Morning meeting note |
| `/catalysts` | Catalyst calendar |
| `/screen [criteria]` | Stock screen / investment ideas |
| `/sector [sector]` | Sector overview report |
| `/thesis [company]` | Investment thesis creation/update |

### Private Equity

| Command | Description |
|---------|-------------|
| `/source [criteria]` | Deal sourcing and founder outreach |
| `/screen-deal` | Screen an inbound CIM or teaser |
| `/dd-checklist [company]` | Due diligence checklist |
| `/dd-prep [company]` | Diligence meeting preparation |
| `/ic-memo [company]` | Investment committee memo |
| `/portfolio [company]` | Portfolio company performance review |
| `/returns [deal]` | IRR/MOIC sensitivity tables |
| `/unit-economics [company]` | Unit economics analysis |
| `/value-creation [company]` | Post-acquisition value creation plan |

### Wealth Management

| Command | Description |
|---------|-------------|
| `/client-review [client]` | Client meeting preparation |
| `/client-report [client]` | Client performance report |
| `/financial-plan [client]` | Financial plan creation/update |
| `/proposal [prospect]` | Investment proposal |
| `/rebalance [portfolio]` | Drift analysis and rebalancing trades |
| `/tlh [portfolio]` | Tax-loss harvesting opportunities |

### LSEG Fixed Income & Macro

| Command | Description |
|---------|-------------|
| `/analyze-bond-basis [RIC]` | Bond futures basis with CTD and implied repo |
| `/analyze-bond-rv [bond]` | Bond relative value vs curves and spreads |
| `/analyze-fx-carry [pair]` | FX carry trade evaluation |
| `/analyze-option-vol [underlying]` | Option vol surface and Greeks |
| `/analyze-swap-curve [currency]` | Swap curve with govt and inflation overlays |
| `/macro-rates` | Macro and rates dashboard |
| `/research-equity [ticker]` | LSEG equity research snapshot |
| `/review-fi-portfolio` | Fixed income portfolio review |

### S&P Global

| Command | Description |
|---------|-------------|
| `/tear-sheet [company]` | Company tearsheet |
| `/earnings-preview-sp [company]` | S&P Global earnings preview |
| `/funding-digest [scope]` | Capital markets funding digest |

### Utility

| Command | Description |
|---------|-------------|
| `/create-skill [name]` | Create a new custom skill |

## MCP Integrations (12)

Financial data providers configured as remote MCP servers:

| Provider | What it provides |
|----------|-----------------|
| Daloopa | Structured financial data extraction |
| Morningstar | Investment research and data |
| S&P Global | Capital IQ financial data and analytics |
| FactSet | Financial data and analytics |
| Moody's | Credit ratings and research |
| MT Newswires | Real-time financial news |
| Aiera | Earnings call analysis |
| LSEG | Financial analytics (two endpoints) |
| PitchBook | Private market data |
| Chronograph | Private equity analytics |
| Egnyte | Document management |

> MCP access may require a subscription or API key from the respective provider.

## Project Structure

```
financial-services-opencode/
├── .opencode/
│   ├── agent/           # 7 domain agents (TAB to switch between them)
│   ├── skill/           # 53 skill directories, each with SKILL.md
│   ├── command/         # 53 slash commands
│   └── plugins/         # OpenCode plugins (extensibility)
├── docs/
│   └── connectors.md    # LSEG connector documentation
├── opencode.json        # MCP server config + instructions
├── AGENTS.md            # Project rules, agent routing, skill inventory
├── LICENSE              # Apache 2.0
└── README.md            # This file
```

## Customization

- **Swap MCP providers** — Edit `opencode.json` to point at your data providers
- **Add firm context** — Edit agent prompts in `.opencode/agent/` to include your terminology
- **Bring your templates** — Use `/ppt-template` to teach OpenCode your branded layouts
- **Adjust workflows** — Modify skill instructions to match your team's analysis style
- **Create new skills** — Run `/create-skill` or add directories to `.opencode/skill/`
- **Create new agents** — Add markdown files to `.opencode/agent/` for new domains

## Attribution

This project is a derivative work of [anthropics/financial-services-plugins](https://github.com/anthropics/financial-services-plugins), copyright 2026 Anthropic, licensed under the Apache License 2.0. The S&P Global skills (tear-sheet, earnings-preview-beta, funding-digest) are copyright 2026 Kensho Technologies, LLC. The LSEG skills and commands are authored by LSEG. See [NOTICE](NOTICE) for full attribution details and a description of changes made.

## License

[Apache License 2.0](LICENSE)

## Disclaimer

These skills assist with financial workflows but do not provide financial or investing advice. Always verify conclusions with qualified financial professionals.
