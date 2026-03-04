# Financial Services for OpenCode

This project provides specialized financial services capabilities for OpenCode, covering investment banking, equity research, private equity, wealth management, and financial analysis workflows.

## Architecture

The project uses **7 domain agents** to organize 53 skills and 53 commands across financial services domains. Press **Tab** to switch between agents, use `/commands` for specific tasks, or `@mention` an agent for open-ended work.

### How It Works

1. **Tab** — switch between the 7 domain agents, each with a focused system prompt and scoped skill permissions
2. **Slash commands** (`/dcf`, `/ic-memo`, `/analyze-bond-basis`, etc.) — route to the appropriate agent automatically
3. **`@mention`** an agent directly for open-ended tasks: `@equity-research what are the key catalysts for NVDA?`

### Agents

| Agent | Domain | Skills | Commands | Color |
|-------|--------|--------|----------|-------|
| `financial-analysis` | Core valuation & modeling | 9 | 8 | Blue |
| `investment-banking` | M&A advisory & deal execution | 10 | 9 | Dark Blue |
| `equity-research` | Sell-side research & ideas | 9 | 9 | Green |
| `private-equity` | PE deal lifecycle | 10 | 9 | Purple |
| `wealth-management` | Client advisory & portfolios | 6 | 6 | Teal |
| `lseg` | Fixed income, FX & macro (LSEG data) | 8 | 8 | Orange |
| `spglobal` | S&P Global / Kensho data | 3 | 3 | Red |

Each agent has scoped skill permissions — it can only load skills from its domain, keeping the context focused and preventing the LLM from choosing among 53 unrelated skills.

## Project Structure

```
.opencode/
├── agent/            # 7 domain agents (TAB to switch)
│   ├── financial-analysis.md
│   ├── investment-banking.md
│   ├── equity-research.md
│   ├── private-equity.md
│   ├── wealth-management.md
│   ├── lseg.md
│   └── spglobal.md
├── skill/            # 53 domain-specific skills (loaded on-demand via the skill tool)
├── command/          # 53 slash commands for financial workflows
└── plugins/          # OpenCode plugins (extensibility)
opencode.json         # MCP server configuration (12 financial data providers)
AGENTS.md             # This file - project rules and context
```

## Commands by Domain

### Core Financial Analysis (`financial-analysis`)

| Command | Description |
|---------|-------------|
| `/3-statements` | Fill out a 3-statement financial model template |
| `/comps` | Build a comparable company analysis with trading multiples |
| `/dcf` | Build a DCF valuation model with comps-informed terminal multiples |
| `/lbo` | Build an LBO model for a PE acquisition |
| `/competitive-analysis` | Create a competitive landscape analysis |
| `/check-deck` | QC a presentation deck for errors and consistency |
| `/debug-model` | Debug and audit a financial model for errors |
| `/ppt-template` | Create a reusable PPT template skill |

### Investment Banking (`investment-banking`)

| Command | Description |
|---------|-------------|
| `/buyer-list` | Build a buyer universe for a sell-side process |
| `/cim` | Draft a Confidential Information Memorandum |
| `/teaser` | Draft an anonymous one-page teaser |
| `/merger-model` | Build an accretion/dilution merger model |
| `/deal-tracker` | Track and review live deal pipeline |
| `/process-letter` | Draft a process letter or bid instructions |
| `/one-pager` | Create a one-page company strip profile |
| `/datapack` | Assemble a data pack for due diligence |
| `/pitch-deck` | Create a pitch book or client presentation |

### Equity Research (`equity-research`)

| Command | Description |
|---------|-------------|
| `/earnings` | Analyze quarterly earnings and create an update report |
| `/earnings-preview` | Build a pre-earnings preview with scenarios |
| `/initiate` | Create an initiating coverage report |
| `/model-update` | Update a financial model with new data |
| `/morning-note` | Draft a morning meeting note |
| `/catalysts` | View or update the catalyst calendar |
| `/screen` | Run a stock screen or generate investment ideas |
| `/sector` | Create a sector overview report |
| `/thesis` | Create or update an investment thesis |

### Private Equity (`private-equity`)

| Command | Description |
|---------|-------------|
| `/source` | Source deals — discover companies and draft outreach |
| `/screen-deal` | Screen an inbound deal (CIM or teaser) |
| `/dd-checklist` | Generate a due diligence checklist |
| `/dd-prep` | Prep for a diligence meeting or expert call |
| `/ic-memo` | Draft an investment committee memo |
| `/portfolio` | Review portfolio company performance |
| `/returns` | Build IRR/MOIC sensitivity tables |
| `/unit-economics` | Analyze unit economics (ARR cohorts, LTV/CAC) |
| `/value-creation` | Build a post-acquisition value creation plan |

### Wealth Management (`wealth-management`)

| Command | Description |
|---------|-------------|
| `/client-review` | Prep for a client review meeting |
| `/client-report` | Generate a client performance report |
| `/financial-plan` | Build or update a financial plan |
| `/proposal` | Create an investment proposal |
| `/rebalance` | Analyze drift and generate rebalancing trades |
| `/tlh` | Identify tax-loss harvesting opportunities |

### LSEG Fixed Income & Macro (`lseg`)

| Command | Description |
|---------|-------------|
| `/analyze-bond-basis` | Bond futures basis with CTD and implied repo |
| `/analyze-bond-rv` | Bond relative value vs yield curves and credit spreads |
| `/analyze-fx-carry` | FX carry trade evaluation |
| `/analyze-option-vol` | Option volatility surface and Greeks analysis |
| `/analyze-swap-curve` | Swap curve with government and inflation overlays |
| `/macro-rates` | Macro and rates dashboard |
| `/research-equity` | LSEG equity research snapshot |
| `/review-fi-portfolio` | Fixed income portfolio review |

### S&P Global (`spglobal`)

| Command | Description |
|---------|-------------|
| `/tear-sheet` | Company tearsheet with key financials and market data |
| `/earnings-preview-sp` | S&P Global earnings preview |
| `/funding-digest` | Capital markets funding digest |

### Utility (runs directly, no agent)

| Command | Description |
|---------|-------------|
| `/create-skill` | Create a new custom skill for this project |

## MCP Data Providers

The following financial data providers are configured as MCP servers in `opencode.json`. Access may require subscriptions or API keys from the respective providers.

| Provider | Description | Primary Agents |
|----------|-------------|----------------|
| Daloopa | Structured financial data extraction | financial-analysis, investment-banking |
| Morningstar | Investment research and data | financial-analysis, equity-research, wealth-management |
| S&P Global | Capital IQ financial data and analytics | spglobal, financial-analysis |
| FactSet | Financial data and analytics | financial-analysis, equity-research, wealth-management |
| Moody's | Credit ratings and research | financial-analysis |
| MT Newswires | Real-time financial news | equity-research |
| Aiera | Earnings call analysis | equity-research |
| LSEG | Financial analytics (two endpoints) | lseg |
| PitchBook | Private market data | investment-banking, private-equity |
| Chronograph | Private equity analytics | private-equity |
| Egnyte | Document management | investment-banking |

## Development Workflow

1. Edit markdown files directly in `.opencode/agent/`, `.opencode/skill/`, and `.opencode/command/` — changes take effect immediately
2. Test commands with `/command-name` syntax in the TUI
3. Test agents by pressing Tab to switch to them, or with `@agent-name` mentions
4. Skills are discovered and loaded on-demand when their trigger conditions match
5. Each agent only sees skills from its domain via `permission.skill` settings
6. MCP server configuration is in `opencode.json`
