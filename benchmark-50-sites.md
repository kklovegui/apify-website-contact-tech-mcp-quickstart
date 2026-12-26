Most website contact and enrichment scrapers spin up a 2 GB headless Chrome container just to grab an email address and a few script tags. That makes single-URL Clay/n8n webhooks slow and expensive.

To test how far **pure async HTTP + DNS** (`curl_cffi` + `lxml` + async `dnspython` inside a **256 MB** container) can go without a browser, we scanned **50 well-known public SaaS, DevTools, EU B2B, and Shopify DTC websites** on Apify Cloud (`us-east-1`).

Here are the exact, reproducible numbers from that single run (Run ID `OKaswq9lffVgDGThO`):

---

## Runtime & Resource Footprint

| Metric | Measured Result |
| :--- | :--- |
| **Input URLs** | 50 public websites (up to 3 pages each + DNS + Shopify + `robots.txt`/`llms.txt`) |
| **Delivered / Skipped** | **48 delivered**, 2 unreachable (skipped at `$0`) |
| **Total Wall Time** | **8.33 seconds** |
| **Average Homepage Response** | **382 ms** |
| **Container Memory** | **87.3 MB avg** / **135.5 MB peak** (256 MB cap) |
| **Platform Compute Cost** | **`$0.000558`** (~`$0.01` per 1,000 websites) |

---

## 1. Email Infrastructure & DMARC Adoption (48 Reachable Sites)

All 48 reachable domains published valid **MX** and **SPF** records (`100%`), with strong DMARC enforcement across modern B2B and DTC brands:

| Mail Provider | Share (n = 48) |
| :--- | :---: |
| **Google Workspace** | **68.8%** (33) |
| **Microsoft 365** | **14.6%** (7) |
| **Mimecast** | **6.3%** (3) |
| **Proofpoint** | **4.2%** (2) |
| **Other / Custom / Hetzner / GoDaddy** | **6.3%** (3) |

- **DMARC Policy Split**: **`54.2%`** (`26/48`) enforce `p=reject`, **`41.7%`** (`20/48`) enforce `p=quarantine`, and **`4.2%`** (`2/48`) are still on monitoring-only `p=none`.
- **Compliance Email Quarantine**: Across 5 sites (`supabase.com`, `fly.io`, `railway.com`, `retool.com`, `framer.com`), the scraper caught **8 legal/automated addresses** (`privacy@`, `dpo@`, `security@`, `noreply@`) and isolated them into `compliance_emails` instead of polluting `primary_email`.

*(Note: This check is strictly domain-level DNS MX/SPF/DMARC lookup — it does not perform SMTP inbox handshakes.)*

---

## 2. 2026 AI Readiness: `llms.txt` & `robots.txt` AI Crawler Policies

One of the most striking signals in the 2026 dataset is how rapidly developer-facing SaaS and modern DTC brands have adopted `/llms.txt`:

- **`/llms.txt` Present**: **`79.2%` (`38/48`)** — including `stripe.com`, `vercel.com`, `supabase.com`, `linear.app`, `posthog.com`, `mintlify.com`, `clerk.com`, `upstash.com`, `allbirds.com`, and `ridge.com`.
- **`robots.txt` Policy for `GPTBot` / `ClaudeBot`**:
  - Only **2/48** (`4.2%`) fully block `GPTBot` (`Disallow: /`), and only **1/48** (`2.1%`) fully blocks `ClaudeBot`.
  - **`38/48` (`79.2%`)** apply **`partial`** restrictions (blocking private paths like `/cart/` or `/admin/` while leaving public docs and marketing pages crawlable).

---

## 3. Visible HTML Tech Stacks, Shopify Samples & EU VAT

Scanning strictly `<script src>`, `<link href>`, `<meta name="generator">`, inline scripts, and HTTP headers (never plain blog copy, to avoid false positives):

- **Top Visible Technologies**: Next.js (`23`), Cloudflare (`22`), Vercel (`18`), Google Tag Manager (`13`), AWS CloudFront (`9`), OneTrust (`8`), Shopify (`8`), Contentful (`5`), Webflow (`3`).
- **Trust & Compliance Badges**: G2 Badge (`5`), SOC 2 (`5`), ISO 27001 (`4`), Trustpilot Widget (`3`), HIPAA (`2`).
- **Shopify `/products.json?limit=50` Samples** (excluding `<= $0.01` gift SKUs):
  - `allbirds.com`: USD `$20–$130` (avg `$71.54`)
  - `mvmt.com`: USD `$15.20–$498` (avg `$122.76`)
  - `ridge.com`: USD `$69–$205` (avg `$137.98`)
  - `gymshark.com`, `ruggable.com`, `chubbiesshorts.com`: `/products.json` restricted (gracefully flagged `shopify_products_accessible: false`).
- **EU Impressum VAT Auto-Discovery** (validated with `python-stdnum` check-digit + IBAN exclusion):
  - `yoast.com` → `NL851692540B01`
  - `hetzner.com` → `DE812871812`
  - `bosch.de` → `DE811128135`

---

## Try It Yourself (Free on Apify / Python / n8n / MCP)

The tool is live on Apify Store right now (**free to try**, `$0` actor-start fee, `$0` on dead/blocked URLs):

👉 **[Website Contact, Email & Tech Stack Scraper on Apify](https://apify.com/xiaofei8/website-contact-email-scraper)**

### Quick Python Snippet
```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("xiaofei8/website-contact-email-scraper").call(
    run_input={
        "urls": ["yoast.com", "allbirds.com", "kinsta.com"],
        "maxPagesPerSite": 3,
        "verifyEmailDns": True,
        "enrichShopifyDetails": True,
    }
)
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["domain"], item["primary_email"], item["email_dns_summary"], item["tech_stack"])
```

### Connect to Claude Desktop / Cursor via MCP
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

### Honest Limitations
Because this runs as a **256 MB pure-HTTP scraper** (no headless browser):
- Pure client-side SPA shells (flagged `is_js_rendered_spa: true`) or strict Cloudflare/Turnstile challenges (`blocked_waf`) won't expose JS-rendered DOM content.
- Pixels injected dynamically via GTM aren't visible in static HTML.
- DNS MX/SPF/DMARC checks verify domain mail configuration, not individual SMTP inboxes.

If you'd like any additional tech stack or ATS fingerprints added, drop a comment below — happy to add them!
