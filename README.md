# Financial Services for OpenCode

Skills, commands, and MCP integrations that turn [OpenCode](https://opencode.ai) into a specialist for financial services — investment banking, equity research, private equity, wealth management, and financial analysis.

Migrated from [anthropics/financial-services-plugins](https://github.com/anthropics/financial-services-plugins) (originally built for Claude Cowork / Claude Code).

## Quick Start

```bash
# Clone the repo
git clone <your-repo-url>
cd financial-services-opencode

# Run OpenCode — skills and commands are discovered automatically
opencode
```

All 53 skills and 47 commands are available immediately. MCP data providers are configured in `opencode.json`.

## What's Included

### Skills (53)

Domain knowledge that OpenCode loads on-demand when relevant:

| Domain | Skills | Examples |
|--------|--------|---------|
| **Financial Analysis** | 9 | DCF models, comps, LBO, 3-statement models, deck QC |
| **Investment Banking** | 9 | CIM builder, pitch decks, buyer lists, merger models |
| **Equity Research** | 9 | Earnings analysis, initiating coverage, morning notes |
| **Private Equity** | 9 | Deal sourcing, IC memos, due diligence, returns analysis |
| **Wealth Management** | 6 | Client reviews, financial plans, portfolio rebalancing |
| **LSEG (Partner)** | 8 | Bond analysis, FX carry, macro rates, option vol |
| **S&P Global (Partner)** | 3 | Company tearsheets, earnings previews, funding digests |

### Commands (47)

Slash commands you invoke directly in the TUI:

```
/comps [company]                # Comparable company analysis
/dcf [company]                  # DCF valuation model
/lbo [company]                  # LBO model
/earnings [company] [quarter]   # Post-earnings update
/ic-memo [company]              # Investment committee memo
/source [criteria]              # Deal sourcing
/client-review [client]         # Client meeting prep
/analyze-bond-basis [RIC]       # Bond futures basis (LSEG)
```

Run `/` in the TUI to see all available commands.

### MCP Integrations (12)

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
│   ├── skills/           # 53 skill directories, each with SKILL.md
│   ├── commands/         # 47 command .md files
│   └── plugins/          # OpenCode plugins (extensibility)
├── docs/
│   └── connectors.md     # LSEG connector documentation
├── opencode.json         # MCP server config + instructions
├── AGENTS.md             # Project rules and skill inventory
├── LICENSE               # Apache 2.0
└── README.md             # This file
```

## Customization

- **Swap MCP providers** — Edit `opencode.json` to point at your data providers
- **Add firm context** — Edit skill files to include your terminology and processes
- **Bring your templates** — Use `/ppt-template` to teach OpenCode your branded layouts
- **Adjust workflows** — Modify skill instructions to match your team's analysis style
- **Create new skills** — Add directories to `.opencode/skills/` with a `SKILL.md`

## End-to-End Workflows

These skills enable complete workflows spanning research, analysis, modeling, and output:

- **Research to Report**: Pull data from MCP providers, analyze earnings, generate reports
- **Spreadsheet Analysis**: Build comps, DCF models, and LBO models as Excel workbooks
- **Financial Modeling**: Populate 3-statement models from SEC filings, stress-test scenarios
- **Deal Materials**: Draft CIMs, teasers, process letters, and pitch decks
- **Portfolio to Presentation**: Screen opportunities, run diligence, build IC memos

## Attribution

This project is a derivative work of [anthropics/financial-services-plugins](https://github.com/anthropics/financial-services-plugins), copyright 2026 Anthropic, licensed under the Apache License 2.0. The S&P Global skills (tear-sheet, earnings-preview-beta, funding-digest) are copyright 2026 Kensho Technologies, LLC. The LSEG skills and commands are authored by LSEG. See [NOTICE](NOTICE) for full attribution details and a description of changes made.

## License

[Apache License 2.0](LICENSE)

## Disclaimer

These skills assist with financial workflows but do not provide financial or investing advice. Always verify conclusions with qualified financial professionals.
