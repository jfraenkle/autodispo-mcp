# AutoDispo MCP server

Remote MCP server for inventory planning: demand forecasts, reorder points and safety stock under lead time uncertainty, order proposals and import files for SAP, Business Central and Odoo.

**Endpoint:** `https://api.autodispo.app/mcp` (Streamable HTTP, stateless)

This repository holds the public description of the hosted service. There is nothing to install or to run yourself.

## Connect

Claude Code, with an API key:

```bash
claude mcp add --transport http autodispo https://api.autodispo.app/mcp \
  --header "Authorization: Bearer ad_live_..."
```

JSON configuration (for example Cursor):

```json
{ "mcpServers": { "autodispo": { "url": "https://api.autodispo.app/mcp", "headers": { "Authorization": "Bearer ad_live_..." } } } }
```

Clients with OAuth sign-in only need the endpoint. Create API keys in your AutoDispo account under "MCP & API".

## Authentication

`initialize`, `ping` and the list methods can be read without a key. Every tool call and resource read needs an API key or OAuth sign-in. What a key may do depends on the plan: see [pricing](https://autodispo.app/en/pricing).

## Tools

| Tool | What it does |
| --- | --- |
| `get_workspace_status` | Workspace status |
| `upsert_sku_records_batch` | Update item records |
| `run_forecast_and_simulation` | Run forecast and simulation |
| `get_job_status` | Forecast job status |
| `get_order_proposals` | Order proposals |
| `get_inventory_optimization_levers` | Inventory optimisation levers |
| `explain_sku_decision` | Explain an item |
| `list_playbooks` | List playbooks |
| `execute_playbook` | Execute a playbook |
| `generate_erp_export` | Create an ERP import file |

## Links

- [Documentation](https://autodispo.app/en/mcp-server)
- [Step-by-step setup](https://autodispo.app/en/mcp-setup)
- [Machine-readable description](https://autodispo.app/.well-known/mcp.json)
- Support: support@autodispo.app

## License

The files in this repository are MIT licensed. The hosted AutoDispo service and its source code are not part of it.
