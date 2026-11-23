# CloudCostAI MCP client examples

Find cloud waste from a billing export for AWS, GCP and Azure, with no account access needed. Free report; Pro $19/month.

This repository holds small, working examples for the hosted **CloudCostAI** MCP server. It is maintained by Elite AI Empire. The server itself is hosted; nothing here runs it.

- Product: https://cloud.eliteaiempire.com/cost/
- MCP endpoint (streamable HTTP): `https://cloudcostai.eliteaiempire.com/mcp`
- OpenAPI: https://cloud.eliteaiempire.com/cost/openapi.json
- Pricing, machine readable: https://cloud.eliteaiempire.com/cost/pricing.json
- Discovery file: https://cloud.eliteaiempire.com/cost/.well-known/mcp.json

## Tools

| Tool | What it does |
|---|---|
| `cloudcost_audit_csv` | Send the CSV text. Returns the total, spend by category and each waste finding with a monthly dollar estimate and fix steps. Pricing: {"unit": "call", "price_us |
| `cloudcost_about` | What Cloud Cost AI does and what is free Pricing: {"unit": "call", "price_usd": 0, "free_quota": "200 per day per IP", "note": "Keyed volume pricing is publishe |
| `cloudcost_pricing` | Where prices live and what costs nothing Pricing: {"unit": "call", "price_usd": 0, "free_quota": "200 per day per IP", "note": "Keyed volume pricing is publishe |
| `cloudcost_start_audit` | Returns where to upload a billing export, how to open a Stripe Checkout Session for the $179 one-time audit, and the free option. Creates no charge and no sessi |
| `usage_get` | Usage for the calling key (last 30 days) |
| `get_company_info` | What this company sells, who it is for, and every agent/API entry point. No account needed. |
| `list_pricing` | Current plans and prices in USD: plan, interval, amount_usd, currency, what_you_get. No account needed. |
| `get_checkout_link` | Checkout URL for a plan. With no arguments: the main paid plan. Where the site supports it the URL is a Stripe-hosted Checkout session (created unpaid; a human  |
| `search_site` | Find pages on this site by keyword; returns url, title and summary. |

## Try it

```bash
bash examples/initialize.sh
python3 examples/client.py
```

`examples/client.py` uses only the Python standard library. It sends `initialize` and `tools/list` and prints the result. No key is needed for the public read tools. Tools that need an account say so in their description.

## Registry

Listed in the official MCP registry. Server manifest: `server.json`.

## Licence

MIT. See `LICENSE`.
