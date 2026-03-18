# Website Audit Automation

Automated website health audits powered by [Claude Code](https://docs.anthropic.com/en/docs/claude-code) and [Firecrawl](https://firecrawl.dev). Crawls a site, analyzes SEO, architecture, performance, branding, and content strategy, then generates two deliverables: a comprehensive technical report and a client-facing summary.

## Architecture

Built on the **WAT (Workflows, Agents, Tools)** framework:

- **Tools** — Firecrawl MCP server (scrape, map, crawl, extract, search, browser automation)
- **Agents** — 7 focused Claude Code slash commands in `.claude/commands/`
- **Workflow** — `/audit` orchestrator chains all agents sequentially

### Data Flow

```
/audit → audit-config.json
           → /audit-crawl       → raw/*.md (homepage, sitemap, crawl data)
           → /audit-tech        → analysis/tech-stack.md
           → /audit-branding    → analysis/branding-profile.md
           → /audit-seo         → analysis/seo-audit.md
           → /audit-arch-perf-content → analysis/{architecture-ux,performance-technical,content-strategy}.md
           → /audit-report      → website-audit-report.md + audit-insights-summary.md
```

Each agent reads/writes files — no agent needs all data in memory at once.

## Setup

1. **Install Claude Code** — see [docs](https://docs.anthropic.com/en/docs/claude-code)
2. **Get a Firecrawl API key** — sign up at [firecrawl.dev](https://firecrawl.dev)
3. **Configure environment:**
   ```bash
   cp .env.example .env
   # Edit .env and add your FIRECRAWL_API_KEY
   ```
4. **Open the project in Claude Code** (CLI or VS Code extension)

## Usage

### Full Audit

```
/audit
```

Prompts for a URL, client name, and mode (`full` or `quick`), then runs all phases automatically. Output lands in `audits/[domain]/`.

### Individual Phases

Each phase can run standalone (reads from `audits/[domain]/`):

| Command | Purpose |
|---------|---------|
| `/audit-crawl [domain]` | Data collection: homepage, sitemap, crawl |
| `/audit-tech [domain]` | Technology stack detection |
| `/audit-branding [domain]` | Brand identity & visual consistency |
| `/audit-seo [domain]` | SEO audit (12 sub-categories) |
| `/audit-arch-perf-content [domain]` | Architecture + Performance + Content |
| `/audit-report [domain]` | Assemble final deliverables |

### Audit Modes

- **full** (default) — crawls up to 15 pages, full analysis across all dimensions
- **quick** — homepage scrape + site map only, lighter analysis

## Scoring

Five dimensions with weighted scoring:

| Dimension | Weight |
|-----------|--------|
| SEO | 30% |
| Architecture & UX | 20% |
| Performance & Technical | 20% |
| Branding & Design | 15% |
| Content Strategy | 15% |

## Output

```
audits/[domain]/
├── audit-config.json           # Run metadata
├── raw/                        # Crawl data (intermediate)
├── analysis/                   # Per-dimension analysis (intermediate)
├── website-audit-report.md     # Full technical report with issue registry
└── audit-insights-summary.md   # Client-facing summary with action items
```

## Reference

- [firecrawl-cheatsheet.md](firecrawl-cheatsheet.md) — Firecrawl tool reference
- [website-audit-prompt.md](website-audit-prompt.md) — Original monolithic prompt (archived)

## License

MIT
