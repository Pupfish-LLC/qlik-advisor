# APIs, tasks, Qlik Automate, on-demand apps and the Qlik MCP server

This file is a reference in which every finding carries the date on which it was read. Each section of this file opens by saying when to read it. Then it gives what was found, with the Qlik page it came from, that page's web address, the section of that page and the dates. Every Qlik Cloud page on help.qlik.com that this file cites showed "Last updated: 10/30/2026" when it was fetched from its `.htm` address on 2026-10-30 or 2026-10-31. Each showed "Last updated: 2026-12-02" when it was fetched on 2026-12-03. Two pages differ from that pattern. What's new (section 1) shows no stamp. The April 2020 page in section 7 carries the same day and month as the other pages but the year 2025: it showed "Last updated: 10/30/2025" on 2026-10-30 and "Last updated: 2025-12-02" on 2026-12-03. The "Last updated" stamp on these pages is the date on which Qlik's help site was last built, so a new stamp does not show that a page's text changed. This is inferred, because every page that has a stamp carries the same day and month, and all of the stamps changed together between the two fetches. qlik.dev pages carry their own `last_updated` date, which this file gives wherever a page has one. Give a fact from this file as "Qlik's <page>, as of <month>, says ...", with the month in which the fact was last checked: October 2026, unless the line or its section gives a later date on which it was read, checked or verified. With a lookup tool, reread the page before giving a fact that the answer turns on.

## Contents

1. Reaching Qlik's pages
2. Where a run is called a success
3. Reload tasks in the hub, through the APIs and qlik-cli
4. Qlik Automate: reload blocks, errors and native webhooks
5. Monitoring, user types, roles and limits
6. Routes: how a reload starts
7. On-demand apps: binding prefixes and testing a template
8. The Qlik MCP server: access, billing and tools

## 1. Reaching Qlik's pages

Read before searching What's new, a qlik.dev API reference page, or a help page a search result names. Last verified 2026-10-30.

- **Markdown copies.** A help.qlik.com page answers at the same address with `.md` in place of `.htm`. A qlik.dev page answers at its address with `.md` added in place of the closing slash (for example `https://qlik.dev/apis/rest/apps.md`). Every such address fetched on 2026-10-30 returned Markdown, except the qlik.dev changelog index (`https://qlik.dev/changelog.md` returns 404, so open `https://qlik.dev/changelog/` itself).
- **Placeholders in qlik.dev copies.** A qlik.dev `.md` copy can hold a template placeholder where the HTML page shows content. On 2026-10-30, `https://qlik.dev/extend/create-custom-themes.md` (last_updated 2026-10-16) showed `{JSON.stringify(foundationTheme, null, 2)}` where the page shows the theme file. When a code block reads like a placeholder, open the HTML page.
- **Removed help pages.** A help.qlik.com address that no longer exists redirects, after two redirects, to `https://help.qlik.com/en-US/cloud-services/Content/Sense_Helpsites/Home.htm?msg=na`, titled "Start | Qlik Cloud Help" (fetched 2026-10-30). A search snippet of such a page describes something that may be gone. Search What's new for the feature's name before using it.
- **What's new in Qlik Cloud**, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Introduction/saas-change-log.htm`. Its `.md` copy was 997,792 bytes on 2026-10-30, each entry under a dated heading such as "## February 3, 2026", mostly newest first but not in strict date order (its first entries that day were dated October 22, then October 28). Search it for the feature's name rather than reading from the top. Fetch the `.md` copy first. The feed, the `.htm` address with `.rss` added, also works: on 2026-12-09 both held every entry with its date, the `.md` copy in 1,033,094 bytes and the feed in 2,691,578. Its `.htm` page carries no "Last updated" stamp.
- **qlik.dev API reference pages are long.** The Scheduling Tasks API page's `.md` copy was 325,375 bytes on 2026-10-30. Read the dated changelog entry first (`https://qlik.dev/changelog/`), which is short and names the endpoints and defaults, then search the reference page for the endpoint's path.
- A help page outranks a forum or blog post. Cite the page by name.

## 2. Where a run is called a success

