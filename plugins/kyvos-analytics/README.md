# Kyvos Plugin

A data analysis plugin for Cursor, Claude, and Grok Build. It connects directly to Kyvos semantic models so you can query business data in natural language, create visualizations, build dashboards, and validate analyses.


## What It Does

This plugin turns the agent into a data analyst that works directly with your Kyvos semantic models. It understands your business context, queries the right data, and delivers insights without requiring you to write SQL or navigate complex data structures.

### Key Capabilities

- **Natural language to SQL**: Ask questions in plain English, get accurate results from Kyvos
- **Semantic model integration**: Works with your cubes, measures, and dimensions as defined in Kyvos
- **End-to-end analysis**: From data query to visualization to validation
- **Business-ready outputs**: Generates quality charts and interactive dashboards

### Requirements

**Required:**
- Kyvos MCP server connection (provides access to your semantic models)


## Installation

**Cursor.** Add this repository as a marketplace. Cursor reads `.cursor-plugin/marketplace.json`, then enable **kyvos-analytics**. For a local copy without a marketplace, copy `plugins/kyvos-analytics` to `~/.cursor/plugins/local/kyvos-analytics/` and restart Cursor.

**Claude Code:**

```bash
claude plugin marketplace add amark-lab/kyvos-plugins
claude plugin install kyvos-analytics@kyvos-marketplace
```

**Grok Build desktop** reads the same Cursor files (`.cursor-plugin/` and `mcp.json`). Add this repository as a marketplace in Grok Build, enable **kyvos-analytics**, and fill in the three Kyvos fields when asked. Restart Grok after installing so it picks the plugin up.

The `grok` terminal CLI reads `.claude-plugin/` and `.mcp.json` instead and does not fill `${user_config.*}`, so use the desktop app.


## Using the Plugin

Everything ships as skills. Ask in plain language and the agent picks the matching skill, or call one by name: in Claude Code, `/kyvos-analytics:<skill>` (for example `/kyvos-analytics:analyze`).

| Task | Skill |
|------|-------|
| Query Kyvos semantic models in natural language | `sql-queries` |
| Answer data questions, from quick lookups to formal reports | `analyze` |
| Find non-obvious patterns you didn't think to ask about | `discover` |
| Create publication-quality charts | `data-visualization` |
| Build interactive HTML dashboards with charts and filters | `interactive-dashboard-builder` |
| QA an analysis before sharing: methodology, accuracy, and bias | `validate` |

## How It Works

### Kyvos Integration Workflow

When you ask a data question, the plugin:

1. **Discovers available models** from your Kyvos connection
2. **Selects the relevant semantic model** based on your question
3. **Retrieves generation instructions** specific to that model (including business context, SQL syntax, and query rules)
4. **Generates optimized SQL** following Kyvos requirements
5. **Executes the query** and returns results
6. **Presents insights** with context and visualizations

This workflow ensures queries are correct, efficient, and aligned with your business definitions.

## Workflow Skills

### `sql-queries` - Query Semantic Models

Query your Kyvos semantic models using natural language. The plugin handles model discovery, SQL generation according to Kyvos specifications, and query execution.

**Example prompts:**
```
What were the top 10 products by total sales last quarter?
Show me monthly revenue trends for 2024
Which regions had the highest growth rate year-over-year?
```

**What makes it special:**
- Calls `kyvos_get_semantic_model` before generating queries and follows the returned `kyvos_query_generation_rules`
- Follows Kyvos syntax requirements and limitations exactly
- Respects business logic and calculation rules defined in your semantic models

### `analyze` - Comprehensive Data Analysis

Answer any data question, from simple lookups to formal reports. Integrates with Kyvos to query semantic models and deliver insights with proper validation.

**Example prompts:**
```
How many new users signed up in December?
What's driving the drop in conversion rate?
Prepare a quarterly business review of our subscription metrics
```

**Analysis levels:**
- **Quick answer**: Single metric with context
- **Full analysis**: Multi-dimensional exploration with trends and comparisons
- **Formal report**: Comprehensive investigation with methodology, caveats, and recommendations

