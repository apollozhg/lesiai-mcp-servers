# Lesiai Fast to China MCP Servers

Hosted, read-only Model Context Protocol servers operated by [LesiAI (乐丝科技)](https://www.lesiai.cn/mcp/).
All endpoints use **Streamable HTTP** transport and API-key authentication — no local install required.

| Server | Endpoint | Purpose |
| --- | --- | --- |
| Lesiai Fast to China · Audit | `https://api.lesiai.cn/api/v1/mcp/audit` | Rule-based AI visibility scoring and repair reports |
| Lesiai Fast to China · Insight | `https://api.lesiai.cn/api/v1/mcp/insight` | Structured Chinese company, benchmark and policy data |

Both servers expose **read-only** tools. Results are technical or research references only.

## Tools

**Audit**

- `audit_website_score` — 0-100 AI visibility score, grade and F-R-T-X layer summary.
- `audit_website_details` — reader report for free keys; Pro keys unlock all 16 checks with evidence, formula and copy-ready JSON-LD.
- `diagnose_ecommerce` — product-page diagnosis for Shopify and Amazon listings.

**Insight**

- `search_entities` — company records from a curated database of 200,000+ verified Chinese websites, with AI scores and public business contacts where published.
- `get_industry_benchmark` — sample size, average, median, min/max score and top/bottom five companies for an industry.
- `get_industry_package` — free industry brief plus a Creem checkout link for the paid data package; no API points are charged.
- `search_global_sites` — size the overseas site pool by country, industry, tech stack and queue; returns aggregates and up to 20 sample sites, never the full list.
- `get_global_benchmark` — overseas score distribution with mean, median, P25/P75/P90, defect rate and sample coverage; aggregates only.
- `search_policies` — structured subsidy and industrial policy records with application deadlines.

## Quick start

1. Get an API key at <https://www.lesiai.cn/mcp/get-key/> (free tier available, no card required).
2. Add the server to your MCP client, for example:

```json
{
  "mcpServers": {
    "cn.lesiai/fast-to-china-audit": {
      "type": "streamable-http",
      "url": "https://api.lesiai.cn/api/v1/mcp/audit",
      "headers": { "Authorization": "Bearer <YOUR_API_KEY>" }
    }
  }
}
```

3. Ask your client something like "audit example.com for AI visibility" and the tool will be selected automatically.

## Authentication

Every request needs `Authorization: Bearer <API_KEY>`.
Keys are issued per account; the same key works across all servers, quota is shared per plan.

## Plans

| Plan | Price | Monthly quota | Server access |
| --- | --- | --- | --- |
| Free | $0 | 50 API points | Audit + Insight |
| Pro (Audit) | $19/month, $190/year | 1,000 API points | Audit |
| Insight Pass | $49/month, $490/year | 2,500 API points | Insight |
| Enterprise | from $500/month | by contract | All servers |

Free keys can score up to 20 domains per day per key (5 per day per IP), receive the reader report, and see at most three company records with contacts masked. Paid plans reset monthly. Yearly plans are billed for 10 months.

Additional paid data products are announced on the product page when their servers open. Nothing outside the two endpoints above is generally available today.

## Registry & directory listings

- Official MCP Registry: `cn.lesiai/fast-to-china-audit` (1.3.0), `cn.lesiai/fast-to-china-insight` (1.4.0)
- Directory listings (Glama, Arcade, mcpservers.org) are submitted separately; until a listing is live, this repository does not claim one.

## Links

- Product page: <https://www.lesiai.cn/mcp/>
- Free API key: <https://www.lesiai.cn/mcp/get-key/>
- Documentation for LLM agents: <https://www.lesiai.cn/llms.txt>
- Privacy: <https://www.lesiai.cn/en/legal/privacy/>
- Terms: <https://www.lesiai.cn/en/legal/terms/>
- Support: service@lesiai.cn

## License

Documentation in this repository is MIT licensed. The servers themselves are hosted services and are not distributed as source code.

[![M8ven Live: continuously verified](https://m8ven.ai/badge/mcp/apollozhg-lesiai-mcp-servers-yeg4jw?v=1617a61fada4ff7eac0e1159db6cc96e)](https://m8ven.ai/mcp/apollozhg-lesiai-mcp-servers-yeg4jw?s=readme)