Read before naming the cause of a run that reported success over old data. Each layer has its own rule. Last verified 2026-10-30.

**Script.** Shown in tests on made-up data in Qlik Cloud, with reloads started through the API rather than as task runs:
- Under the default ErrorMode (1) a missing file fails the reload: the log ends "Execution Failed" and the status is FAILED.
- A failed reload keeps the data from the last good reload (shown with a reload that ended FAILED at an Exit Error).
- After `SET ErrorMode = 0;` the missing file's error is listed, the script carries on and the reload ends SUCCEEDED.
- `Exit Script` ends the reload SUCCEEDED with only the tables loaded before it, and the data from the previous reload is gone.

**Task chain.** Page: Scheduling data refreshes with tasks, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Refresh/refresh-work-with-tasks.htm`, section "Creating a task", Last updated 10/30/2026:
- Event-based triggers: "Another task succeeded", "Another task failed", "Another task finished: Start the refresh when a selected task finishes running, regardless of whether it ended successfully or unsuccessfully", and "When data is refreshed" for an app downstream of a Qlik Talend Data Integration pipeline.

Page: Scheduling Tasks API, `https://qlik.dev/apis/rest/scheduling/tasks/`, endpoint `POST /api/scheduling/tasks/resources/{id}/actions/reload/on-task-event`, field `onTaskStatus` (fetched 2026-10-30, no last_updated line):
- "Only runs started by the scheduling service count: scheduled, triggered or manual task runs. A reload started directly on the app does not."
- "For an automation, `finished` and `finished with warnings` count as success."
- "If the upstream task is deleted later, this task no longer runs."
- Inferred: tasks made in the hub run on the same scheduling service (qlik.dev changelog 231: "Any UI created events since April 2025 already use the new scheduling service"), so the same rules hold for chains made in the hub. Not tested.
- So a reload started from the app, the Reloads API or the Qlik MCP server's reload tool ("Start an application reload", Qlik MCP tools page) starts nothing chained on the task.
- Predict, not tested: a task chained on success starts after a reload that ended SUCCEEDED under ErrorMode 0 or at Exit Script. To confirm, run the upstream task once (Run now) and read the downstream task's run history.
- Predict, not tested: deleting and recreating an upstream task, one of the two routes the tasks page gives when an owner leaves, breaks every chain that named it, while taking the task over keeps it. To confirm, read the downstream task's trigger after the change.

**Qlik Automate.** See section 4. With the defaults, a failed reload inside an automation does not stop it (section 4), and since `finished` counts as success for an automation (above), a task chained on that automation's success still starts. Read from the pages, not tested.

**The fix follows the layer.** Make the failing layer fail: the default ErrorMode, or an explicit check in the script that ends the reload with an error (script work belongs to qlik-load-scripts-and-data-models), Throw Error On Failed Reload set to Yes, a block's On error set to Stop. Then show users a "data as of" date taken from the data itself.

A short contrast, in a made-up food truck fleet whose names are not the user's: Run now on the Sales Extract task in the Tasks section starts the Fleet Sales task chained on its success, if the run succeeds. Reloading the Sales Extract app from its data load editor starts nothing.

## 3. Reload tasks in the hub, through the APIs and qlik-cli

Read before telling a user how to create or change a reload task, in the hub or by API or qlik-cli. This section was last verified on 2026-10-30. Its line on qlik-cli was last verified on 2026-12-03. So were its lines that say the cutoff for creating tasks through the old Reload Tasks API has passed, which come from qlik.dev changelog 231 and from Qlik's migration guide.

