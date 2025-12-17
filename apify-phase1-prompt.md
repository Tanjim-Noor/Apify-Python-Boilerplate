# PHASE 1: APIFY DOCUMENTATION SCRAPING PROMPT FOR APIFY MCP

## OBJECTIVE

Extract and structure official Apify documentation into a normalized, LLM-consumable knowledge base. This phase focuses ONLY on documentation collection, not code generation or boilerplate creation.

---

## INSTRUCTIONS FOR APIFY MCP

### PREREQUISITES

- Use **Apify MCP** exclusively for all web scraping operations
- Authenticate with your Apify API token
- Target only **official, canonical documentation URLs** (listed in Section 4)
- Prevent hallucinations by adhering strictly to documented sources

---

## SECTION 1: CRAWL SCOPE & DEPTH

### URL Categories to Scrape

Scrape the following canonical documentation root URLs and traverse up to **3 levels deep** within each domain:

**A. Python SDK**
- https://docs.apify.com/sdk/python/
- https://docs.apify.com/sdk/python/reference/

**B. Platform Documentation**
- https://docs.apify.com/platform/actors/
- https://docs.apify.com/platform/storage/
- https://docs.apify.com/platform/proxy/
- https://docs.apify.com/platform/integrations/webhooks/
- https://docs.apify.com/platform/integrations/mcp/
- https://docs.apify.com/platform/schedules/

**C. Apify API**
- https://docs.apify.com/api/v2/

**D. Crawlee (Scraping Engine)**
- https://crawlee.dev/python/docs/
- https://crawlee.dev/python/docs/api/

**E. Academy**
- https://docs.apify.com/academy/anti-scraping/
- https://docs.apify.com/academy/scraping-the-web/ethics-and-legality/
- https://docs.apify.com/academy/getting-started/
- https://docs.apify.com/academy/api/

**F. CLI Documentation**
- https://docs.apify.com/cli/

### Link Traversal Rules

- Follow internal links within each domain (e.g., docs.apify.com → docs.apify.com)
- Do NOT follow external links (GitHub, YouTube, blogs, Stack Overflow, Medium)
- Do NOT traverse into non-documentation pages (console.apify.com, apify.com marketing pages)
- Maximum depth: 3 levels from root URL
- Respect robots.txt and rate limiting (max 5 concurrent requests)

---

## SECTION 2: CONTENT EXTRACTION RULES

### What to Extract

For each documentation page, extract and structure the following:

#### A. Page Metadata
- **Source URL** (canonical, full URL)
- **Page Title** (H1 or document title)
- **Last Updated** (if available in page metadata)
- **Breadcrumb Path** (if present: e.g., "Platform > Actors > Development")

#### B. Main Content
- **Headings Hierarchy** (H1, H2, H3, H4 with text)
- **Body Text** (all paragraphs, preserve structure)
- **Code Blocks** (extract with language identifier, e.g., `python`, `javascript`, `bash`)
  - Include full code content, not summaries
  - Preserve indentation and syntax
- **Tables** (convert to Markdown format)
- **Lists** (ordered and unordered, maintain nesting)
- **Inline Code** (backtick-quoted terms like `Actor.exit()`)
- **Links** (internal links only: `https://docs.apify.com/path`, exclude external URLs)
- **Images/Diagrams** (extract alt text; note image filename/URL for reference)
- **Callouts/Admonitions** (blockquotes, warnings, tips, notes)
- **Examples** (user input/output demonstrations)

#### C. Structured Data
- **API Endpoints** (if applicable: HTTP method, path, parameters)
- **Python/JavaScript Class Definitions** (class names, method signatures, parameters)
- **JSON Schema Examples** (full schema objects, not abbreviated)
- **Configuration Objects** (all configuration properties and defaults)

### What to EXCLUDE

- Navigation elements (sidebars, header menus, footers)
- Search boxes, comment sections
- "Related Articles" or "See Also" links
- Advertisement or sponsor content
- Social media sharing buttons
- Cookie banners or disclaimers

---

## SECTION 3: OUTPUT FORMAT & NORMALIZATION

### Markdown Structure

Structure all extracted content as **single Markdown file per page** with the following format:

```markdown
# [PAGE TITLE]

**Source:** [CANONICAL_URL]
**Last Updated:** [DATE if available, else "Unknown"]
**Breadcrumb:** [Path > Hierarchy > Here]

---

## Table of Contents
- [Section 1](#section-1-title)
- [Section 2](#section-2-title)
- [Code Examples](#code-examples)

---

## [HEADING 1]

[Paragraph text...]

### [HEADING 2]

[Paragraph text...]

#### [HEADING 3]

[Paragraph text...]

### Code Examples

\`\`\`python
# Python example code
from apify import Actor
async def main():
    async with Actor:
        pass
\`\`\`

### Configuration Reference

| Property | Type | Description | Default |
|----------|------|-------------|---------|
| property_name | string | Description | "value" |

---

## Related Documentation

- [Link Title](https://docs.apify.com/path)
- [Link Title](https://docs.apify.com/path)
```

### JSON Structure (for programmatic storage)

```json
{
  "page_metadata": {
    "url": "https://docs.apify.com/sdk/python/",
    "title": "Apify SDK for Python",
    "last_updated": "2025-12-17",
    "breadcrumb": ["Documentation", "SDK", "Python"]
  },
  "content": {
    "headings": [
      { "level": 1, "text": "Apify SDK for Python" },
      { "level": 2, "text": "Installation" }
    ],
    "sections": [
      {
        "heading": "Installation",
        "paragraphs": ["...", "..."],
        "code_blocks": [
          {
            "language": "bash",
            "content": "pip install apify"
          }
        ],
        "lists": [
          {
            "type": "ordered",
            "items": ["Step 1", "Step 2"]
          }
        ]
      }
    ]
  },
  "outbound_links": [
    {
      "text": "Link text",
      "url": "https://docs.apify.com/path"
    }
  ]
}
```

---

## SECTION 4: OFFICIAL DOCUMENTATION URLS (CANONICAL)

### Core Documentation Roots

**Python SDK**
- https://docs.apify.com/sdk/python/
- https://docs.apify.com/sdk/python/reference/
- https://docs.apify.com/sdk/python/docs/concepts/
- https://docs.apify.com/sdk/python/docs/guides/

**Platform**
- https://docs.apify.com/platform/actors/
- https://docs.apify.com/platform/storage/
- https://docs.apify.com/platform/proxy/
- https://docs.apify.com/platform/integrations/webhooks/
- https://docs.apify.com/platform/integrations/mcp/
- https://docs.apify.com/platform/schedules/

**API**
- https://docs.apify.com/api/v2/

**Crawlee**
- https://crawlee.dev/python/docs/
- https://crawlee.dev/python/docs/api/
- https://crawlee.dev/js/docs/

**Academy**
- https://docs.apify.com/academy/

**CLI**
- https://docs.apify.com/cli/

---

## SECTION 5: SOURCE ATTRIBUTION REQUIREMENTS

### Every claim must include source attribution:

**For direct quotes:**
- Use standard Markdown blockquote: `> "Quote text"`
- Append `[Source: URL]` immediately after

**For paraphrased content:**
- Append `[Reference: URL]` at end of section

**For code examples:**
- Include comment: `# Source: https://docs.apify.com/path`

**For tables/schemas:**
- Include: `_Source: https://docs.apify.com/path_`

### Example:

```markdown
## Input Schema

> "The input schema file defines the schema and description of the input object accepted by the Actor."
[Source: https://docs.apify.com/platform/actors/development/actor-definition/input-schema/specification/v1]

To create an input schema, add the `input` field to `.actor/actor.json`:

\`\`\`json
{
  "input": "./input_schema.json"
}
\`\`\`
[Reference: https://docs.apify.com/platform/actors/development/actor-definition/input-schema/specification/v1]
```

---

## SECTION 6: QUALITY ASSURANCE

### Validation Checklist

- [ ] All extracted content is from official `docs.apify.com`, `crawlee.dev`, or `whitepaper.actor` domains
- [ ] No external links (GitHub READMEs, blogs, YouTube, StackOverflow) included in main content
- [ ] Code blocks include language identifiers and full code (not truncated)
- [ ] All tables are valid Markdown with pipe delimiters
- [ ] Every claim has source attribution URL
- [ ] Page metadata (title, URL, breadcrumb) is present for every page
- [ ] Headings hierarchy is preserved (no H1 > H3 jumps)
- [ ] All internal links point to official documentation URLs
- [ ] No hallucinated or synthesized content
- [ ] No boilerplate code generation
- [ ] No architecture or system design recommendations

