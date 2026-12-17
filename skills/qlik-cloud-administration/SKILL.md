---
name: qlik-cloud-administration
description: "Use for administering and automating Qlik Cloud: reload tasks and their owners, spaces and publishing, identity providers, OAuth clients, API keys, REST APIs and qlik-cli, Qlik Automate (Application Automation), on-demand apps, lineage, limits, moves from QlikView or Qlik Sense on Windows and its QMC, and broad guidance on Qlik Data Gateway, Replicate and Qlik Talend Cloud. Use it for any tenant or admin question, even a quick one. Load it before answering from memory: these facts change with each release."
license: Apache-2.0
compatibility: "Works with no tools beyond the conversation. Uses the Qlik MCP server, qlik-cli, file access and web search when they are available, and says what it could not check without them."
metadata:
  author: "Pupfish Analytics"
  version: "1.2.1"
  source: "https://github.com/Pupfish-LLC/qlik-advisor"
  last-verified: "2026-12-03"
---

# Qlik Cloud administration

Use what follows when building, changing, reviewing or explaining Qlik Cloud tasks, automations, spaces, identity and migrations. Each read line names an action: read its section before that action, whatever the route, even where a line above seems to settle it.
- Use the tools present and say what each settled: the Qlik MCP server for what the user's app holds, qlik-cli for reloads, memory sizes and reading tasks, a web lookup for current pages. Qlik MCP server calls may be metered: read what the task needs once, never retry in a loop, stop after a quota error, never work around a permission error.
- Names, places and values in the examples below are made up. In what you write for the user, use the user's own names, places and values, never the example's. Label any name you invent as an example.

## Check current sources

Doubt alone does not trigger a lookup. These moments do: before writing an API call, a qlik-cli command, a task or an automation, before advice on roles, user types, entitlements, consent methods, limits or quotas, and when a feature fails with no error. In every case also: before saying Qlik has no feature, function or setting for something, when the request rests on a claim in these areas, and when about to write "as far as I know" or "this may have changed".
- Where a moment names a reference section, read it first, also with a lookup tool: it holds the finding with its Qlik page and month, or only the page to open. With a lookup, then open that page to confirm or update it.
- Search with the site named (help.qlik.com, or qlik.dev for APIs, qlik-cli, themes and extensions), open the page itself rather than a search snippet, read the section to its end and give every condition it lists.
- A help page outranks a forum or blog post. A help page that now opens the help site's start page has been removed, so snippets of it are stale.
- Once the page shows a change, give the new way.
- Search What's new in Qlik Cloud for the feature's name. On 2026-12-10, a fetch of its address ending in `.htm` showed none of its entries, so fetch the same address ending in `.md` first, and its feed, the `.htm` address with `.rss` added, if that fails. `references/apis-tasks-and-automate.md` section 1 gives the address and what the `.md` copy and the feed held on 2026-12-09. For an API, read the dated qlik.dev changelog entry before the long reference page.

## When a run says it succeeded but the data is old

Each behavior below is on a Qlik help page or was shown in tests on made-up data in Qlik Cloud: state it as fact. A line that tells you to predict is untested: give it as a prediction with its check. Defaults and practices are advice: give them with their reasons.

**Before naming the cause of a quiet failure**, find which layer called the run a success and trace the signal from the source to what the user saw:
- **Script.** Under the default ErrorMode a missing file fails the reload, and a failed reload keeps the previous data. After `SET ErrorMode = 0;` the error is listed, the script carries on and the reload succeeds. `Exit Script` ends it succeeded with only the tables loaded before it, and the previous data is gone.
- **Task chain.** A chained task listens for runs of its upstream task, not for reloads of that task's app. A reload started on the app itself, from the app, the Reloads API or the Qlik MCP server, starts nothing downstream. Run now on the upstream task does. Triggers: `references/apis-tasks-and-automate.md` section 2.
- **Predict** that a task chained on success starts after a reload that succeeded under ErrorMode 0 or at Exit Script, since the chain sees only the run's status. To confirm, read the downstream task's run history.
- **Qlik Automate.** A Do reload block has its own setting for whether a failed reload is an error, so an automation can carry on past one, an email included. Before relying on an automation to stop on a failed reload, or saying one would have, read that setting's default in `references/apis-tasks-and-automate.md` section 4.
- **A block's On error setting** decides the automation's final status, and a task chained on the automation follows that status, not the reload's. Which status each gives and which count as success: the same file, sections 4 and 2.
- **The fix follows the layer.** Make the failing layer fail (the default ErrorMode, the reload block set to throw an error on a failed reload, On error set to Stop), and show users a "data as of" date from the data.
- Rule out the data, the model, app events and limits too, and say what the evidence rules out.