In the hub, no API needed. Page: Reloading application data, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Apps/reloading-apps-cloud-hub.htm`, section "Scheduling reloading application data", Last updated 10/30/2026:
- "To create a task: 1. Do one of the following: In your activity center, click [the More actions icon] on the application and select Reload > Schedule." Or, in the app, "Click the application name to open the application details area and click [the More actions icon] > Schedule." The page shows the icon, not its name.
- Then "Click Create new task", give a Task name, choose Full reload or Partial reload under Action, and under Based on choose Time-based (Daily, Weekly, Monthly, Yearly) or Event-based (another task succeeded, failed or finished, or "When data is refreshed" for an app downstream of a Qlik Talend Data Integration pipeline). "When done, click Save."
- A time-based schedule sets "The frequency and interval of the refresh", "The timezone and time of day" and "How long the schedule will be in effect".
- To change a task, the same page, subsection "Managing tasks": "You can manage existing tasks if you have the permissions to do so." Open the same Schedule entry, then "Click [the More icon] next to a task, and select any of the available options", or switch to the History tab for its runs.

Page: qlik.dev changelog 262, New Scheduling Tasks API endpoints for creating reload tasks, `https://qlik.dev/changelog/262-scheduling-tasks-api-reload-task-endpoints/`, last_updated 2026-10-28:
- Three endpoints create a reload task in one request: `POST /api/scheduling/tasks/resources/{id}/actions/reload/on-time-schedule` ("a recurring schedule defined by an RFC 5545 recurrence rule"), `.../reload/on-task-event` ("when another task finishes with the specified status (`succeeded`, `failed`, or `any`)") and `.../reload/on-dataset-updated` ("when a Qlik Talend Cloud pipeline updates a dataset used by the app. An app can have only one task of this type.").
- "`{id}` is the ID of the app to reload. Tasks are disabled by default. Set enabled to true when creating a task to enable it. You need the `app:reload` permission on the app." For advanced configurations, `POST /api/scheduling/tasks`.

The points below come from qlik.dev changelog 231, New Scheduling Tasks API and Reload Tasks API deprecation, `https://qlik.dev/changelog/231-scheduling-tasks-api-and-reload-tasks-deprecation/`, whose page showed last_updated 2026-11-30:
- "Starting **November 26, 2026**, you will no longer be able to create new reload tasks using `POST /api/v1/reload-tasks`."
- "Existing reload tasks will continue to run while they are migrated to the Scheduling Tasks service in the background." After a task is migrated, it can no longer be updated or deleted through the Reload Tasks API. GET operations stay available during the migration.
- The cutoff has passed. Qlik's guide Migrate from the Reload Tasks API to the Scheduling Tasks API, `https://qlik.dev/manage/analytics-applications/migrate-reload-tasks-to-tasks/` (last_updated 2026-11-30), says that creating a task with `POST /api/v1/reload-tasks` now "Returns `410 Gone` with error code `TASKS-011`", that updating or deleting a migrated task through the old API "Returns `400 Bad Request` with error code `TASKS-001`", that a `migrated` property on the old task shows whether it has moved, and that when a reload task with several triggers is migrated, it "can result in more than one task".
- When a user asks for the old call, lead with the full new call and say to use it, since the old one no longer creates tasks. Give the old call after it only as what to replace.

