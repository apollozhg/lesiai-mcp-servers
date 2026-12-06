# LesiAI MCP Servers

Hosted, read-only Model Context Protocol servers operated by [LesiAI (乐丝科技)](https://www.lesiai.cn/mcp/).
All endpoints use **Streamable HTTP** transport and API-key authentication — no local install required.

| Server | Endpoint | Purpose |
| --- | --- | --- |
| LesiAI Audit | https://api.lesiai.cn/api/v1/mcp/audit | Website / content AI-visibility audit |
| LesiAI Insight | https://api.lesiai.cn/api/v1/mcp/insight | Chinese enterprise & industry insight |

Registry manifests for both servers live in [registry/](registry/).

## Quick start

1. Get an API key at https://www.lesiai.cn/mcp/get-key/ (free tier available, no card required).
2. Add the server to your MCP client, for example:

```json
{
  "mcpServers": {
    "lesiai-audit": {
      "type": "streamable-http",
      "url": "https://api.lesiai.cn/api/v1/mcp/audit",
      "headers": { "Authorization": "Bearer <YOUR_API_KEY>" }
    }
  }
}
```

3. Ask your client something like "audit example.com for AI visibility" and the tool will be selected automatically.

## Tools

Audit server:

- `audit_website_score` — quick score only, cheapest call
- `audit_website_details` — full report; free keys get the reader report (score, F-R-T-X layers, top 3 issues with fixes), Pro keys can request `detail="tech"` for all 16 checks with evidence
- `diagnose_ecommerce` — ecommerce-specific diagnosis

Insight server:

- `search_entities` — Chinese company search
- `get_industry_benchmark` — industry benchmark figures
- `search_policies` — policy lookup

## Authentication

Every request needs `Authorization: Bearer <API_KEY>`.
Keys are issued per account; the same key works across the servers and quota is shared per plan.

## Plans

| Plan | Audit | Insight |
| --- | --- | --- |
| Free (monthly) | 200 calls, 1 domain, score + top 3 | 50 searches, 3 rows, masked |
| Pro monthly | $29 — 200 full audits, 10 domains, 16 checks | $49 — 100 searches, 50 rows, export |
| Pro yearly | $290 | $490 |

The free tier includes a 7-day trial allowance (50 audits / 20 searches). Paid quotas reset on the billing anniversary.

## Directory listings

- Official MCP Registry: `cn.lesiai/lesiai-audit`, `cn.lesiai/lesiai-insight`
- Glama, mcpservers.org, Arcade gateway

## Links

- Product page: https://www.lesiai.cn/mcp/
- Docs for LLM agents: https://www.lesiai.cn/llms.txt
- Support: service@lesiai.cn

## License

Documentation in this repository is MIT licensed. The servers themselves are hosted services and are not distributed as source code.