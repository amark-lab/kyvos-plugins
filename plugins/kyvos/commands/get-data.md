---
name: get-data
description: "Query a Kyvos semantic model using natural language"
argument-hint: "<your question about the data>"
---

# /get-data

> Requires: ~~semantic layer (Kyvos MCP server)

Query your Kyvos semantic models using natural language. This command handles the full workflow: discovering available models, selecting the right table, getting generation instructions, and executing the query.

## Workflow

1. **Discover models**: Call `kyvos_get_aispace`. Pass `folder_name` and `aispace_name` only if the user named them.
2. **Select the right model**: Use `semantic_models` and `context.querying_context` to pick the model.
3. **Get columns and rules**: Call `kyvos_get_semantic_model` with that model's `name` and `folder`.
4. **Generate Query**: Write Spark SQL using `columns`, `kyvos_query_generation_rules`, and `querying_instructions` from that response.
5. **Execute**: Call `kyvos_execute_query` with the generated query.
6. **Present results**: Follow `summary_instructions` from the semantic model when they are present.

## Important Notes

- Call `kyvos_get_semantic_model` before generating SQL. Its `kyvos_query_generation_rules` field is the generation prompt. There is no separate prompt tool.
- Do not assume any specific SQL dialect (e.g., Spark SQL) unless the prompt explicitly says so.
- Call `kyvos_search_docs` or `kyvos_lookup_business_context_graph` only when `kyvos_get_aispace` lists that tool.
- If the user's question is ambiguous, ask for clarification before querying.

## Usage

```
/get-data What were the top 10 products by total sales last quarter?
/get-data Show me monthly revenue trends for 2024
/get-data Which regions had the highest growth rate year-over-year?
```
