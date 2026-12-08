---
name: analyze
description: Answer data questions end to end, from a quick lookup to a full analysis or a formal report, using Kyvos semantic models. Use when the user asks a business or data question that needs analysis rather than a single query, such as "what's driving the drop in conversion", "break down revenue by region and explain", or "prepare a quarterly business review".
argument-hint: "<question>"
---

# Analyze - Answer Data Questions

> For the Kyvos tools this skill relies on, see [CONNECTORS.md](../../CONNECTORS.md).

Answer a data question, from a quick lookup to a full analysis to a formal report.

## Workflow

### 1. Understand the Question

Determine:

- **Complexity level**:
  - **Quick answer**: Single metric, simple filter, factual lookup (e.g., "How many users signed up last week?")
  - **Full analysis**: Multi-dimensional exploration, trend analysis, comparison (e.g., "What's driving the drop in conversion rate?")
  - **Formal report**: Comprehensive investigation with methodology, caveats, and recommendations (e.g., "Prepare a quarterly business review of our subscription metrics")
- **Data requirements**: Which semantic models, metrics, dimensions, and time ranges are needed
- **Output format**: Number, table, chart, narrative, or combination

If the question is ambiguous, ask for clarification before querying.

### 2. Gather Data

**If the Kyvos MCP server is connected:** follow the `sql-queries` skill for every query: discover the model with `kyvos_get_aispace`, read its rules with `kyvos_get_semantic_model`, then run `kyvos_execute_query`. For complex questions, break the problem into sub-questions and run one query per sub-question.

**If no Kyvos connection:** ask the user to paste results, upload a CSV or Excel file, or describe the schema so you can write queries for them to run. Then continue with the data they provide.

### 3. Analyze

- Calculate relevant metrics, aggregations, and comparisons
- Identify patterns, trends, outliers, and anomalies (use the `statistical-analysis` and `anomaly-detector` skills where they apply)
- Compare across dimensions (time periods, segments, categories)

### 4. Check Before Presenting

- **Row count sanity**: Does the number of records make sense?
- **Null check**: Are there unexpected nulls that could skew results?
- **Magnitude check**: Are the numbers in a reasonable range?
- **Trend continuity**: Do time series have unexpected gaps?
- **Aggregation logic**: Do subtotals sum to totals?

If any check raises concerns, investigate and note caveats. For a formal report, run the `validate` skill on the draft.

### 5. Present Findings

**Quick answers:**
- State the answer directly with relevant context
- Include the query used, in a code block, for reproducibility

**Full analyses:**
- Lead with the key finding
- Support with data tables and/or visualizations
- Note methodology and any caveats
- Suggest follow-up questions

**Formal reports:**
- Executive summary with key takeaways
- Methodology and data sources
- Detailed findings with supporting evidence
- Caveats, limitations, and data quality notes
- Recommendations and next steps

When the semantic model returns `summary_instructions`, follow them.

### 6. Visualize Where Helpful

When a chart communicates better than a table, use the `data-visualization` skill for a static chart or the `interactive-dashboard-builder` skill for an interactive HTML view.

## Examples

- "How many new users signed up in December 2025?"
- "What's causing the increase in support ticket volume over the past 6 months? Break down by category and priority."
- "Prepare a data quality assessment of our customer table: completeness, consistency, and any issues we should address."