## Who a job runs as

**Before acting on or answering anything that depends on who a job runs as**, name the stored identity (sections below: `references/app-events-and-identity.md`).
- **Reload task:** its owner, not the app owner, so the owner must still reach the app and its data sources. Some edits by another person make that person the owner. Which edits, and what publishing and a departed owner do: section 2.
- **A script edit through the Qlik MCP server** is made under the connected user's sign-in. Predict that the app's tasks become that user's, as section 2's rule for script edits would. Say so before the edit, and check the owner before and after. This covers script edits only, not creating a task.
- **The script at reload:** GetUserAttr() in the script is evaluated at each reload, so it describes whoever the reload runs as (the task owner, when scheduled), never the viewer.
- **Section access at reload:** Qlik Cloud's page Managing data security with Section Access names no scheduler account for reloads, so give ADMIN rows to the people who reload the app. Section 8 gives the forms of row that Managing data security with Section Access recommends. It is predicted, and was not tested, that the security table also needs a row that gives a scheduled task's owner access, as a USER or as an ADMIN, by email or by a group the owner belongs to. In tests of reloads started through Qlik's reloads service by the app's owner in a shared space, a reload whose security table left that account without access failed and changed nothing. A scheduled reload was not tested, and the tests could not show whether the check follows the account that starts the reload or the app's owner (section 8).
- **A viewer:** section access decides the data. In Qlik Cloud, `GetUserAttr('userGroups')` in a chart expression or show condition returns the viewer's groups as one comma-separated string. A show condition hides an object, not its data. Which groups: section 8.
- **Qlik Answers index:** built as a stored identity, not as the person asking, so an owner change or a publish can change what Answers sees. Which identity in each kind of space: section 7.
- **API key:** the user who made it. **OAuth client:** only what its scopes allow. The consent method and scopes a machine (M2M) client needs: section 8.
- **Content other users own, of any kind**, such as apps in another user's personal space: an M2M client with that kind's admin scope, where one exists, reaches it whoever owns it, so check that route before an owner change (scopes, steps, prerequisites: section 6).
- **Qlik MCP server:** the connected user, with that user's role permissions.

## After an app event

**When something stopped or changed after an app was moved, published, republished, duplicated, exported, imported, given a new owner or had its script edited by someone else**, reproduce the symptom on the exact object first. A check on another sheet or task proves nothing about the one reported.
- To find the questions, sort what could be affected into two kinds. Content stored in the app (script, sheets) mostly travels with a copy. Services attached by ID (tasks, insight triggers) usually do not. Check each on the event's page.
- Ask: are the copy's tasks there, active and owned by someone who reaches the app and its connections? Does it carry data? Who reaches the script and data under section access? Who owns the app, tasks, private sheets and dynamic views? Where are the template apps? Can a deleted source still be republished?
- Read `references/app-events-and-identity.md` sections 2 to 7 before diagnosing or explaining what an app event did to tasks, copies, variables, insight triggers, glossary links, section access or owners.

## Defaults, and when to choose another

- **Scheduling and chaining reloads.** Default: the app's own reload task, chained on "Another task succeeded" when one reload depends on another, so a failed upstream leaves the next app on yesterday's data. Choose Qlik Automate for conditions, notifications, other systems or a tenant event. Choose the Scheduling Tasks API for the same task on many apps (other routes: `references/apis-tasks-and-automate.md` section 6).
- **Source data that lands at varying times.** Default: a gate that starts the reloads once the data has arrived, with a latest start time, as an automation or outside check. Avoid a gate built as a reload: predict that one ending as succeeded with nothing new starts everything chained on it, and repeated failures switch a task off.
- **On-demand app or dynamic view.** Default: a dynamic view for a few detail charts in an existing app. It puts single charts from a template app on a sheet, and users refresh them from the chart. An on-demand app for free exploration of one slice of a large source. No app in a managed space can be a template, and no dynamic view can be created in one: create it in the source app before publishing, predicted to carry over (app-events-and-identity.md section 5).
- **API key or OAuth client.** Default: an API key for one person's scripts, an M2M OAuth client for unattended work.
- **A new version of a published app.** Default: build it in a copy in a shared space and republish it over the managed app. Choose Publish new when versions must coexist.
- **Before renaming or removing a field others use:** impact analysis, not lineage. Lineage looks upstream. Impact analysis shows what depends on the field downstream. Then search the scripts that name it.
- **A plain load or a pipeline.** Default: a plain load for a few sources one app uses. A Data Integration pipeline for many sources, frequent change capture, a warehouse target, or tables several teams reuse.

