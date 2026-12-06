# Qlik Advisor by Pupfish

> **Make Claude better at Qlik.** Five skills that give Claude the Qlik knowledge it's missing, checked against Qlik's documentation and tested in Qlik Cloud.

## What it does

Claude already knows a lot about Qlik. Where it goes wrong is in the details, and Qlik often gives no error when a detail is wrong. With this plugin, Claude can help you:

- **Write and fix load scripts and data models.** QVD files, incremental loads, joins and mapping tables, calendars and dates, reload errors, synthetic keys, section access and app memory. It also helps move QlikView and Qlik Sense on Windows scripts to Qlik Cloud.
- **Write and debug expressions and set analysis.** Measures, key performance indicators and master measures, Aggr(), TOTAL, dollar-sign expansion, and measures that return 0, give the wrong total or ignore selections.
- **Design and build sheets and charts.** Chart choice, layout, tables, filter panes, sorting, colors, master items, bookmarks, themes and extensions.
- **Administer Qlik Cloud.** Reload tasks, spaces and publishing, users and sign-in, OAuth clients and API keys, the REST APIs, qlik-cli and Qlik Automate.
- **Get apps ready for Qlik Answers.** Master item descriptions, synonyms, glossaries, moving from Insight Advisor, Qlik Predict and data products.

It helps with a one-line question as much as with a full app build or a review. Ask in plain words, and Claude picks the right skill on its own.

For features newer than its training, Claude checks Qlik's current documentation. If your session has the Qlik MCP server (Qlik's connection for AI assistants) or qlik-cli (Qlik's command-line tool), Claude can also test a result when the syntax or the outcome is uncertain. The plugin itself is text only. It installs no programs, hooks or servers.

## How we know it works

We gave Claude 21 hard Qlik problems based on recent Qlik Community questions. None of them was used to write the skills, and each right answer was confirmed in Qlik Cloud. Each problem ran three times on each model, and Claude Opus graded every answer against a written answer key.

| Claude model | Claude alone | With Qlik Advisor by Pupfish |
|---|---|---|
| Haiku | 13% | 49% |
| Sonnet | 25% | 65% |
| Opus | 10% | 68% |
| Fable | 67% | 86% |

On every model the gain is larger than chance would explain. On 134 everyday Qlik questions the gain is smaller. Haiku went from 56 to 65 percent and Sonnet from 77 to 86 percent. Opus scored 90 percent with the plugin and 91 percent without.

The tests ran in Claude Code at its default effort, between 2026-11-24 and 2026-12-03.

## Install

### From the Claude desktop app

1. In the left sidebar under **Personal plugins**, click the **+** button.
2. Choose **Create plugin**, then **Add marketplace**.
3. In the URL field, enter `Pupfish-LLC/claude-plugins`, then click **Sync**.
4. Click the **+** button again and choose **Browse plugins**.
5. Find **Qlik Advisor by Pupfish** and install it.

### From the command line

1. Add the Pupfish plugin marketplace, if you haven't already:

   ```
   /plugin marketplace add Pupfish-LLC/claude-plugins
   ```

2. Install the plugin:

   ```
   /plugin install qlik-advisor@pupfish
   ```

Updates from the Pupfish marketplace aren't automatic. To turn them on, open `/plugin`, go to the **Marketplaces** tab, select `pupfish` and select **Enable auto-update**.

## Help and feedback

For questions, problems and suggestions, open an issue at https://github.com/Pupfish-LLC/qlik-advisor/issues. Issues are public, so leave out your company's data, field names and scripts. A small made-up example that shows the problem helps most.

## License

Qlik Advisor by Pupfish is released under Apache-2.0 so any Qlik developer or team can use and adapt it freely, as long as the credit to Pupfish Analytics travels with every copy. The LICENSE file has the full terms, and the NOTICE file says how to credit the work if you reuse any of it.

## Author

Built by [Pupfish Analytics](https://pupfish.io). Part of the [Pupfish Claude Marketplace](https://github.com/Pupfish-LLC/claude-plugins).

Qlik Advisor by Pupfish is an independent product made by Pupfish. It is not affiliated with, sponsored by or endorsed by QlikTech International AB. Qlik, Qlik Sense, Qlik Cloud and Qlik Answers are trademarks of QlikTech International AB. It is not made or endorsed by Anthropic.