Page: Scheduling Tasks API, `https://qlik.dev/apis/rest/scheduling/tasks/` (fetched 2026-10-30):
- Request body for on-time-schedule: `name` (required), `enabled` ("Defaults to `false`"), `partial`, `timezone` ("An IANA time zone name ... Defaults to `UTC`"), `recurrence` (required, "An RFC 5545 recurrence rule prefixed with `RRULE:`"), `description`, `startDateTime` and `endDateTime` (local wall-clock time in `timezone`, "Any offset or `Z` is ignored"). The page: "creating a task never runs it immediately."
- The recurrence limits: `FREQ` required, the shortest frequency is `MINUTELY`, and "`DTSTART`, `UNTIL`, `EXDATE` and `RDATE` are not supported; use `startDateTime` and `endDateTime` instead". Time-of-day parts left out are taken from `startDateTime` or the creation time, so set `BYHOUR`, `BYMINUTE` and `BYSECOND` for a fixed time.
- on-task-event takes `onTaskId` (required, the upstream task) and `onTaskStatus` ("Defaults to `succeeded`").
- on-dataset-updated: "Eligible datasets are resolved from the app's lineage when the task is created, as the task owner; datasets the app starts using later are not picked up. Other data sources, such as data files or QVDs in spaces, do not trigger the task." "One pipeline run may start the task more than once."
- The same task "is shared with the app's legacy reload-task auto-reload setting: changing that setting replaces or removes this task's trigger." So check that setting before creating one, and do not change it afterwards without meaning to.
- on-task-event: "The upstream task (`onTaskId`) must belong to the caller's tenant, and the caller needs read access to the upstream task's app."
- Errors named on the page include 403 `CHO-003` ("the app does not exist, is not accessible, or the caller lacks `app:reload` on it") and 422 `CHO-014` ("the app already has the maximum number of tasks").
- `GET /api/scheduling/tasks/{id}` returns the task's "trigger configuration, state definitions, owner, and last run status". Each run in `GET /api/scheduling/tasks/{id}/runs` records "the identity that triggered it", and the task list can be filtered on fields such as `ownerId`, `lastStatus` and `lastExecutedAs`.
- qlik-cli: qlik-cli's own reference, `https://qlik.dev/toolkits/qlik-cli/scheduling/scheduling-task/` (last_updated 2026-11-16, read 2026-12-03), lists commands for these tasks under `qlik scheduling task`, among them `ls`, `get`, `create`, `start` and `run ls`. qlik-cli 4.0.0, of November 2026, added `qlik scheduling task resource reload` (qlik.dev changelog 269, `https://qlik.dev/changelog/269-qlik-cli-4-0-0-update/`, last_updated 2026-11-13). Its reference page, `https://qlik.dev/toolkits/qlik-cli/scheduling/scheduling-task-resource-reload/` (last_updated 2026-11-16, read 2026-12-03), says it makes a reload task "that runs on a time schedule, when another task finishes, or when a dataset is updated", through `on-time-schedule`, `on-task-event` and `on-dataset-updated`, which match the three endpoints above. The code samples on the Scheduling Tasks reference page still say "qlik-cli has not implemented support for" each endpoint and show curl. Before you write one of these commands for a user, run `qlik scheduling task --help` on the user's installed version, or ask the user to run it, since a version older than 4.0.0 lacks the `resource reload` commands.

Example with stand-ins in angle brackets for the user's own IDs and name, not run in a tenant (field names from the page): a task that reloads one app each time an upstream task succeeds. The path's ID is the app to reload. To confirm it, read the task back with `GET /api/scheduling/tasks/{id}` and check `enabled`, the owner and the trigger.

```
POST https://<tenant>/api/scheduling/tasks/resources/<app-id-to-reload>/actions/reload/on-task-event
{
  "name": "<task name>",
  "enabled": true,
  "onTaskId": "<upstream-task-id>",
  "onTaskStatus": "succeeded"
}
```

Other pages (fetched 2026-10-30, each answered 200): the Reload Tasks API, `https://qlik.dev/apis/rest/reload-tasks/`, qlik-cli, `https://qlik.dev/toolkits/qlik-cli/`, and any endpoint's page under `https://qlik.dev/apis/`, read for its notes on who may call it.

## 4. Qlik Automate: reload blocks, errors and native webhooks

Read before designing an automation, or before saying an automation would have stopped. Last verified 2026-10-30.

The old name. What's new in Qlik Cloud (address in section 1), entry "May 22, 2025", "Name updates for Qlik Cloud features": "Qlik Application Automation is being renamed to Qlik Automate", and "During the transition, both old and new names may be visible depending on your region." So a page, a post or a user that says Application Automation means Qlik Automate.

Page: Task chaining (tutorial), `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_QlikAutomation/tutorials/task-chaining.htm`, section "Reload run modes", Last updated 10/30/2026:
- The Do reload block's run modes are Wait for reload to complete and Start reload and continue. "The default setting is Wait for reload to complete."
- "When using this run mode with the Do reload block, you can set the block to throw an error when the reload fails. To do this, select Yes in the Throw Error On Failed Reload input field. The default setting is No."
- The tutorial's way to reload a second app only after a success: a condition block on the reload's status, equals SUCCEEDED, with the second Do reload on its Yes branch.