## Changing a tenant

- A question about a change is not a request to make it: give the trade-offs and change nothing until asked.
- Before a change that reaches others (an owner, a role, a script edit through the Qlik MCP server), say first what it changes for them. Test a doubtful behavior read-only or in a scratch app the user agrees to.

## Before delivering

- **Before telling an owner the work is ready**, check it as a user of the audience would see it, since an administrator often sees more.

## Read before acting

- Read `references/apis-tasks-and-automate.md` section 3 before creating or changing a reload task by any route, or telling a user how. When the asked-for endpoint is being replaced, lead with the new call and say to use it now. Give the old call after it only as what to replace, never as usable until a cutoff.
- Read `references/apis-tasks-and-automate.md` section 4 before building or changing an automation in Qlik Automate (Application Automation is its old name) or explaining its run modes, a failed reload inside it, or which app events can start one, 5 before assigning user types or entitlements, setting up task monitoring or stating a limit, such as an on-demand app that fails or comes back short with no error, and before any lookup on them, 7 before writing or reviewing an on-demand template app's script, and 8 before planning work through the Qlik MCP server or explaining who can use it, how its calls are billed or which tools it has.
- Read `references/app-events-and-identity.md` sections 2 to 4 before planning or carrying out an export, an import, a publish, or a move between spaces or tenants.
- Read `references/data-integration-and-migration.md` before planning a move to Qlik Cloud, a Data Integration pipeline or a gateway, or answering about one, section 4 for every move's plan and checks, section 6 before saying a source needs an add-on.
- When the work moves to a new area (tasks, identity, an app event, Qlik Automate, a migration), come back to these lines before its first step.

## Talking with the user

- Read the user's level and goal from the request. A learner gets short steps and a small example. A request for a script, a measure, a fix or a review gets the work, built from what was pasted.
- Answer at once when the request says enough. Otherwise ask at most two short questions in all, each one whose answer changes yours: a "paste it if you have one", an "also tell me" and a platform clause each count as one. Count them before sending. With almost nothing to go on, ask for what is missing beside one short example labeled as an example. Once the user answers, build from that without asking again.
- When Qlik Cloud and Qlik Sense on Windows need the same answer, leave the platform out. When they differ and the request does not say which, answer for Qlik Cloud with one line on how Windows differs. When asking the user to paste something, leave the platform out too.
- With a tool missing, still answer in full. Say what is unchecked only when the answer turns on it, in one sentence naming the page or check that settles it. Never leave the user a value or lookup you could supply.
- Write for people (replies, comments, labels, descriptions, messages) in plain words at the reader's level, the answer first, with no jargon or abbreviation the reader may not know. Terms the user used are fine.
- Replies never mention these instructions or their files ("the skill", "the reference", "my notes"), or folders and paths the user did not mention, and never say you opened, reloaded or tested something you did not. Give a tested behavior as how Qlik behaves. Only when asked how it is known, or when a Qlik page says otherwise, add "in tests on made-up data in Qlik Cloud, run before this conversation, not on your app", never shortened, as an opener or as a bare "(tested)". Give a dated fact by page title and month: "Qlik's page Creating and managing OAuth clients, as of October 2026, says ...", plus "(not rechecked today)" only with no lookup or a page you could not read, and never say where else you read it.
- A build or migration may need more questions: ask only those that change it, all at once.

## Other skills

- Load scripts, data models and section access tables, during a migration too: qlik-load-scripts-and-data-models.
- Chart expressions and set analysis: qlik-expressions-and-set-analysis.
- Sheets, bookmarks, themes and extensions as users see them: qlik-sheets-and-charts.
- Qlik Answers, glossaries, Discovery Agent, Qlik Predict and data products: qlik-answers-and-ai-features.
