# Qlik Advisor by Pupfish

**Your expert technical advisor for Qlik Sense and Qlik Cloud.**

Qlik Advisor is a free, open-source AI plugin for Claude and ChatGPT that brings specialized Qlik expertise directly into your AI assistant. It helps developers, architects, administrators and business analysts design, build, troubleshoot, optimize and maintain Qlik Sense and Qlik Cloud solutions, from a single chart expression to an enterprise analytics platform.

Built on extensive Qlik Cloud engine testing, official product documentation and practical engineering experience, Qlik Advisor goes beyond generating code. It helps identify hidden errors, explain why solutions work, evaluate architectural alternatives and validate changes.

[Install for Claude](#claude) · [Download for ChatGPT](https://github.com/Pupfish-LLC/qlik-advisor/releases/latest/download/qlik-advisor-chatgpt.zip) · [Product website](https://pupfish.io/qlik-advisor)

Free and open source under the Apache License 2.0. No Qlik connection required.

## Coming from the Qlik Advisor GPT?

OpenAI retires custom GPTs on December 11, 2026. Qlik Advisor continues as a plugin, rebuilt from the ground up and tested against challenging Qlik problems. Existing GPT conversations remain accessible, subject to ChatGPT's conversation retention settings and workspace policies.

- **ChatGPT:** Download and install the plugin using the [instructions below](#chatgpt).
- **Claude:** Install Qlik Advisor from the [Pupfish marketplace](#claude).

For account-specific retirement dates and migration details, see OpenAI's [Custom GPT retirement and migration FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq).

## Measured improvements in AI accuracy

Qlik Advisor was evaluated on 21 difficult Qlik problems based on recent Qlik Community questions. None of these problems was used to develop the skills, and each correct answer was confirmed in Qlik Cloud. Each problem was run three times on each model with and without the plugin. Claude Opus graded the answers against a written answer key.

### Difficult Qlik problems

| Claude model | Without Qlik Advisor | With Qlik Advisor | Improvement |
| :--- | ---: | ---: | ---: |
| Haiku | 13% | 49% | +36 percentage points |
| Sonnet | 25% | 65% | +40 percentage points |
| Opus | 10% | 68% | +58 percentage points |
| Fable | 67% | 86% | +19 percentage points |

**All four models improved on the difficult-question benchmark.** Opus showed the largest gain of any model. On every model, the gain is larger than chance would explain.

### Everyday Qlik questions

A separate benchmark of 134 everyday Qlik questions showed smaller gains:

| Claude model | Without Qlik Advisor | With Qlik Advisor | Improvement |
| :--- | ---: | ---: | ---: |
| Haiku | 56% | 65% | +9 percentage points |
| Sonnet | 77% | 86% | +9 percentage points |
| Opus | 91% | 90% | −1 percentage point |

These results suggest that Qlik Advisor delivers its greatest value on problems involving subtle engine behavior, complex calculations and difficult technical decisions, rather than straightforward questions that a capable model already answers well.

Tests ran in Claude Code at its default effort between November 24 and December 3, 2026. The results are specific to the evaluated Claude models, questions and grading method; they are not guarantees of accuracy on other tasks. Comparable ChatGPT benchmark results are not presented here.

## Built on testing, not just documentation

General-purpose AI already knows a great deal about Qlik. The challenge is that Qlik's associative engine, expression evaluation and script execution have subtle rules that AI models do not always understand. A reload can succeed while duplicating facts, an expression can return a plausible number while silently ignoring a selection, and an application can pass an AI readiness assessment while still producing incorrect answers.

Qlik Advisor addresses these problems through:

- **Tested engine knowledge.** Detailed findings from controlled experiments in Qlik Cloud, including behaviors not fully explained in official documentation.
- **Root cause analysis.** Investigate why a calculation, reload, data model or AI-generated answer is wrong rather than merely proposing different syntax.
- **Architectural reasoning.** Compare alternative approaches, explain trade-offs and recommend solutions appropriate to the application's requirements.
- **Production-oriented guidance.** Consider data integrity, security, scalability, memory, maintainability and downstream effects before recommending changes.
- **Current product knowledge.** Consult official Qlik documentation when features, APIs, permissions or limitations change, where web access is available.
- **Validation and regression prevention.** Recommend checks that distinguish a successful execution from a correct result, and verify changes against existing behavior when possible.

The goal is more reliable Qlik engineering guidance, not simply more Qlik code.

## What Qlik Advisor can do

### Data engineering and architecture

Write, review and optimize load scripts and associative data models. Design QVD architectures, incremental loads, extraction and transformation pipelines, fact and dimension models, calendars and composite keys. Diagnose synthetic keys, circular references, duplicated records, date and dual-value problems, reload failures and unexpected memory consumption. Design Section Access, investigate data reduction behavior and develop data integrity and regression checks.

### Expressions and advanced analytics

Develop and troubleshoot chart expressions, calculated dimensions, master measures and key performance indicators. Work with set analysis, inner and outer sets, alternate states, dollar-sign expansion, `Aggr()`, `TOTAL`, inter-record functions, rankings, running totals, rolling windows and period-over-period comparisons. Investigate incorrect totals, missing values, unexpected selection behavior and calculations that silently produce misleading results.

### Application development and visualization

Design dashboards around business use cases, choose appropriate charts, improve sheet layouts and navigation, configure tables, filters, sorting, colors, themes and bookmarks, and manage master items and extensions. Review existing applications for usability, consistency and maintainability, including the details that make an application intuitive to its business users.

### Qlik Cloud administration and automation

Advise on tenant configuration, spaces, publishing, roles and permissions, identity providers, OAuth clients, API keys, reload tasks, application ownership and operational monitoring. Work with REST APIs, qlik-cli, Qlik Automate and on-demand applications. Diagnose problems associated with task ownership, permission changes and reloads that report success despite stale data.

### Qlik Answers and artificial intelligence

Prepare applications for AI-powered analytics and diagnose inaccurate or missing answers. Review master measure compatibility, indexing, field visibility, Section Access, descriptions, synonyms, business glossaries and custom skills in Qlik Answers. Assess AI readiness, plan transitions from Insight Advisor, and evaluate Discovery Agent, Qlik Predict, time-series forecasting, data quality, trust scores and governed data products.

### Enterprise migration and modernization

Plan migrations from QlikView and client-managed Qlik Sense to Qlik Cloud. Assess script compatibility, application dependencies, security, reload orchestration and publishing workflows. Evaluate data integration options, including Qlik Data Gateway, Qlik Replicate and Qlik Talend Cloud. Review lineage and the potential impact of changes on dependent applications.

## Try asking Qlik Advisor

No special commands or prompt templates are required. Ask in plain language, paste a script or expression, or provide relevant application details. Qlik Advisor adapts its guidance to your experience and the complexity of the problem.

| Area | Example question |
| :--- | :--- |
| Data integrity | My reload succeeds, but sales totals increased after I added a left join. Find the cause. |
| Set analysis | Add a prior-year measure to my monthly sales chart that respects product selections. |
| Data architecture | Help me design an enterprise QVD architecture with incremental loads, updates and deletes. |
| Performance | My application exceeds its memory limit during reload. How should I diagnose and reduce the peak? |
| Security | Review my Section Access design and identify risks before I publish the application. |
| Visualization | Review this dashboard for usability, navigation and consistency. |
| Cloud administration | My scheduled reload reports success, but the published application still contains old data. What should I check? |
| Qlik Answers | Why does Qlik Answers return the same master measure value regardless of the filter in my question? |
| AI readiness | Review my application for Qlik Answers readiness, including the master measures and business definitions. |
| Migration | Help me plan a migration of our Qlik Sense on Windows applications and reload tasks to Qlik Cloud. |

## How it works

Qlik Advisor consists of five specialized skills supported by 23 technical reference files. Together, they cover the analytics application lifecycle, from data ingestion and modeling to visualization, operations and AI enablement.

| Skill | Focus |
| :--- | :--- |
| Qlik load scripts and data models | Data engineering, associative modeling, QVDs, security and performance |
| Qlik expressions and set analysis | Calculation semantics, selections and advanced analytics |
| Qlik sheets and charts | Visualization, application design and user experience |
| Qlik Cloud administration | Tenant management, automation, APIs and migration |
| Qlik Answers and AI features | AI readiness, semantic definitions, forecasting and governance |

The AI assistant selects the relevant skills based on your question. The skills contain tested engine behavior, worked examples, troubleshooting methods and references to official Qlik documentation.

Qlik Advisor works with the conversation alone. When available, web search, file access, the Qlik MCP server and qlik-cli can support deeper analysis, application inspection and validation. These tools are configured separately and remain subject to their own access permissions, limits and costs.

## Installation

### Claude

#### Claude desktop app

1. In the left sidebar under **Personal plugins**, click the **+** button.
2. Choose **Create plugin**, then **Add marketplace**.
3. In the URL field, enter `Pupfish-LLC/claude-plugins`, then click **Sync**.
4. Click the **+** button again and choose **Browse plugins**.
5. Find **Qlik Advisor by Pupfish** and install it.

#### Claude Code

Add the Pupfish marketplace if you have not already done so:

```text
/plugin marketplace add Pupfish-LLC/claude-plugins
```

Install Qlik Advisor:

```text
/plugin install qlik-advisor@pupfish
```

**Updating:** Marketplace updates are not automatic unless enabled. To enable them, open `/plugin`, go to the **Marketplaces** tab, select `pupfish` and select **Enable auto-update**.

### ChatGPT

1. [Download the latest ChatGPT plugin ZIP](https://github.com/Pupfish-LLC/qlik-advisor/releases/latest/download/qlik-advisor-chatgpt.zip) (`qlik-advisor-chatgpt.zip`). Keep the file zipped.
2. In ChatGPT on the web, open **Plugins** and select **Personal**.
3. Select **Add** and upload the ZIP when the upload option is available.
4. Once installed, ask a Qlik question. You can also explicitly select Qlik Advisor in the conversation where supported.

Personal plugin uploads depend on your ChatGPT plan and account permissions. Managed workspaces may require administrator approval or installation through the Admin console. If the upload option is missing, consult your workspace administrator or OpenAI's [Plugins in ChatGPT documentation](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt).

**Updating:** Download the latest ZIP when a new version is released. Open the installed plugin's details and select **Upload new version** if available and permitted. Manually uploaded plugins do not automatically receive Pupfish releases.

For the latest distribution information, visit the [Qlik Advisor product page](https://pupfish.io/qlik-advisor).

## Security, privacy and limitations

Qlik Advisor is a text-only plugin consisting of specialized instructions and technical reference material. It installs no executable programs, hooks or servers. The plugin itself does not require Qlik credentials, establish a connection to your Qlik environment or send your information to Pupfish.

If you separately configure tools such as the Qlik MCP server or qlik-cli, your AI assistant may use those tools within the permissions you grant. Your AI platform's privacy policies, security settings, tool permissions and organizational policies continue to apply. Follow your organization's rules before sharing production scripts, data, credentials or other sensitive information with an AI assistant.

The source material is available for inspection under an open-source license. Qlik Advisor is designed to improve the quality of AI guidance, but it cannot guarantee correctness. Engine behaviors tested during development are not the same as tests against your own application. Verify generated code, security rules and material changes in a suitable environment before deploying to production.

## Help and feedback

Qlik Advisor is freely available under the Apache 2.0 license. If you find it useful, consider starring the repository, sharing it with the Qlik community or contributing your findings to help improve it.

Have a question, found an incorrect answer or want to suggest an improvement? [Open a GitHub issue](https://github.com/Pupfish-LLC/qlik-advisor/issues).

Reports of unexpected Qlik behavior are especially helpful. Include the expected result, the actual result, the relevant Qlik product and version, and a small reproducible example using fictional data where possible.

Issues are public. Do not include confidential data, credentials, proprietary scripts or sensitive application details.

## License

Qlik Advisor by Pupfish is released under Apache-2.0 so any Qlik developer or team can use and adapt it freely, as long as the credit to Pupfish Analytics travels with every copy. The [LICENSE](LICENSE) file has the full terms, and the [NOTICE](NOTICE) file says how to credit the work if you reuse any of it.

## About Pupfish

Built by [Pupfish Analytics](https://pupfish.io), an independent analytics consulting company specializing in Qlik solutions, and distributed through the [Pupfish Claude Marketplace](https://github.com/Pupfish-LLC/claude-plugins) and ChatGPT plugin releases.

Qlik Advisor by Pupfish is an independent product. It is not affiliated with, sponsored by or endorsed by QlikTech International AB, Anthropic or OpenAI. Qlik, Qlik Sense, Qlik Cloud and Qlik Answers are trademarks of QlikTech International AB.