Page: Working with errors, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_QlikAutomation/working-with-automations/working-with-errors.htm`, Last updated 10/30/2026:
- Each block's Settings tab sets its behavior on error. Ignore: "The status is set to Finished." Warning: "The status is set to Finished with warnings." Stop: "The automation stops execution when the first error occurs. The status is set to Failed."
- "The history is limited to 5000 automation executions and a total of 500 MB per automation."

Page: Working with run modes, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_QlikAutomation/working-with-automations/working-with-runmodes.htm`, Last updated 10/30/2026:
- The start block's run modes are Manual, Scheduled, Triggered and Webhook. Webhook: "the automation is triggered by an event from a connector block".
- Triggered runs: with Run asynchronously cleared the maximum execution time is configurable "from 10 seconds up to 5 minutes (default: 55 seconds)". Selected, it is 4 hours.

Page: Working with webhooks, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_QlikAutomation/working-with-automations/working-with-webhooks.htm`, sections "Triggered webhooks", "Native webhooks", "Filtering" and "Modifying the test payload", Last updated 10/30/2026:
- To start an automation on a tenant event: start block run mode Webhook, a connector such as the Qlik Cloud connector, authenticated, then the event. The page's filter example uses the Qlik Cloud connector's event App Reload Finished.
- "By using filters, you can limit the webhook to trigger only on specific apps or apps in specific spaces." "The events App Created and App Published can only be filtered by space ID because the app ID is not known before these events have occurred."
- "Tenant admins have access to all events, while other security roles only have access to a subset of the events."
- App events the page names as start events: App Reload Finished, App Created and App Published. It gives no full list. Once the connector is authenticated, the start block offers the events ("select which event triggers the automation"), and which ones a user sees depends on their role (line above).
- The page's sample payload for a reload event carries `status` and `errors` fields. Predict that an automation can branch on them to act only on a reload that succeeded. To confirm, read one real run's payload (an output block on the start block shows it) before writing the condition.
- A triggered webhook call that returns 202 "was accepted for later processing. It does not confirm that the automation has completed or that the target data is up to date."

Not on any page fetched here: which identity an automation's run uses. Find it on a Qlik page before stating it.

Owners of automations: the admin scope that reaches automations other users own, and what a change of owner does to an automation's history and connections, are in `app-events-and-identity.md` section 6.

**Tenant webhooks**, made in the Administration activity center's Webhooks section, where automations with a Webhook start block are also listed (Working with webhooks, "Managing webhooks as an administrator"). Page: Supported event types for webhooks, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/mc-administer-webhooks-supported-events.htm` (webhooks made in the Administration activity center), Last updated 10/30/2026:
- For a tenant webhook, two reload events differ. "Application reload finished" is sent when the reload "has finished on the engine. It does not indicate the application has been saved." "Reload finished" is sent when the reload "has been completed and the resource has been saved." Qlik advises Reload finished to know when a reloaded app is ready for use.
- In Qlik Automate, the Qlik Cloud connector's event is App Reload Finished (Working with webhooks). No page fetched on 2026-10-30 says which of the two tenant events it matches.

## 5. Monitoring, user types, roles and limits

Read before answering where to watch tasks, what a user type allows, or a limit. Last verified 2026-10-30.

