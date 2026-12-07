---
name: sql-queries
description: Answer natural language questions by generating and executing queries on Kyvos semantic models. Relies on Kyvos MCP for metadata and generation instructions.
---

# SQL Queries Skill

## Overview

This skill enables natural language querying of Kyvos semantic models. It uses the Kyvos MCP server to retrieve the necessary context and instructions to generate accurate queries without requiring pre-existing knowledge of the schema or SQL dialect.

## Workflow

### Step 1: Model Discovery and Selection

Identify the correct data source for the user's question.

1. **List models**: Call `kyvos_get_aispace`.
   - Pass `folder_name` and `aispace_name` only when the user named them. Otherwise omit both so the signed-in account's AI Space is used.
   - Read `semantic_models` (`name`, `folder`, `business_context`) and `context` (`business_context`, `querying_context`, `summary_context`, `tools`).
2. **Select model**: Choose the semantic model whose business context matches the question.
3. **Optional tools**: Call a tool only when `context.tools` lists it.
   - `Search Docs` → `kyvos_search_docs` with the matching `document_name` and the user's question.
   - `Lookup Business Context Graph` → `kyvos_lookup_business_context_graph` before writing SQL, using the relevant graph name and folder from the AI Space response.

### Step 2: Metadata and Query Rules

Call `kyvos_get_semantic_model` with `semantic_model_name` and `folder_name` from the selected model.

The response is the only source of truth for the query:

- `columns`: names, types, `field_type`, and `use_aggregate_function` when present
- `kyvos_query_generation_rules`: Kyvos Spark SQL rules. There is no separate generation-prompt tool.
- `querying_instructions`: user-defined query rules. Follow these.
- `summary_instructions`: how to present the result after execution. Follow these.

### Step 3: Query Generation

Construct the query from the user's question plus the Step 2 response.

### Step 4: Execution and Results

1. **Execute**: Call `kyvos_execute_query` with the generated query. Do this only after Step 2.
2. **Analyze**: Review the returned rows.
3. **Present**: Answer the question using `summary_instructions` when the model provides them.

## Best Practices

- Never generate SQL before `kyvos_get_semantic_model` returns `kyvos_query_generation_rules`.
- Follow those rules exactly. Do not apply outside SQL habits when they conflict with the rules.
- If execution fails, correct the query from the error and the same rules, then execute again.
- Do not hardcode a folder, AI Space, or semantic model from another account. Discover them with `kyvos_get_aispace`.

## Common Use Cases

1. **Ad-hoc Analysis**: Answer specific business questions on the fly (e.g., "What were sales last week?").
2. **Trend Analysis**: Show performance over time (e.g., "Show monthly revenue for 2024").
3. **Comparisons**: Compare metrics across dimensions (e.g., "Compare sales by region").
4. **Top/Bottom Analysis**: Identify best or worst performers (e.g., "Top 10 products by profit").
