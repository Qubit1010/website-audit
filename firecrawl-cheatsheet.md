# Firecrawl MCP Server - Cheat Sheet

Quick reference for all Firecrawl tools available via MCP.

---

## Tool Decision Tree

```
What do you need?
│
├─ Content from a KNOWN URL ─────────────► firecrawl_scrape
│   ├─ Full page content? ──► formats: ["markdown"], onlyMainContent: true
│   ├─ Specific data points? ► formats: ["json"] + jsonOptions with schema
│   ├─ Brand identity? ──────► formats: ["branding"]
│   └─ Screenshot? ─────────► formats: ["screenshot"]
│
├─ Find WHICH URLs exist on a site ──────► firecrawl_map
│   └─ Looking for a specific page? ─────► add search parameter
│
├─ Content from MANY pages on a site ────► firecrawl_crawl
│   └─ Check progress ──────────────────► firecrawl_check_crawl_status
│
├─ Structured data from multiple URLs ───► firecrawl_extract
│
├─ Open-ended web SEARCH ────────────────► firecrawl_search
│
├─ Complex multi-site RESEARCH ──────────► firecrawl_agent
│   └─ Check progress ──────────────────► firecrawl_agent_status
│
└─ Browser automation / JS-heavy sites ──► firecrawl_browser_create
    ├─ Run commands ─────────────────────► firecrawl_browser_execute
    ├─ List sessions ────────────────────► firecrawl_browser_list
    └─ Clean up ─────────────────────────► firecrawl_browser_delete
```

---

## 1. firecrawl_scrape

**Purpose:** Scrape content from a single URL. The fastest and most reliable tool — default to this for any single-page scraping.

### Formats

| Format | Use Case |
|--------|----------|
| `markdown` | Full page content, articles, blog posts |
| `json` | Specific data points, structured extraction |
| `html` | Raw parsed HTML |
| `rawHtml` | Unprocessed HTML |
| `screenshot` | Visual capture of the page |
| `links` | All links on the page |
| `summary` | AI-generated summary |
| `changeTracking` | Track changes over time |
| `branding` | Brand identity (colors, fonts, typography, spacing, UI components) |

### Examples

**Full page markdown:**
```json
{
  "url": "https://example.com/article",
  "formats": ["markdown"],
  "onlyMainContent": true
}
```

**Extract structured data (JSON):**
```json
{
  "url": "https://example.com/pricing",
  "formats": ["json"],
  "jsonOptions": {
    "prompt": "Extract all pricing tiers with names, prices, and features",
    "schema": {
      "type": "object",
      "properties": {
        "tiers": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "name": { "type": "string" },
              "price": { "type": "string" },
              "features": { "type": "array", "items": { "type": "string" } }
            }
          }
        }
      }
    }
  }
}
```

**Brand identity extraction:**
```json
{
  "url": "https://example.com",
  "formats": ["branding"]
}
```

**Screenshot with custom viewport:**
```json
{
  "url": "https://example.com",
  "formats": ["screenshot"],
  "screenshotOptions": {
    "fullPage": true,
    "quality": 90,
    "viewport": { "width": 1920, "height": 1080 }
  }
}
```

### Key Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `url` | string | **(required)** URL to scrape |
| `formats` | array | Output formats (see table above) |
| `onlyMainContent` | bool | Strip nav/footer/sidebar, keep main content |
| `includeTags` | array | Only include these HTML tags |
| `excludeTags` | array | Exclude these HTML tags |
| `waitFor` | number | Wait ms for JS to render (use 5000-10000 for SPAs) |
| `mobile` | bool | Emulate mobile device |
| `maxAge` | number | Use cached data if available (500% faster) |
| `proxy` | string | `"basic"`, `"stealth"`, `"enhanced"`, `"auto"` |
| `actions` | array | Browser actions to perform before scraping |
| `removeBase64Images` | bool | Strip base64 images from output |
| `parsers` | array | Special parsers, e.g. `["pdf"]` |
| `location` | object | `{ "country": "us", "languages": ["en"] }` |

### Actions (browser interactions before scraping)

