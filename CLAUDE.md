# Website Audit Project

This project is for scraping, extracting, screenshotting, crawling, and mapping websites. All web tasks use the **Firecrawl MCP server**.

See `firecrawl-cheatsheet.md` for full tool reference, parameters, and examples.

## Tools at a Glance

| Tool | When to Use |
|------|-------------|
| `firecrawl_scrape` | Single page — default starting point for any task |
| `firecrawl_map` | Discover URLs on a site before scraping or crawling |
| `firecrawl_crawl` | Extract content from many pages (async, poll for status) |
| `firecrawl_search` | Find information when you don't know which site has it |
| `firecrawl_extract` | Pull structured data from multiple URLs with a schema |
| `firecrawl_agent` | Complex research across the web (async, poll for status) |
| `firecrawl_browser_*` | Browser automation for JS-heavy sites and SPAs |

## Guidelines

- **Format selection:** Use `formats: ["json"]` with a schema when extracting specific data points. Only use `formats: ["markdown"]` when the user needs full page content.
- **Single pages first:** Default to `firecrawl_scrape`. Only escalate to crawl/agent when needed.
- **Map before crawl:** Run `firecrawl_map` to understand site structure before starting a crawl.
- **Keep crawls small:** Set `limit` and `maxDiscoveryDepth` conservatively to avoid token overflow.
- **SPA escalation path:** `scrape` with `waitFor: 5000-10000` → `map` with `search` → `browser tools`.
- **Large results:** When scrape output exceeds context limits, save it to a file in the project directory and summarize for the user.
- **Branding extraction:** Use `formats: ["branding"]` to pull colors, fonts, typography, and UI components from a site.

## Audit Automation (WAT Framework)

The NexusPoint Website Audit uses the **WAT (Workflows, Agents, Tools)** architecture:

- **Tools:** Firecrawl MCP server (12 tools)
- **Agents:** 6 focused slash commands in `.claude/commands/`
- **Workflow:** `/audit` orchestrator chains all agents sequentially

### Entry Point

Run `/audit` to start a full website audit. It asks for the URL, client name, and mode, then runs all phases automatically.

### Available Commands

| Command | Purpose | Can Run Standalone? |
|---------|---------|-------------------|
| `/audit` | Full workflow orchestrator | Yes (entry point) |
| `/audit-crawl [domain]` | Data collection: homepage, sitemap, crawl | Yes |
| `/audit-tech [domain]` | Technology stack detection | Yes |
| `/audit-branding [domain]` | Brand identity & visual consistency | Yes |
| `/audit-seo [domain]` | SEO audit (12 sub-categories) | Yes |
| `/audit-arch-perf-content [domain]` | Architecture + Performance + Content | Yes |
| `/audit-report [domain]` | Assemble final deliverables | Yes |

Standalone commands read from `audits/[domain]/` — useful for re-running a single phase without re-crawling.

### Data Flow

```
/audit → audit-config.json
           → /audit-crawl → raw/*.md
           → /audit-tech → analysis/tech-stack.md
           → /audit-branding → analysis/branding-profile.md
           → /audit-seo → analysis/seo-audit.md
           → /audit-arch-perf-content → analysis/*.md (3 files)
           → /audit-report → website-audit-report.md + audit-insights-summary.md
```

### Output Structure

```
audits/[domain]/
├── audit-config.json          # Run metadata
├── raw/                       # Crawl outputs (intermediate)
│   ├── homepage-scrape.md
│   ├── sitemap-data.md
│   ├── site-map-urls.md
│   └── crawl-results.md       # Full mode only
├── analysis/                  # Agent analysis (intermediate)
│   ├── tech-stack.md
│   ├── branding-profile.md
│   ├── seo-audit.md
│   ├── architecture-ux.md
│   ├── performance-technical.md
│   └── content-strategy.md
├── website-audit-report.md    # Final: comprehensive technical report
└── audit-insights-summary.md  # Final: client-facing summary
```

### Score Weights

SEO 30% | Architecture 20% | Performance 20% | Branding 15% | Content 15%

### Audit Modes

- **full** (default): All steps including multi-page crawl (15 pages)
- **quick**: Homepage scrape + map only — faster, lighter analysis

### Reference

The original monolithic prompt is archived in `website-audit-prompt.md` for reference (scoring criteria, report templates).

## Environment

- **API key:** `.env` (contains `FIRECRAWL_API_KEY`)
- **MCP config:** `.mcp.json` (Firecrawl server via `npx -y firecrawl-mcp`)
