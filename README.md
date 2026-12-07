# Qlik Advisor by Pupfish

**Expert Qlik engineering knowledge. Tested behavior. Better solutions.**

Qlik Advisor is an open-source AI plugin for Qlik Sense and Qlik Cloud. It equips Claude with specialized technical knowledge to design, build, troubleshoot, optimize and maintain Qlik solutions, from a single chart expression to an enterprise analytics deployment.

Built for developers, architects, administrators and business analysts, Qlik Advisor combines empirical Qlik engine testing, current product documentation and practical engineering guidance. It goes beyond generating syntax: it helps explain why solutions work, identify hidden errors, evaluate architectural alternatives and validate changes.

## Why Qlik Advisor?

General-purpose AI already knows a great deal about Qlik. The difficulty is that Qlik's associative engine, expression evaluation and script execution have subtle rules that AI models do not always understand. A reload can succeed while duplicating facts, and an expression can return a plausible number while silently ignoring a selection.

Qlik Advisor is designed to address these problems through:

- **Tested engine knowledge:** detailed findings from controlled experiments in Qlik Cloud, including behavior that documentation does not fully explain.
- **Root cause analysis:** diagnose incorrect results, rather than merely substitute alternative syntax.
- **Architectural reasoning:** compare approaches, explain trade-offs and recommend solutions appropriate to the application and its requirements.
- **Production-oriented guidance:** consider data integrity, performance, security, maintainability and the downstream effects of changes.
- **Current product knowledge:** consult Qlik's documentation when features, APIs, permissions or limitations change.

## What it can do

### Data engineering and architecture

Write, review and optimize Qlik load scripts and associative data models. Design QVD architectures, incremental loads, extraction and transformation pipelines, fact and dimension models, calendars and composite keys. Diagnose synthetic keys, circular references, duplicated records, date and dual-value problems, reload failures and unexpected memory consumption. Design Section Access and plan validation and regression checks for existing applications.

### Expressions and advanced analytics

Create and troubleshoot chart expressions, calculated dimensions, master measures and key performance indicators. Work with set analysis, inner and outer sets, alternate states, dollar-sign expansion, Aggr(), TOTAL, inter-record functions, rankings, rolling windows, running totals and period-over-period comparisons. Investigate incorrect totals, missing values, unexpected selection behavior and calculations that silently produce misleading results.

### Application development and visualization

Design dashboards around business use cases, select appropriate charts, improve sheet layouts and navigation, configure tables, filters, sorting, colors, themes and bookmarks, and manage master items and extensions. Review existing applications for usability, consistency and maintainability.

### Qlik Cloud administration and automation

Advise on tenant configuration, spaces, publishing, roles and permissions, identity providers, OAuth clients, API keys, reload tasks and application ownership. Work with Qlik's REST APIs, qlik-cli, Qlik Automate and on-demand applications. Diagnose failures associated with task ownership and permission changes.

### Qlik Answers and AI features

Prepare applications for AI-powered analytics and diagnose inaccurate or missing answers. Review master measure compatibility, indexing, visibility, Section Access, descriptions, synonyms, business glossaries and custom skills in Qlik Answers. Assess AI readiness and advise on Discovery Agent, Qlik Predict, time-series forecasting, data quality, trust scores and governed data products.

### Enterprise migration and modernization

Plan migrations from QlikView and client-managed Qlik Sense to Qlik Cloud. Assess script compatibility, application dependencies, security, reload orchestration and publishing workflows. Evaluate data integration options, including Qlik Data Gateway, Replicate and Qlik Talend Cloud.

## Measured improvements in AI accuracy

Qlik Advisor was evaluated on 21 difficult Qlik problems drawn from recent Qlik Community questions. None of the problems was used to develop the skills. Each correct answer was confirmed in Qlik Cloud, each problem was run three times per model and condition, and Claude Opus graded answers against a written answer key.

| Claude model | Claude alone | With Qlik Advisor | Improvement |
|---|---:|---:|---:|
| Haiku | 13% | 49% | +36 percentage points |
| Sonnet | 25% | 65% | +40 percentage points |
| Opus | 10% | 68% | +58 percentage points |
| Fable | 67% | 86% | +19 percentage points |

On every model, the gain on difficult problems is larger than chance would explain.

A separate benchmark of 134 everyday Qlik questions showed smaller improvements:

| Claude model | Claude alone | With Qlik Advisor | Improvement |
|---|---:|---:|---:|
| Haiku | 56% | 65% | +9 percentage points |
| Sonnet | 77% | 86% | +9 percentage points |
| Opus | 91% | 90% | -1 percentage point |

