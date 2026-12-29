# Tariq (@talyami) - SideHustle Kits

Open-source developer tools, local-first browser calculators, and n8n 2.x & 3.0 verified workflow packs.

## Open-Source n8n 3.0 Workflow Linter, Migrator, MCP Server & Agent Plugin (MIT)

- **Repository:** [talyami/n8n-invoice-extractor](https://github.com/talyami/n8n-invoice-extractor)
  - Zero-dependency Node.js CLI & browser static linter (14 checks covering all 17+ nodes removed in n8n 3.0, removed AI Agent v1 modes, Set v3.4 field drops, batch Code `.item` crashes, EU comma-decimal corruption, unguarded `JSON.parse`, missing Google Sheets `appendOrUpdate` dedupe, missing timeouts/`max_tokens`/auth, and leaked API keys).
  - 1-click deterministic n8n 3.0 legacy node auto-migrator (`--migrate-v3`) plus LLM endpoint swapper across OpenAI, OpenRouter, Groq, native Ollama, and Docker Ollama (`host.docker.internal`).
  - Local stdio MCP server (`scripts/mcp-server.mjs`, 4 tools), Agent Plugins v1.0.0 manifest (`plugin.json`, `mcp.json`), Claude Code Plugin (`.claude-plugin/`), and `SKILL.md`.
- **Live Browser Tools (100% client-side, zero login):**
  - [n8n 3.0 Breaking-Change Checker & Offline Migration Tool](https://talyami.github.io/n8n-invoice-extractor/n8n-3-migration-checker.html)
  - [n8n 14-Rule Workflow Linter, Provider Swapper & 5-Workflow Previews](https://talyami.github.io/n8n-invoice-extractor/)
  - [n8n LLM Cost Calculator (OpenAI vs. Groq vs. Local Ollama $0)](https://talyami.github.io/n8n-invoice-extractor/cost-calculator.html)

## Free Payout Hold, Fee Audit & Freelance Rate Calculators

All calculators run locally in your browser at [talyami.github.io](https://talyami.github.io/):

- [Whatnot 60-Day Frozen Payout Release Date & Balance Calculator](https://talyami.github.io/whatnot-frozen-payout-calculator.html)
- [Buy Me a Coffee 30-Day Suspension Appeal & Balance Deadline Calculator](https://talyami.github.io/buy-me-a-coffee-suspended-funds-calculator.html)
- [Booksy Boost & Fresha Repeat-Client Marketplace Fee Audit Calculator](https://talyami.github.io/salon-marketplace-fee-audit-calculator.html)
- [Bark 3-Month Credit Expiry Countdown & Cost-Per-Won-Job Calculator](https://talyami.github.io/bark-credit-expiry-roi-calculator.html)
- [Artificial-Streaming Royalty Hold & Undisputed Catalog Calculator](https://talyami.github.io/artificial-streaming-royalty-hold-calculator.html)
- [Adobe Stock Irregular-Sales Suspension Evidence Readiness Scorer](https://talyami.github.io/adobe-stock-suspension-evidence-checklist.html)
- [Freelance Minimum Hourly, Day & Project Rate Calculator](https://talyami.github.io/freelance-minimum-rate-calculator.html)

## Workflow Packs, Spreadsheets & Fixed-Scope n8n 3.0 Migration

- **5-Workflow n8n 2.x & 3.0 Verified AI Business Ops Pack** (Invoice Extractor, Lead Scorer + Gmail Drafts, KB-Guarded Support Triage, 1-to-4 Content Repurposer, Daily 8 AM RSS Briefing + CSV schemas + Pin Data fixtures): [$9 for first 10 buyers with code `FIRST10` (normally $29)](https://talyami.gumroad.com/l/ai-ops-n8n-pack/FIRST10) or [Download Workflow #1 Free ($0)](https://talyami.gumroad.com/l/free-n8n-invoice-extractor)
- **Freelance Client & Cash OS (Excel + Google Sheets)** (Rate Calculator, 3-Tier Quote Builder, Overdue Invoice Tracker, Printable PDF Invoice, Profit Dashboard): [$9 for first 10 buyers with code `FIRST10` (normally $19)](https://talyami.gumroad.com/l/freelance-client-cash-os/FIRST10) or [Free Lite Rate Calculator ($0)](https://talyami.gumroad.com/l/free-freelance-rate-calculator)
- **Done-For-You n8n 3.0 Migration or Live Installation ($150 Flat):** [Scope up to 3 broken workflows migrated to n8n 3.0 or 1 live Cloud/Docker install](https://talyami.github.io/n8n-setup.html).