### `data-visualization` - Publication-Quality Visualizations

Create professional data visualizations. Generates charts from query results or uploaded data with best practices for clarity and design.

**Example prompts:**
```
Show monthly revenue for the last 12 months as a line chart
Create a horizontal bar chart ranking products by NPS score
Query orders table and create a heatmap of volume by day and hour
```

**Features:**
- Smart chart type selection based on data relationships
- Professional styling with colorblind-friendly palettes
- Formatted numbers (currency, percentages, abbreviated large numbers)
- Clean, publication-ready output

### `interactive-dashboard-builder` - Interactive HTML Dashboards

Build self-contained interactive dashboards that open directly in a browser. No server or dependencies required—everything embedded in a single HTML file.

**Example prompts:**
```
Monthly sales dashboard with revenue trend, top products, and regional breakdown
Support ticket dashboard showing volume by priority and response times
Executive overview with MRR, churn, new customers, and NPS
```

**Dashboard components:**
- KPI cards with headline metrics
- Interactive Chart.js visualizations
- Filterable data tables
- Dropdown filters that update all components
- Professional styling with responsive layout

### `validate` - Pre-Share Quality Assurance

Review an analysis for accuracy, methodology, and potential biases before sharing with stakeholders. Generates a confidence assessment and improvement suggestions.

**Example prompts:**
```
Review this quarterly revenue analysis before I send it to the exec team
Check my churn analysis—Q4 has a shorter measurement window than Q3
Does this SQL query logic look correct for our conversion funnel?
```