Page: Monitoring tasks for refreshing data, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Refresh/refresh-monitor-tasks.htm`, Last updated 10/30/2026:
- The Tasks section of the Analytics activity center lets a user "See all tasks for assets you can access", "Monitor ongoing task runs", activate, deactivate and delete tasks, "Filter tasks by owner, user on behalf of whom tasks have run, last status, and current state", and open a task's dependencies graph, whose links show On succeeded, On failed and On finished.
- "For tasks to appear in Tasks, you need to have permissions to run and manage tasks in the associated spaces where the analytics assets are located."

Page: Scheduling data refreshes with tasks (address in section 2), sections "Guardrails" and "Limitations and considerations", Last updated 10/30/2026:
- "A maximum of 10 tasks for scheduled data refreshes can be added within each application, script, data flow, or table recipe. This limit applies to all Qlik Cloud subscriptions."
- "A task for refreshing data is deactivated if it fails to run five times in a row."

Page: What's new in Qlik Cloud (address in section 1), entry "February 3, 2026", "Streamlining user types in Qlik Cloud capacity-based subscriptions":
- "Any user authenticating to a capacity-based tenant will be considered a Full User. The concept of a Basic User is removed from the product."
- "Any and all users purchased under capacity entitlement will be available as Full Users. Full User consumption is deducted from the total number of user capacity purchased."
- "The auto-assignment toggles in Settings > Entitlements will be removed from the product. To grant these roles to everyone in the tenant, use the Auto assign option in Manage users > Permissions."
- "Current access control configuration for existing users is unchanged."
- Under "How does this impact you?": "You may have to modify the User Default role, assign users to built-in roles, or create new custom roles to support access to tenant features and capabilities." (refetched 2026-10-31)
- Naming, checked 2026-10-31: the pages now say default permissions. Roles and permissions for users and administrators (the page the entry links), `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/permissions-admins-users-capacity-model.htm`, Last updated 10/30/2026: "Default permissions grant baseline permissions to all users in the tenant. Tenant administrators configure them in the Manage default permissions dialog." Its steps: "In the Administration activity center, go to Manage users > Permissions." and "Click Manage default permissions above the table." Neither it nor Default permissions and custom roles, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/permissions-scopes-capacity-model.htm` (Last updated 10/30/2026), uses the words "User Default", and What's new's December 11, 2025 entry links "Permissions in User Default and custom roles" to that second address. Predict that the entry's User Default role is what these pages call default permissions, name it as they do, and check it in that dialog.
- Reading, for capacity-based subscriptions only. By the entry's words above, every user in such a tenant is a Full User and the concept of a Basic User is removed, so there are no Basic users to look for, and the route to give everyone a role is the Auto assign option the entry names. Predict (Inferred, not seen in a tenant) that the unchanged "access control configuration" is the existing users' roles and default permissions, and check them under Manage users > Permissions.

Page: Building an on-demand application, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/LoadData/creating-OnDemand-app.htm`, step 7 "Specify the Maximum row count", Last updated 10/30/2026:
- "The maximum amount of data that can be sent to an on-demand application is 50 MB. Any amount larger than that causes the on-demand application to fail without an error message. Set maximum row counts to ensure that users cannot create selections larger than 50 MB."
- So when an on-demand app fails with no error, check the selection's data size against this limit, and the Maximum row count on the selection app's navigation link, before other causes. The page names only the failure. That the limit can also show as an app that generates with less data is not stated, so give it only as a cause to check.

Pointers. Each page below answered 200 on 2026-10-30, unless its line gives a later date on which it was read. Open the page before answering in that area:
- User entitlements on user-based subscriptions: Managing user entitlements, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/SaaS-user-allocations.htm`, and Differences between the Qlik Cloud Analytics subscription models, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/comparing-subscriptions.htm`.
- Roles, default permissions and custom roles are described on `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/permissions-scopes-capacity-model.htm`, read on 2026-12-03, for capacity-based subscriptions, the Standard, Premium and Enterprise editions of Qlik Cloud Analytics and of Qlik Talend Data Integration, and on `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/permissions-scopes.htm` for Qlik Sense Enterprise SaaS, Qlik Sense Business and Qlik Cloud Government.
- API keys and OAuth clients: `app-events-and-identity.md` section 8.
- Tenant events and audit history: Monitoring system events, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/mc-administer-events.htm`.
- Automation limits, run times and concurrency: Qlik Automate limitations, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_QlikAutomation/introduction/platform-limitations.htm`.
- Other on-demand app limits, such as the number of generated apps: Building an on-demand application (address above).
- App size and memory by edition: Qlik Cloud Analytics capacity limits, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Introduction/qcs-specs-capacity.htm`, and Large application support, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/large-app-support.htm`.
- A deleted app and what can be recovered: Restore a deleted analytics app, `https://qlik.dev/manage/analytics-applications/restore-deleted-app/`.

## 6. Routes: how a reload starts

Read before recommending how reloads start or wait for each other. The first route is the default, and each other route says when it fits. Last verified 2026-10-30.

