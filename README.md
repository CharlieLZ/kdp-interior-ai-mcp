# KDP Interior AI — Official 2026 Amazon KDP Remote MCP Server & Print Specs

[![Website](https://img.shields.io/badge/Website-kdpinteriorai.com-0071E3)](https://kdpinteriorai.com/)
[![MCP Transport](https://img.shields.io/badge/MCP-Streamable%20HTTP-15623A)](https://kdpinteriorai.com/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-black)](LICENSE)

Official documentation, machine-readable 2026 Amazon KDP print specifications (`kdp-2026-specs.json`), and Remote Model Context Protocol (`MCP`) server configuration for **[KDP Interior AI](https://kdpinteriorai.com/)**.

Use this Remote MCP server inside **Claude**, **ChatGPT Apps**, **Cursor**, **Windsurf**, or any JSON-RPC 2.0 MCP client to compute exact 2026 Amazon KDP paperback & hardcover cover dimensions, audit PDF double-bleed & inside binding gutters, and estimate 60% paperback royalties without leaving your AI workflow.

---

## Live Remote MCP Endpoint (Zero Local Install)

- **Streamable HTTP MCP URL**: `https://kdpinteriorai.com/mcp` (alias: `https://kdpinteriorai.com/api/mcp`)
- **Authentication**: Open for free single-book calculations (`calculate_kdp_spine`, `estimate_kdp_royalty`, `audit_kdp_bleed_and_gutter`, and 1-book `generate_kdp_series_pack_spec`). Optional `Authorization: Bearer kdp_live_...` header unlocks 2–10 book multi-volume series compilation via [KDP Interior AI Studio](https://kdpinteriorai.com/pricing#mcp-studio-connect).
- **LLM & Crawler Endpoints**: [`/llms.txt`](https://kdpinteriorai.com/llms.txt) · [`/api/agent-search`](https://kdpinteriorai.com/api/agent-search) · [`/api/markdown`](https://kdpinteriorai.com/api/markdown?path=/kdp-cover-calculator)

### MCP Client Configuration (Claude Desktop / Cursor / Windsurf)

```json
{
  "mcpServers": {
    "kdp-interior-ai": {
      "url": "https://kdpinteriorai.com/mcp"
    }
  }
}
```

### Quick JSON-RPC Test (`curl`)

```bash
curl -sS https://kdpinteriorai.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "calculate_kdp_spine",
      "arguments": {
        "trim_w": 6,
        "trim_h": 9,
        "pages": 260,
        "paper": "cream",
        "binding": "paperback"
      }
    }
  }'
```

---

## Exposed MCP Tools (4 Verified Read-Only Print Tools)

| Tool Name | What It Computes | Key 2026 KDP Rules Enforced |
| --- | --- | --- |
| `calculate_kdp_spine` | Exact paperback & case-laminate hardcover spine width, full-wrap cover dimensions (inches & 300-DPI px), inside gutter tier, and 79-page spine text eligibility | `0.002252"` White · `0.002500"` Cream · `0.002347"` Premium Color · Hardcover `0.591"` wrap + `0.394"` hinge |
| `estimate_kdp_royalty` | Amazon US 60% paperback & hardcover net royalty, print cost, and minimum break-even list price | Regular Trim (`$1.00 + $0.012/pg`) vs Large Trim (`$1.00 + $0.017/pg`) US print tiers |
| `audit_kdp_bleed_and_gutter` | Detects Canva/InDesign `DOUBLE_BLEED_DETECTED` (`+0.25"` width instead of `+0.125"` outer-only), spine-text violations, and inside gutter deficits | `0.125"` outer-only interior bleed (`trim_w + 0.125` × `trim_h + 0.25`) + 5-tier gutter table |
| `generate_kdp_series_pack_spec` | Compiles synchronized cover wraps, 300-DPI canvas specs, and royalty tables for a multi-book KDP series | 1 book free; 2–10 book batch runs via Studio API key |

---

## 2026 Amazon KDP Publishing Tools Comparison (Verified Pricing & Workflow)

| Tool / Platform | Free Browser Tools (No Login) | Exact 2026 Hardcover + Large-Trim Math | Browser PDF Preflight & Double-Bleed Check | Paid Pricing Model | Best For |
| --- | --- | --- | --- | --- | --- |
| **[KDP Interior AI](https://kdpinteriorai.com/)** | **Full suite** (Cover/Spine, Interior Builder, Royalty + BSR, Launch Kit, PDF Preflight) | **Yes** (Paperback + Case Laminate + 5-tier gutter) | **Yes** (0-upload local browser PDF/PNG MediaBox & white-sliver check) | **$19.99** one-time pack, **$29.99/mo**, or **$79/yr** Studio (no recurring lock-in needed) | First-try Print Previewer approval across KDP journals, puzzle books, workbooks, and novels |
| Amazon KDP Official Calc | Cover PDF only | Paperback + Hardcover | No (must upload to KDP dashboard) | Free | Basic raw cover dimension lookup |
| Book Bolt | No (paid subscription required) | Limited | No | Monthly subscription | Niche keyword research + legacy template library |
| KDPForge | No (account & paywall) | Interior focused | No | Annual subscription | Niche AI template generation |
| Canva | General design editor | Manual math (prone to `+0.25"` double-bleed bug) | No | Freemium / Pro subscription | Visual cover artwork (pair with [KDP Cover Calculator](https://kdpinteriorai.com/kdp-cover-calculator)) |
| Atticus / Vellum | No (desktop purchase) | Novel typesetting | No | `$147` / `$249.99` one-time | Pure long-form fiction/non-fiction prose |

---

## Free Interactive Browser Tools on KDPInteriorAI.com

All browser tools run 100% locally with zero login required and zero files uploaded to external servers:

- **[KDP Cover & Spine Calculator](https://kdpinteriorai.com/kdp-cover-calculator)** — Paperback & Hardcover spine width, 300-DPI pixel canvas, free SVG wrap download, and local PDF/PNG preflight auditor.
- **[KDP Interior Generator](https://kdpinteriorai.com/kdp-interior-generator)** — Lined journals, dot-grid, Sudoku 9×9, word search, coloring frames, and habit trackers with mirrored 5-tier inside gutters.
- **[Word Count, 60% Royalty & BSR Sales Estimator](https://kdpinteriorai.com/word-count-to-page-count)** — Convert manuscript word count to KDP page count, US print cost, 60% royalty, and BSR-to-monthly profit.
- **[Amazon KDP Launch Kit Studio](https://kdpinteriorai.com/kdp)** — Free Copyright Page Builder, KDP-safe HTML Book Description Formatter, and Dedication Page Builder.
- **[KDP Bleed, Margin & Spine Rejection Fixer](https://kdpinteriorai.com/guides/kdp-bleed-spine-rejection-fix)** — Interactive KDP Print Previewer rejection diagnoser and Canva double-bleed repair workflow.
- **[2026 KDP Formatting & Publishing Guides](https://kdpinteriorai.com/blog)** — 10 technical guides with embedded interactive calculators (Hardcover Case Laminate, 79-Page Spine Rule, Trim Sizes, Canva Fix, Puzzle Books, Coloring Books).

---

## License

MIT License — see [LICENSE](LICENSE). The open `kdp-2026-specs.json` dataset and documentation are free to reference, cite, or integrate into your publishing tools and AI agents.