```json
"actions": [
  { "type": "wait", "milliseconds": 3000 },
  { "type": "click", "selector": "#load-more" },
  { "type": "scroll", "direction": "down" },
  { "type": "write", "selector": "#search", "text": "query" },
  { "type": "press", "key": "Enter" },
  { "type": "screenshot", "fullPage": true },
  { "type": "executeJavascript", "script": "window.scrollTo(0, 999)" }
]
```

### Troubleshooting JS-rendered pages (SPAs)

1. Add `waitFor: 5000` to `waitFor: 10000`
2. Try a different URL (remove hash fragments)
3. Use `firecrawl_map` with `search` to find the right page
4. Last resort: use `firecrawl_agent`

---

## 2. firecrawl_map

**Purpose:** Discover all indexed URLs on a website. Use this before scraping to find the right pages.

### Examples

**Discover all URLs:**
```json
{
  "url": "https://example.com"
}
```

**Search for specific pages:**
```json
{
  "url": "https://docs.example.com",
  "search": "webhook events"
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `url` | string | **(required)** Website URL to map |
| `search` | string | Filter URLs by relevance to this query |
| `limit` | number | Max URLs to return |
| `includeSubdomains` | bool | Include subdomains |
| `ignoreQueryParameters` | bool | Deduplicate URLs ignoring query params |
| `sitemap` | string | `"include"`, `"skip"`, or `"only"` |

---

## 3. firecrawl_crawl

**Purpose:** Crawl a website and extract content from multiple pages. Returns a job ID — poll with `firecrawl_check_crawl_status`.

> **Warning:** Responses can be very large. Keep `limit` and `maxDiscoveryDepth` low.

### Example

```json
{
  "url": "https://example.com/blog",
  "maxDiscoveryDepth": 2,
  "limit": 10,
  "deduplicateSimilarURLs": true,
  "scrapeOptions": {
    "formats": ["markdown"],
    "onlyMainContent": true
  }
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `url` | string | **(required)** Starting URL |
| `limit` | number | Max pages to crawl |
| `maxDiscoveryDepth` | number | How many link levels deep to go |
| `maxConcurrency` | number | Parallel crawl threads |
| `allowExternalLinks` | bool | Follow links to other domains |
| `allowSubdomains` | bool | Follow links to subdomains |
| `includePaths` | array | Only crawl URLs matching these patterns |
| `excludePaths` | array | Skip URLs matching these patterns |
| `deduplicateSimilarURLs` | bool | Remove near-duplicate URLs |
| `delay` | number | Delay between requests (ms) |
| `sitemap` | string | `"include"`, `"skip"`, or `"only"` |
| `scrapeOptions` | object | Same options as `firecrawl_scrape` |

### Check crawl status

```json
// firecrawl_check_crawl_status
{ "id": "crawl-job-id-here" }
```

---

## 4. firecrawl_search

**Purpose:** Search the web and optionally scrape results. Best when you don't know which site has the info.

### Examples

**Simple search:**
```json
{
  "query": "best React state management 2024",
  "limit": 5
}
```

**Search with scraping:**
```json
{
  "query": "Next.js middleware documentation",
  "limit": 3,
  "scrapeOptions": {
    "formats": ["markdown"],
    "onlyMainContent": true
  }
}
```

**Filtered search with sources:**
```json
{
  "query": "site:github.com firecrawl examples",
  "limit": 5,
  "sources": [
    { "type": "web" },
    { "type": "news" }
  ]
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | string | **(required)** Search query (supports operators) |
| `limit` | number | Max results |
| `sources` | array | `"web"`, `"images"`, `"news"` |
| `scrapeOptions` | object | Scrape each result (keep limit low, ≤5) |
| `location` | string | Location context |
| `tbs` | string | Time-based search filter |

### Search Operators

| Operator | Example | Description |
|----------|---------|-------------|
| `""` | `"exact phrase"` | Exact match |
| `-` | `-keyword` | Exclude term |
| `site:` | `site:example.com` | Restrict to domain |
| `inurl:` | `inurl:api` | URL must contain |
| `intitle:` | `intitle:guide` | Title must contain |
| `related:` | `related:example.com` | Similar sites |

---

## 5. firecrawl_extract

**Purpose:** Extract structured data from multiple URLs using LLM. Best for pulling specific fields from several pages at once.

### Example

```json
{
  "urls": [
    "https://example.com/product/1",
    "https://example.com/product/2"
  ],
  "prompt": "Extract the product name, price, and description",
  "schema": {
    "type": "object",
    "properties": {
      "name": { "type": "string" },
      "price": { "type": "number" },
      "description": { "type": "string" }
    },
    "required": ["name", "price"]
  }
}
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `urls` | array | **(required)** URLs to extract from |
| `prompt` | string | What to extract |
| `schema` | object | JSON schema for structured output |
| `allowExternalLinks` | bool | Follow external links |
| `enableWebSearch` | bool | Use web search for context |
| `includeSubdomains` | bool | Include subdomains |

---

## 6. firecrawl_agent

**Purpose:** Autonomous research agent that browses the web, follows links, and gathers data. Runs **async** — returns a job ID, poll with `firecrawl_agent_status`.

> **Async workflow:** Start agent → poll every 15-30 seconds → wait 2-5 minutes for complex tasks.

### Examples

**Open research:**
```json
{
  "prompt": "Find the top 5 competitors to Notion and their pricing"
}
```

**Focused research with URLs:**
```json
{
  "urls": ["https://docs.example.com", "https://example.com/pricing"],
  "prompt": "Compare features and pricing across these pages"
}
```

**Structured output:**
```json
{
  "prompt": "Find all Y Combinator companies in the AI space from W24 batch",
  "schema": {
    "type": "object",
    "properties": {
      "companies": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "name": { "type": "string" },
            "description": { "type": "string" },
            "url": { "type": "string" }
          }
        }
      }
    }
  }
}
```

### Check agent status

```json
// firecrawl_agent_status
{ "id": "agent-job-id-here" }
// Statuses: "processing" | "completed" | "failed"
```

---

## 7. Browser Tools

For multi-step browser automation and JS-heavy sites that resist normal scraping.

### Workflow

**1. Create session:**
```json
// firecrawl_browser_create
{
  "ttl": 300,
  "profile": { "name": "my-session", "saveChanges": true }
}
// Returns: sessionId, CDP URL, live view URL
```

**2. Execute commands (bash with agent-browser):**
```json
// firecrawl_browser_execute
{
  "sessionId": "session-id",
  "code": "agent-browser open https://example.com",
  "language": "bash"
}
```

**3. Execute with Python (Playwright):**
```json
{
  "sessionId": "session-id",
  "code": "await page.goto('https://example.com')\ntitle = await page.title()\nprint(title)",
  "language": "python"
}
```

**4. Clean up:**
```json
// firecrawl_browser_delete
{ "sessionId": "session-id" }
```

### agent-browser Commands

| Command | Description |
|---------|-------------|
| `open <url>` | Navigate to URL |
| `snapshot` | Get accessibility tree with clickable refs |
| `snapshot -i -c` | Interactive elements only, compact |
| `click @e5` | Click element by ref |
| `type @e3 "text"` | Type into element |
| `fill @e3 "text"` | Clear and fill element |
| `get text @e1` | Get text content |
| `get title` | Get page title |
| `get url` | Get current URL |
| `screenshot [path]` | Take screenshot |
| `scroll down` | Scroll page |
| `wait 2000` | Wait (ms) |

### Other browser tools

- **`firecrawl_browser_list`** — List sessions (`{ "status": "active" }`)
- **`firecrawl_browser_delete`** — Destroy a session

---

## Common Workflows

### Audit a website's structure
1. `firecrawl_map` → get all URLs
2. `firecrawl_scrape` → grab key pages as markdown

### Extract specific data from multiple pages
1. `firecrawl_map` → find relevant URLs
2. `firecrawl_extract` → pull structured data with a schema

### Research a topic across the web
1. `firecrawl_search` → find relevant pages
2. `firecrawl_scrape` → deep-dive into the best results

### Handle a stubborn SPA
1. `firecrawl_scrape` with `waitFor: 10000` → try first
2. `firecrawl_map` with `search` → find the right URL
3. `firecrawl_browser_create` + `firecrawl_browser_execute` → full browser automation

### Clone a site's design
1. `firecrawl_scrape` with `formats: ["branding"]` → extract brand identity
2. `firecrawl_scrape` with `formats: ["screenshot"]` → visual reference
3. `firecrawl_map` → discover all pages for full coverage