---

## SECTION 7: FORBIDDEN ACTIONS

**DO NOT:**
- Generate code, boilerplate, or templates
- Summarize loosely; preserve exact documentation language
- Add personal commentary or opinions
- Design architectures or workflows
- Invent missing documentation
- Include external blog posts, tutorials, or unofficial sources
- Create new examples not in official documentation
- Recommend best practices beyond documented content
- Write or suggest implementation patterns
- Add explanatory narrative beyond what's documented

---

## SECTION 8: OUTPUT DELIVERABLES

### Expected Output Structure

```
apify_documentation/
├── metadata.json                          # Scraping metadata (timestamp, URL count, page count)
├── sitemap.json                          # All scraped URLs with hierarchy
├── SDK_Python/
│   ├── index.md
│   ├── actor-lifecycle.md
│   ├── storage-guide.md
│   ├── api-reference.md
│   └── examples.md
├── Platform_Actors/
│   ├── overview.md
│   ├── development-guide.md
│   ├── input-schema.md
│   ├── deployment.md
│   ├── publishing.md
│   └── monetization.md
├── Platform_Storage/
│   ├── dataset.md
│   ├── key-value-store.md
│   └── request-queue.md
├── Apify_API/
│   ├── overview.md
│   ├── authentication.md
│   ├── run-actor.md
│   └── actors-reference.md
├── Crawlee/
│   ├── overview.md
│   ├── quick-start.md
│   ├── playwright-crawler.md
│   ├── beautifulsoup-crawler.md
│   ├── session-management.md
│   └── autoscaling.md
├── Proxy_AntiBlocking/
│   ├── proxy-overview.md
│   ├── anti-scraping-protections.md
│   └── best-practices.md
├── Webhooks_Automation/
│   ├── webhooks.md
│   ├── webhook-events.md
│   └── scheduling.md
├── MCP/
│   └── mcp-server.md
├── CLI/
│   └── cli-reference.md
└── Academy/
    ├── ethics-and-legality.md
    ├── anti-scraping-guide.md
    └── api-integration.md
```

### Metadata File (metadata.json)

```json
{
  "scrape_timestamp": "2025-12-17T21:30:00Z",
  "phase": "Phase 1 - Documentation Collection",
  "total_urls_scraped": 245,
  "total_pages": 245,
  "domains_covered": [
    "docs.apify.com",
    "crawlee.dev",
    "whitepaper.actor"
  ],
  "scraping_tool": "Apify MCP",
  "max_depth": 3,
  "documentation_categories": 11,
  "status": "complete",
  "notes": "Official documentation only. No external sources included."
}
```

---

## SECTION 9: SUCCESS CRITERIA

Phase 1 is complete when:

1. ✅ All official documentation URLs (Section 4) are scraped to depth 3
2. ✅ Content is normalized to Markdown format with JSON backup
3. ✅ Every page includes source attribution URLs
4. ✅ No external sources (GitHub, blogs, videos) in core content
5. ✅ No code generation or boilerplate created
6. ✅ All code examples include language identifiers and full content
7. ✅ All tables are valid Markdown
8. ✅ Metadata file includes scrape statistics
9. ✅ Documentation is organized by category (SDK, Platform, API, Crawlee, etc.)
10. ✅ Zero hallucinated or synthesized content

---

## SECTION 10: NEXT PHASE REQUIREMENTS

**Phase 1 Output becomes Phase 2 Input:**

Phase 2 (not yet executed) will:
- Analyze this documentation collection
- Generate embeddings for semantic search
- Create a structured knowledge graph
- Prepare for LLM fine-tuning

**Phase 2 WILL NOT:**
- Generate code or templates
- Create architecture designs
- Make recommendations beyond documentation

---

## COPY-PASTE READY

This prompt is self-contained and can be:
- Passed directly to an LLM
- Used with Apify MCP client
- Embedded in automation workflows
- Stored as reference documentation

---

**Document Version:** 1.0
**Created:** 2025-12-17
**Status:** Ready for execution with Apify MCP