These results suggest that Qlik Advisor delivers its greatest value when questions involve subtle engine behavior, complex calculations or difficult technical problems, rather than straightforward questions that a capable model already answers well.

Tests ran in Claude Code at its default effort between November 24 and December 3, 2026. These are benchmark results, not guarantees of accuracy on every question or model.

## Try asking

You do not need special commands or prompt templates. Ask in plain language, paste a script or expression, or provide relevant application details.

- "My reload succeeds, but sales totals increased after I added a left join. Find the cause."
- "Add a prior-year measure to my monthly sales chart that respects product selections."
- "Review this incremental QVD load for duplicate records, updates and deleted records."
- "My application exceeds its memory limit during reload. How should I diagnose and reduce the peak?"
- "Why does Qlik Answers return the same master measure value regardless of the filter in my question?"
- "Review this dashboard for usability and consistency."
- "Help me plan a migration of our Qlik Sense on Windows applications and reload tasks to Qlik Cloud."

## How it works

Qlik Advisor consists of five specialized skills supported by detailed technical references:

| Skill | Focus |
|---|---|
| Qlik load scripts and data models | Data engineering, associative modeling, security and performance |
| Qlik expressions and set analysis | Calculation semantics, selections and advanced analytics |
| Qlik sheets and charts | Visualization, application design and user experience |
| Qlik Cloud administration | Tenant management, automation, APIs and migration |
| Qlik Answers and AI features | AI readiness, semantic definitions, forecasting and governance |

Claude selects the relevant skills automatically. The guidance includes tested engine behavior, worked examples, troubleshooting methods and references to official Qlik documentation.

The plugin works without access to a Qlik tenant. When available, web search, file access, the Qlik MCP server and qlik-cli can support deeper analysis, inspection and validation. These tools must be configured separately and remain subject to their own permissions and limits.

The plugin itself is text only. It installs no programs, hooks or servers. It does not automatically connect to your Qlik environment or guarantee that generated code has been tested against your application. Review and validate changes before deploying them to production.

## Install

### From the Claude desktop app

1. In the left sidebar under **Personal plugins**, click the **+** button.
2. Choose **Create plugin**, then **Add marketplace**.
3. In the URL field, enter `Pupfish-LLC/claude-plugins`, then click **Sync**.
4. Click the **+** button again and choose **Browse plugins**.
5. Find **Qlik Advisor by Pupfish** and install it.

### From the command line (Claude Code)

1. Add the Pupfish plugin marketplace, if you haven't already:

   ```
   /plugin marketplace add Pupfish-LLC/claude-plugins
   ```

2. Install the plugin:

   ```
   /plugin install qlik-advisor@pupfish
   ```

Updates from the Pupfish marketplace aren't automatic. To turn them on, open `/plugin`, go to the **Marketplaces** tab, select `pupfish` and select **Enable auto-update**.

### In ChatGPT

Qlik Advisor also works in ChatGPT as a personal plugin.

1. Download [qlik-advisor-chatgpt.zip](https://github.com/Pupfish-LLC/qlik-advisor/releases/latest/download/qlik-advisor-chatgpt.zip) from the latest release.
2. In ChatGPT on the web, open **Plugins** and choose **Personal**.
3. Click **Add** and upload the ZIP.

Whether you can upload your own plugins depends on your ChatGPT plan, and in a company workspace on your admin's settings. It doesn't update on its own: when a new version comes out, download the ZIP again and upload it.

## Help and feedback

For questions, problems and suggestions, [open a GitHub issue](https://github.com/Pupfish-LLC/qlik-advisor/issues). Reports of incorrect answers or unexpected Qlik behavior are especially helpful. Include the expected result, actual result, Qlik platform and version where relevant, and a small reproducible example using fictional data.

Issues are public. Do not include confidential data, credentials, proprietary scripts or sensitive application details.

## License

Qlik Advisor by Pupfish is released under Apache-2.0 so any Qlik developer or team can use and adapt it freely, as long as the credit to Pupfish Analytics travels with every copy. The LICENSE file has the full terms, and the NOTICE file says how to credit the work if you reuse any of it.

## Author

Built by [Pupfish Analytics](https://pupfish.io). Part of the [Pupfish Claude Marketplace](https://github.com/Pupfish-LLC/claude-plugins).

Qlik Advisor by Pupfish is an independent product made by Pupfish. It is not affiliated with, sponsored by or endorsed by QlikTech International AB. Qlik, Qlik Sense, Qlik Cloud and Qlik Answers are trademarks of QlikTech International AB. It is not made or endorsed by Anthropic.
