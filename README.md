# Qlik Advisor by Pupfish

**Expert Qlik guidance for ChatGPT and Claude.**

Qlik Advisor is a free, open-source AI plugin for Qlik Sense and Qlik Cloud. It brings specialized technical knowledge directly into your AI assistant, helping developers, architects, administrators and analysts design, build, troubleshoot, optimize and maintain Qlik solutions, from a single chart expression to an enterprise analytics platform.

Developed by [Pupfish](https://pupfish.io), Qlik Advisor combines extensive Qlik engine testing, official product documentation and professional consulting experience to improve the accuracy and reliability of AI-assisted Qlik engineering.

[Install for ChatGPT](#chatgpt) · [Install for Claude](#claude) · [Product website](https://pupfish.io/qlik-advisor)

Free and open source · Apache 2.0 · No Qlik connection required

> **Coming from the Qlik Advisor GPT?** OpenAI retired custom GPTs on December 11, 2026. Qlik Advisor continues as a plugin for ChatGPT and Claude, rebuilt from the ground up and now listed in ChatGPT's plugin directory. See the [installation instructions](#installation) and OpenAI's [migration FAQ](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq) for account-specific details.

## Measured improvements in AI accuracy

Qlik Advisor was evaluated on difficult Qlik problems drawn from Qlik Community questions, Qlik's help pages and behavior found by testing in Qlik Cloud. Test problems were selected based on whether Opus without the plugin failed them in trial runs, which is why the scores without the plugin are low. No problem or its answer was shown to any agent writing the plugin, so as to avoid tuning the plugin to the test. Each expected answer was checked against Qlik's documentation or a test in Qlik Cloud.

### Difficult Qlik questions

| Claude model | Version tested | Questions | Without Qlik Advisor | With Qlik Advisor | Improvement |
| :--- | :--- | ---: | ---: | ---: | ---: |
| Haiku | 1.3.0 | 45 | 21% | 46% | **+24 pp** |
| Sonnet | 1.3.0 | 45 | 21% | 76% | **+54 pp** |
| Opus | 1.3.0 | 45 | 4% | 70% | **+67 pp** |
| Fable | 1.0.0 | 21 | 67% | 86% | **+19 pp** |

### Everyday Qlik questions

A separate benchmark of 134 everyday Qlik questions, run on version 1.0.0, showed smaller gains.

| Claude model | Without Qlik Advisor | With Qlik Advisor | Improvement |
| :--- | ---: | ---: | ---: |
| Haiku | 56% | 65% | **+9 pp** |
| Sonnet | 77% | 86% | **+9 pp** |
| Opus | 91% | 90% | **−1 pp** |

The results suggest that Qlik Advisor is most valuable when problems involve subtle engine behavior, complex calculations or difficult technical decisions, rather than questions a capable model already answers well.

**Methodology:** Each difficult question was run three times per model, with and without the plugin. Claude Opus graded responses against a written answer key. Tests ran in Claude Code at its default effort, on version 1.0.0 between November 24 and December 3, 2026, and on version 1.3.0 on December 19 and 20, 2026. Results are specific to the evaluated models, questions and grading method. Comparable ChatGPT benchmark results are not yet presented. Improvements are expressed in percentage points (pp).

## Capabilities

- **Data engineering and architecture:** Load scripts, associative data models, QVD architectures, incremental loads, data pipelines, calendars, Section Access and memory optimization. Diagnose reload failures, synthetic keys, circular references and data integrity issues.
- **Expressions and advanced analytics:** Set analysis, master measures, calculated dimensions, aggregation logic, rankings, running totals, rolling calculations and period-over-period comparisons. Resolve incorrect totals and unexpected selection behavior.
- **Application development and visualization:** Dashboard design, chart selection, sheet layouts, navigation, tables, filters, themes, bookmarks, master items and extensions. Improve usability, consistency and maintainability.
- **Qlik Cloud administration and automation:** Spaces, publishing, permissions, identity providers, reload tasks, application ownership, REST APIs, qlik-cli, Qlik Automate and on-demand applications.
- **Qlik Answers and AI:** AI readiness assessments, answer accuracy, master measure compatibility, descriptions, synonyms, business glossaries, Discovery Agent, Qlik Predict, forecasting, data quality and governed data products.
- **Enterprise migration and modernization:** Migrations from QlikView and client-managed Qlik Sense to Qlik Cloud, including compatibility, dependencies, security, reload orchestration and data integration options.

## Built on testing, not just documentation

Qlik's associative engine has subtle rules that general-purpose AI models do not always understand. A reload can succeed while duplicating facts, and an expression can return a plausible result while silently ignoring selections.

Qlik Advisor incorporates tested engine behavior, diagnostic methods and engineering practices to help your AI assistant:

- Identify errors that do not generate error messages and diagnose their underlying causes.
- Evaluate architectural alternatives and explain their trade-offs.
- Consider data integrity, security, performance and downstream consequences before recommending changes.
- Recommend validation and regression checks to distinguish successful execution from correct results.
- Consult current Qlik documentation when product capabilities change and web access is available.

Five specialized skills, supported by detailed technical references, cover load scripts and data models, expressions and set analysis, sheets and charts, Qlik Cloud administration, and Qlik Answers and AI features. Your assistant selects the relevant skills based on the task.

## Try asking Qlik Advisor

No special commands or prompt templates are required. Ask in plain language, paste a script or expression, or provide relevant application details.

- My reload succeeds, but sales totals increased after I added a left join. Find the cause.
- Add a prior-year measure to my monthly sales chart that respects product selections.
- Review this incremental QVD load for duplicates, updates and deleted records.
- My application exceeds its memory limit during reload. How should I diagnose and reduce the peak?
- Review my application for Qlik Answers readiness, including master measures and business definitions.
- Help me plan a migration from Qlik Sense on Windows to Qlik Cloud.
- In Claude Code: build an incremental QVD pipeline from these source tables, with a master calendar and validation checks.

## Installation

### ChatGPT

Qlik Advisor is listed in ChatGPT's plugin directory, reviewed and approved by OpenAI.

1. In ChatGPT, select **Plugins** in the sidebar, or go straight to [Qlik Advisor's listing](https://chatgpt.com/plugins/plugins_6b15fc4d6e8c819182e98eccc629139c).
2. If you came through the sidebar, search for **Qlik Advisor by Pupfish** and select it.
3. Select **Connect**.
4. Ask any Qlik question. ChatGPT uses Qlik Advisor when it's relevant, and you can also mention it with **@** to use it for a specific request.

In Enterprise and Edu workspaces, new plugins are turned off by default. If Qlik Advisor doesn't appear or shows **Disabled by admin**, ask your workspace administrator to make it available. OpenAI's [Plugins in ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt) covers plan and workspace details.

**Uploaded the ZIP earlier?** A manually uploaded copy doesn't receive new releases. Remove it from your installed plugins and connect the directory version, which is the one Pupfish keeps current.

**Manual install:** each [GitHub release](https://github.com/Pupfish-LLC/qlik-advisor/releases/latest) still includes the ChatGPT plugin ZIP for workspace administrators and anyone who prefers to upload a copy under **Plugins**, then **Personal**, then **Add**. A manual copy has to be replaced by hand with each release.

### Claude

#### Claude desktop app

1. Select **+** next to **Personal plugins** in the sidebar.
2. Select **Create plugin**, then **Add marketplace**.
3. Enter `Pupfish-LLC/claude-plugins` and select **Sync**.
4. Select **+** again and choose **Browse plugins**.
5. Find **Qlik Advisor by Pupfish** and install it.

#### Claude Code

Add the Pupfish marketplace:

```text
/plugin marketplace add Pupfish-LLC/claude-plugins
```

Install Qlik Advisor:

```text
/plugin install qlik-advisor@pupfish
```

**Updating:** To receive updates automatically, open `/plugin`, navigate to the **Marketplaces** tab, select `pupfish` and select **Enable auto-update**.

## Security, privacy and limitations

Qlik Advisor consists entirely of specialized instructions and technical reference material. It installs no executable programs, hooks or servers, requires no Qlik credentials, and does not itself connect to your Qlik environment or send information to Pupfish.

When separately configured, tools such as the Qlik MCP server, qlik-cli, file access and web search can support deeper analysis and validation. Your AI platform's privacy policies, tool permissions and organizational security policies continue to apply.

Qlik Advisor improves technical guidance but cannot guarantee correctness. Tests conducted during development are not tests against your own application. Review generated code, security rules and material changes before deploying them to production.

## About Pupfish

[Pupfish](https://pupfish.io) is an independent consulting practice specializing in enterprise Qlik architecture, development and analytics engineering.

Qlik Advisor grew out of our own consulting work and research into Qlik engine behavior and the practical use of AI in analytics engineering. We share it freely to advance the Qlik community and improve the standard of AI-assisted development.

Pupfish helps enterprises and consulting partners solve complex Qlik challenges, modernize analytics platforms and adopt effective AI-assisted engineering practices.

[Learn more about Pupfish](https://pupfish.io) · [Consulting partner support](https://pupfish.io/solutions/consulting-partner)

## Help and feedback

Found an incorrect answer or have a suggestion? [Open a GitHub issue](https://github.com/Pupfish-LLC/qlik-advisor/issues). Include the expected and actual results, relevant Qlik product and version, and a small reproducible example using fictional data where possible. Do not include confidential information in public issues.

If Qlik Advisor is useful to you, consider starring the repository, sharing it with the Qlik community or contributing your technical findings.

## License

Copyright 2026 Pupfish, LLC.

Qlik Advisor by Pupfish is released under Apache-2.0 so any Qlik developer or team can use and adapt it freely, as long as the credit to Pupfish, LLC travels with every copy. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for the full terms and attribution requirements.

Qlik Advisor by Pupfish is an independent product and is not affiliated with, sponsored by or endorsed by QlikTech International AB, OpenAI or Anthropic. Qlik, Qlik Sense, Qlik Cloud and Qlik Answers are trademarks of QlikTech International AB.