- **The app's own task, chained.** Pages in section 2. Chain a second app on "Another task succeeded" so a failed upstream leaves it on yesterday's data.
- **Qlik Automate.** When the job has conditions, notifications or other systems, or reacts to a tenant event (section 4).
- **The Scheduling Tasks API.** When the same task is made for many apps or in a release script (section 3). It works by curl or by qlik-cli's `qlik scheduling task` commands (section 3).
- **A task on a dataset update.** When the source is a Qlik Talend Cloud pipeline: the hub's "When data is refreshed" trigger, or the on-dataset-updated endpoint (section 3). Data files and QVDs in spaces do not trigger it.
- **An outside scheduler.** When the reload is one step in a larger job flow outside Qlik.
- **Source data that lands at varying times** (practice, one sound way). A gate checks whether tonight's data has arrived and starts the reloads only then, with a latest start time so the morning sheets are never empty. One orchestrator driven by a configuration table outside it scales to many apps. Learn the real arrival window by logging it each night for a few weeks rather than by asking. Avoid a gate built as a reload task: predict that one ending quietly as succeeded when nothing arrived starts everything chained on its success (section 2), and one that fails instead is switched off after five failures in a row (section 5). A few apps whose loads are predictable keep plain schedules.

Sketch in a made-up food truck fleet, one way among several, with times the user replaces by their own: point-of-sale files from each truck land in storage between 11 PM and 2 AM. A Qlik Automate automation runs every 15 minutes from 11 PM, checks whether all of tonight's files are there, and starts the Fleet Sales reload once they are, or at 2:30 AM at the latest.

## 7. On-demand apps: binding prefixes and testing a template

Read before writing or reviewing an on-demand template app's script. Last verified 2026-10-30.

Page: Binding expressions in on-demand template applications, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/LoadData/bind-expressions-OnDemand-template-app.htm`, Last updated 10/30/2026:
- The general prefix form is `odag[s|o][n][cnt]`: `s` for selected values only, `o` for optional values only, `n` for the numeric version (unquoted by default), `cnt` for the number of values instead of the values.
- `odag_` gives the selected and the optional values, as text. `odagn_` gives the same values as numbers.
- `odags_` gives only the selected values. "When there are no selections in the bound fields, odag_ includes all the values while odags_ includes no values."
- `odagscnt_` gives the number of values in the matching `odags_` binding, so a script can test for no selection.
- `odags_` cannot be used when users select in another field of the selection app that is not an on-demand field. `odago_` can be used then, but an empty `odago_` binding can mean either all values or none.
- The binding service replaces bindings inside script comments too.
- A selection quantity constraint goes after the closing parenthesis, never inside it. The page's table:

| Binding | Requirement |
|---|---|
| `$(odag_YEARQUARTER)[2]` | Exactly 2 values of YEARQUARTER must be selected |
| `$(odag_YEARQUARTER)[2-4]` | Between 2 and 4 values must be selected |
| `$(odag_YEARQUARTER)[2+]` | At least 2 values must be selected |
| `$(odag_YEARQUARTER)[2-]` | At most 2 values can be selected |

- For `$(odag_MYFIELD)[1+]`: "The selection application must contain a field named MYFIELD. The user must select at least one value for MYFIELD." Without a constraint, neither is required.

The page's own pattern, with stand-in names for the user's field and column (`YourField`, `your_field`), one way among several. In the template app's SQL query, it loads every value when none is picked and only the picked ones otherwise:

```
WHERE ($(odagscnt_YourField) = 0 OR your_field IN ($(odags_YourField)))
```

- Put a quoted binding straight into the SQL list, as the pattern does. Never first write a SET statement whose whole value is the binding and then put that variable into the list. The binding service puts the values into the script as text before the reload (the page's "string substitution approach"), and a SET keeps the quotes of a list of values but drops them from a single quoted value (shown in tests on made-up data in Qlik Cloud). So with one value picked, a SET would pass it to the SQL list without its quotes. No on-demand app was generated in that test, so this case is predicted.
- Untested, with nothing picked: `odags_` "includes no values", so the list may be left empty, `IN ()`, which many SQL databases reject. The page's `noValue` parameter is for this case: "When there are no values selected for a field, this value will be used instead", set to "a value that does not exist in the source data", and "For unquoted values, noValue must be specified if selected values of the field can be an empty set", as in its `$(odagn_MyField){"noValue":"-99999"}`. The page does not show what a quoted `odags_` binding writes into the script with nothing picked, so generate an app with nothing picked before relying on the pattern.

Page: Creating an on-demand template application, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/LoadData/creating-OnDemand-template-app.htm`, Last updated 10/30/2026:
- A template app "does not load data directly": "to test whether the connection works correctly, you must generate an on-demand application." If it generates without error, the connection works.
- Its sheets must be public for other users to generate apps from it.
- The syntax from before June 2020 (`od_`, `ods_`, `odo_`, `odso_`, `odb_`) "behave as before including quantity constraints". On the old-version page, `https://help.qlik.com/en-US/sense/April2020/Subsystems/Hub/Content/Sense_Hub/LoadData/creating-OnDemand-template-app.htm` (answered 200 on 2026-10-30, when it showed "Last updated: 10/30/2025", and on 2026-12-03, when it showed "Last updated: 2025-12-02"), a `$(od_FIELDNAME)` binding in the template app's script is replaced, when an on-demand app is generated, with the values selected in that field in the selection app.

