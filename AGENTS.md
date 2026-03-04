# Financial Services for OpenCode

This project provides specialized financial services capabilities for OpenCode, covering investment banking, equity research, private equity, wealth management, and financial analysis workflows.

## Project Structure

```
.opencode/
├── skills/           # 53 domain-specific skills (loaded on-demand via the skill tool)
├── commands/         # 47 slash commands for financial workflows
└── plugins/          # OpenCode plugins (extensibility)
opencode.json         # MCP server configuration (12 financial data providers)
AGENTS.md             # This file - project rules and context
```

## Skills Overview

Skills are organized by financial services domain. OpenCode discovers them automatically and loads them on-demand when relevant.

### Core Financial Analysis
- `dcf-model` - Discounted cash flow valuation models
- `comps-analysis` - Comparable company analysis with trading multiples
- `lbo-model` - Leveraged buyout models
- `3-statements` - Three-statement financial models
- `competitive-analysis` - Competitive landscape analysis
- `check-deck` - Presentation quality control
- `check-model` - Financial model validation
- `ppt-template-creator` - PowerPoint template creation
- `skill-creator` - Create new skills

### Investment Banking
- `buyer-list` - Strategic and financial buyer identification
- `cim-builder` - Confidential Information Memorandum drafting
- `datapack-builder` - Data pack assembly
- `deal-tracker` - Deal pipeline tracking
- `merger-model` - Merger and accretion/dilution models
- `pitch-deck` - Pitch book creation
- `process-letter` - Process letter drafting
- `strip-profile` - Strip profile creation
- `teaser` - Investment teaser documents

### Equity Research
- `earnings-analysis` - Post-earnings analysis and reports
- `earnings-preview` - Pre-earnings preview reports
- `initiating-coverage` - Initiating coverage reports
- `model-update` - Financial model updates
- `morning-note` - Morning research notes
- `catalyst-calendar` - Catalyst tracking
- `idea-generation` - Investment idea screening
- `sector-overview` - Sector analysis
- `thesis-tracker` - Investment thesis tracking

### Private Equity
- `deal-sourcing` - Deal origination and sourcing
- `deal-screening` - Opportunity evaluation
- `dd-checklist` - Due diligence checklists
- `dd-meeting-prep` - Due diligence meeting preparation
- `ic-memo` - Investment committee memos
- `portfolio-monitoring` - Portfolio company KPI tracking
- `returns-analysis` - Returns and IRR analysis
- `unit-economics` - Unit economics analysis
- `value-creation-plan` - Value creation planning

### Wealth Management
- `client-review` - Client meeting preparation
- `client-report` - Client reporting
- `financial-plan` - Financial planning
- `investment-proposal` - Investment proposals
- `portfolio-rebalance` - Portfolio rebalancing
- `tax-loss-harvesting` - Tax-loss harvesting opportunities

### LSEG (Partner)
- `bond-futures-basis` - Bond futures basis analysis
- `bond-relative-value` - Bond relative value
- `equity-research` - LSEG equity research
- `fixed-income-portfolio` - Fixed income portfolio review
- `fx-carry-trade` - FX carry trade evaluation
- `macro-rates-monitor` - Macro rates dashboard
- `option-vol-analysis` - Option volatility analysis
- `swap-curve-strategy` - Swap curve strategy

### S&P Global (Partner)
- `tear-sheet` - Company tearsheets
- `earnings-preview-beta` - S&P earnings previews
- `funding-digest` - Funding digest reports

## MCP Data Providers

The following financial data providers are configured as MCP servers in `opencode.json`. Access may require subscriptions or API keys from the respective providers.

| Provider | Description |
|----------|-------------|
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

## Commands

Slash commands are available in the TUI. Run them by typing `/` followed by the command name. Most commands accept arguments (e.g., `/comps AAPL`, `/dcf MSFT`, `/ic-memo Project Alpha`).

## Development Workflow

1. Edit markdown files directly in `.opencode/skills/` and `.opencode/commands/` - changes take effect immediately
2. Test commands with `/command-name` syntax in the TUI
3. Skills are discovered and loaded on-demand when their trigger conditions match
4. MCP server configuration is in `opencode.json`
