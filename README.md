# Website Contact, DNS MX & Tech Stack Enrichment — n8n & MCP Quickstart

Ready-to-use **n8n workflow template** (`n8n-workflow-template.json`), **50-site benchmark report** (`benchmark-50-sites.md`), and **Claude Desktop / Cursor MCP config** for [xiaofei8/website-contact-email-scraper](https://apify.com/xiaofei8/website-contact-email-scraper) on Apify.

## Highlights (Measured on 50 Public SaaS & DTC Websites)
- **8.33s total wall time** on a **256 MB** pure-HTTP container (`135.5 MB` peak RAM, `$0.000558` compute)
- Extracts cleaned business emails (quarantines `privacy@`/`dpo@`/`noreply@`), E.164 phones, WhatsApp, socials
- Domain-level async DNS lookup: MX (incl. RFC 7505 Null MX), SPF, DMARC policy, and mail provider
- Visible HTML tech stack (82 technologies), 14 ATS platforms, EU Impressum VAT check-digit validation, and optional Shopify `/products.json?limit=50` sample

## Quick Start — n8n
1. Download [`n8n-workflow-template.json`](./n8n-workflow-template.json) and click **Import from File** in n8n.
2. Set your `APIFY_TOKEN` environment variable in n8n (works on a free Apify account).
3. Click **Execute workflow** to test on `yoast.com`, `allbirds.com`, and `kinsta.com`, then swap the Code node with Google Sheets, Airtable, or HubSpot.

## Quick Start — Claude Desktop / Cursor MCP
```json
{
  "mcpServers": {
    "apify": {
      "command": "npx",
      "args": ["-y", "@apify/actors-mcp-server", "--actors", "xiaofei8/website-contact-email-scraper"],
      "env": { "APIFY_TOKEN": "YOUR_APIFY_TOKEN" }
    }
  }
}
```
