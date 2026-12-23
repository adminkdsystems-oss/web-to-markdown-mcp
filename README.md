# Fast Website-to-LLM Markdown Extractor (MCP)

Convert any public web page into clean, LLM-ready Markdown, structured headings, and metadata in under 1 second using lightweight HTTP (zero browser overhead, SSRF-safe, MCP-ready).

## Key Use Cases
- **AI Agents & RAG Pipelines:** Feed clean, noise-free Markdown from documentation, blogs, and landing pages directly into LLMs without HTML bloat.
- **Content & Competitive Research:** Extract structured titles, meta descriptions, word counts, and clean Markdown at scale.
- **Zero-Browser Speed:** Runs via lightweight HTTP fetch instead of heavy headless Chrome, keeping compute costs ultra-low.

## Connect via Apify MCP Server (Claude Desktop / Cursor / AI Agents)
Add this Actor to your MCP client using Apify's hosted MCP endpoint:

```json
{
  "mcpServers": {
    "apify-web-to-markdown": {
      "url": "https://mcp.apify.com/?actors=kdsystems/web-to-markdown-mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## Sample JSON Output
```json
{
  "url": "https://example.com",
  "title": "Example Domain",
  "description": "This domain is for use in illustrative examples in documents.",
  "wordCount": 28,
  "markdown": "# Example Domain\n\nThis domain is for use in illustrative examples...",
  "fetchedAt": "2026-12-16T15:00:00.000Z"
}
```

## Pricing & Free Trial
- **Pay-Per-Event:** `$0.35` per 1,000 pages extracted (`$0.00035` per page).
- **Free Trial:** Up to 25 pages per run on Apify's free plan.