## 8. The Qlik MCP server: access, billing and tools

Read before planning work through the Qlik MCP server or answering how it is billed. This section was last verified on 2026-10-30. The lines in it that give the date 2026-12-03 were last verified on that date.

The lines below come from Qlik's page Deploying and administering Qlik MCP server, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/QlikMCP/Administering-Qlik-MCP.htm`, which showed "Last updated: 10/30/2026" when read for this file on 2026-10-30 and showed "Last updated: 2026-12-02" when read on 2026-12-03:
- Users need "the permission Qlik MCP set to Allowed under Features and actions > Agentic AI". "The tenant administrator must be the first user to create the connection to each new MCP client", after which other users can connect.
- "Tool calls are aggregated per user, within a tenant. Every five billable tool calls made by a user consume one question." Some status-polling tools are not billable: the page names `qlik_get_automation_run` and `qlik_get_automation_run_display`.
- "If you are licensed for Qlik Answers, both MCP and Qlik Answers will use your monthly questions capacity." "Question quotas are per month and reset every month. Questions do not carry over between months. When you hit your limit, users can no longer ask questions until the next month. Overage is only allowed, depending on your subscription."
- Guardrails, as Qlik's page stated them on 2026-12-03, when it showed "Last updated: 2026-12-02": "A tenant's Qlik MCP server can have a maximum of 200 concurrent analytics applications loaded into memory at one time. Any number of users can be connected to these applications, irrespective of whether the applications use Section Access.", and "Connections to applications beyond 200 will fail." The page also gives "a maximum of 300 MCP tool calls per user per minute".

The lines below come from Qlik's page Qlik MCP tools, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/QlikMCP/Qlik-MCP-server-tools.htm`, which showed "Last updated: 10/30/2026" when read for this file on 2026-10-30 and showed "Last updated: 2026-12-02" when read on 2026-12-03:
- The list moves within days: its category table named 94 tools on 2026-10-30 and 114 on 2026-12-03. "New tools are not available in your client until after you re-authenticate". "Tool availability can also be limited by your tenant's licensing."
- On 2026-12-03 it had tools to start, watch and cancel app reloads and to read and replace scripts, and, since November 17, 2026, eleven tools for Qlik Predict, which What's new in Qlik Cloud marks as not supported in Qlik Cloud Government. It had no tools for reload tasks or their schedules, or for themes. Reread the list before saying it cannot do something.
- `qlik_update_script`: "Replace the full application load script." The edit is made under the connected user's own sign-in: users "still sign in with their own accounts" (Creating and managing OAuth clients, `app-events-and-identity.md` section 8). For task ownership, see `app-events-and-identity.md` section 2.
- "You can only update and delete master items created using Qlik MCP tools." "You can only delete bookmarks created using Qlik MCP tools."