**Validation checks:**
- Methodology and assumptions review
- Common analytical errors (survivorship bias, Simpson's paradox, double-counting)
- Calculation spot-checks and aggregation logic
- Visualization accuracy and clarity
- Three-level confidence assessment: Ready to share | Share with caveats | Needs revision

### `discover` - Unsupervised Data Discovery Engine

Scan your Kyvos semantic models for interesting, non-obvious patterns that analysts wouldn't think to look for. The plugin combines semantic model understanding with targeted data sampling to surface hidden insights and present them with dynamic visualizations.

**Example prompts:**
```
surprise me with insights from Quick Commerce data
what am I missing in customer behavior last quarter?
show me something interesting in sales data
find hidden patterns in product performance
```

**What makes it special:**
- Intelligently explores your semantic models without requiring you to know what to ask
- Runs adaptive pattern detection (counterintuitive relationships, hidden segments, Simpson's paradox, concentration risks, emerging trends, and more)
- Validates findings to filter out noise and data quality issues
- Generates interactive React dashboards with matched visualizations for each insight
- Delivers quality over quantity: 2-3 solid, surprising insights instead of overwhelming you with trivial findings

## Example Workflows

### Quick Data Lookup

```
You: What was our total revenue last month?

Claude: [Discovers Kyvos models] → [Selects Sales cube] → [Gets generation rules]
       → [Generates and executes query] → "$2.4M in January 2025, up 12% from December"
```

### Comprehensive Analysis

```
You: Why did our conversion rate drop in Q4?

Claude: [Queries conversion funnel data] → [Breaks down by segment and channel]
       → [Identifies pattern: mobile web conversion declined 8pp]
       → [Creates trend visualization] → [Validates methodology]
       → "The Q4 drop was driven entirely by mobile web users..."
```

### Dashboard Creation

```
You: Create an executive sales dashboard

Claude: [Queries revenue, pipeline, and win rate data from Kyvos]
       → [Generates HTML with embedded data and Chart.js]
       → [Includes filters for region and time period]
       → [Opens dashboard in browser]
```

### Pre-Presentation Validation

```
You: [shares analysis document]

Claude: [Reviews methodology] → [Spot-checks calculations]
       → [Flags potential issue: "Churn denominator excludes trial users—
          this could overstate conversion rate by ~5pp"]
       → [Assessment: "Share with noted caveat"]
```

## Connecting Kyvos

When you import the plugin, the host asks for three values:

| Field | Example | Used as |
|-------|---------|---------|
| Kyvos MCP Server URL | `https://<your-kyvos-domain>/mcp` | Server address |
| Kyvos Folder Name | `Quick Commerce` | `Kyvos-Folder-Name` header |
| Kyvos AI Space Name | `Quick Commerce Space` | `Kyvos-Entity-Name` header |

The plugin connects over HTTP directly, with no `npx` or Node.js needed. Cursor reads `mcp.json` and fills it from the `variables` in `.cursor-plugin/plugin.json`. Claude Code reads `.mcp.json` and fills it from the `userConfig` in `.claude-plugin/plugin.json`. Sign in when the host asks. The plugin ships no user, folder, or token of its own.

## Tips for Best Results

**For queries:**
- Be specific about time ranges and segments when possible
- If you know the cube name, mention it to speed up model selection
- The plugin respects all business rules defined in your Kyvos models

**For analysis:**
- Complex questions may be broken into multiple queries—this is intentional for accuracy
- All results are validated before presentation
- Ask follow-up questions to drill deeper into findings

**For visualizations:**
- Request "interactive" for hover tooltips and zoom capabilities
- Specify "presentation" for larger fonts and higher contrast
- Charts are saved as PNG files in your working directory

**For dashboards:**
- Dashboards are point-in-time snapshots (data embedded at creation time)
- Share the HTML file with anyone—no special software needed
- Request specific color schemes to match your brand

**For validation:**
- Run the `validate` skill before any high-stakes presentation
- Even quick analyses benefit from a methodology check
- Validation output can be shared alongside your analysis to build stakeholder confidence

## Skills

Every skill in the plugin:

| Skill | Description |
|-------|-------------|
| `analyze` | End-to-end answers to data questions, from quick lookups to formal reports |
| `discover` | Unsupervised scan of semantic models for non-obvious, validated insights |
| `validate` | Pre-share QA of an analysis with a three-level confidence rating |
| `sql-queries` | Natural language to SQL query generation for Kyvos semantic models |
| `anomaly-detector` | Statistical anomaly and outlier detection across multiple methods |
| `data-visualization` | Chart selection, visualization patterns, and design principles |
| `statistical-analysis` | Descriptive statistics, trend analysis, hypothesis testing, and interpretation |
| `interactive-dashboard-builder` | HTML/JavaScript dashboard construction with Chart.js and professional styling |
| `data-context-extractor` | Meta-skill for building domain-specific analytical capabilities from Kyvos cubes |

### sql-queries

Converts natural language questions into accurate Kyvos SQL queries. Discovers semantic models with `kyvos_get_aispace`, loads columns and `kyvos_query_generation_rules` with `kyvos_get_semantic_model`, then runs the query with `kyvos_execute_query`.

### anomaly-detector

Identifies statistical anomalies and outliers using multiple methods: Z-score (normally distributed data), IQR (robust to outliers), percentile filtering (extreme values), moving average deviation (time-series), and frequency analysis (categorical data). Never automatically removes anomalies—investigates and recommends appropriate handling.

### data-visualization

Creates publication-quality charts with Python (matplotlib, seaborn, plotly). Recommends chart types based on data relationships, applies design best practices (colorblind-friendly palettes, clear typography, accurate axes), and includes code patterns for common visualization needs. Emphasizes accessibility and honest data representation.

### statistical-analysis

Applies statistical methods for descriptive stats, trend analysis, and hypothesis testing. Focuses on practical interpretation: when to use mean vs. median, how to detect seasonality, understanding p-values and effect sizes. Includes critical thinking framework for avoiding common pitfalls (correlation vs. causation, Simpson's paradox, survivorship bias).

### interactive-dashboard-builder

Builds self-contained HTML dashboards with Chart.js visualizations, KPI cards, interactive filters, and sortable tables. All data embedded as JSON—no server required. Dashboards work offline and can be shared as a single HTML file.

### data-context-extractor

Meta-skill that extracts business context from Kyvos cubes to build domain-specific analytical capabilities. 

**Bootstrap mode** creates new domain skills by interviewing experts and documenting business logic. 
**Iteration mode** refines existing skills by adding missing context. Bridges the gap between technical schema and business terminology.
