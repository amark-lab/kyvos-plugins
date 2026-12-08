## Connectors
 
## How tool references work
 
Plugins are **tool-agnostic** — they describe workflows in terms of categories rather than specific products. The `.mcp.json` pre-configures Kyvos MCP servers.
 
## Connectors for this plugin
 
| Included servers | Description |
|-----------------|-------------|
| Kyvos (URL entered at import, with folder and AI Space name sent as headers) | Query the configured AI Space's semantic models and execute Spark SQL |
 
## Kyvos MCP Server Tools
 
The Kyvos MCP server exposes these tools. Call only the tools the connected server actually lists.
 
| Tool | When to call |
|------|----------------|
| `kyvos_get_aispace` | First. Lists semantic models plus business, querying, and summary context. Pass `folder_name` and `aispace_name` only when the user named them. |
| `kyvos_get_semantic_model` | Before any SQL. Requires `semantic_model_name` and `folder_name`. Returns columns, `kyvos_query_generation_rules`, `querying_instructions`, and `summary_instructions`. |
| `kyvos_execute_query` | After the rules above have been applied. Argument: `query` (Spark SQL only). |
| `kyvos_search_docs` | Only when `kyvos_get_aispace` lists `Search Docs`. |
| `kyvos_lookup_business_context_graph` | Only when `kyvos_get_aispace` lists `Lookup Business Context Graph`. |