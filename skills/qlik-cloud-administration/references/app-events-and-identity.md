# App events, ownership and identity in Qlik Cloud

Dated reference. Each rule below was read on its Qlik page on 2026-10-30, or on the later date its block gives as last verified or last checked. Every help.qlik.com Qlik Cloud page cited here that was read on 2026-10-30 showed "Last updated: 10/30/2026" on its `.htm` page then, and every one read on 2026-12-03 showed "Last updated: 2026-12-02" (the client-managed page in section 8 carries its own date). That stamp is the site's build date rather than proof that the text changed (Inferred: every page read on the same day carries the same date), so the date that counts is the last-verified date. qlik.dev pages carry their own `last_updated` date. With a lookup tool, reread the page before giving a rule the answer turns on. Without one, give the rule with its page and date.

## Contents

1. How to use this file
2. Reload tasks: owners, moves and publishing
3. Managed spaces: publishing, republishing, new versions and downloads
4. Section access apps across spaces and tenants
5. Template apps, on-demand apps and dynamic views
6. Content other users own: admin scopes, changes of owner, departed users and private content
7. Objects other skills hold: insight triggers, glossary links, the Qlik Answers index, bookmarks
8. Identity: who the engine thinks the user is
9. Shared script files in one space
10. Pointers

## 1. How to use this file

Walk the app-event questions first, so that no cause class is skipped. Then read the matching section here, then the page itself. Quote the page's words when the answer turns on them. Where two Qlik pages word a rule differently, both readings are noted.

## 2. Reload tasks: owners, moves and publishing

Page: Scheduling data refreshes with tasks, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Refresh/refresh-work-with-tasks.htm`, sections "Ownership of tasks", "Limitations and considerations" and "Permissions for tasks". Last updated 10/30/2026. Last verified 2026-10-30. The app page, Reloading application data (`https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Apps/reloading-apps-cloud-hub.htm`, same dates), states the same owner rules for apps.

- "A task for data refreshes runs on behalf of the user who owns the task rather than the owner of the application". For the task to run, the task owner must still have access to the app and its data sources.
- Who owns a task:
  - Whoever creates it.
  - "If another user edits or saves an existing task, they become the new owner of that task."
  - Another user who modifies the app's load script, in the data load editor or by loading data in Data manager, becomes the owner of all the app's tasks.
  - Creating or changing the app's distribution list, by uploading a source file in Reporting or by editing the load script, makes that user the owner of all the app's tasks.
  - "Publishing or republishing to a managed space does not change the owner of any existing tasks within the published copy."
- Tasks are not included in the published copy of an app. They must be set up again on the copy in the managed space.
- Moving an app between spaces (personal or shared) deactivates its tasks. They can be reactivated when ready.
- "If the task owner leaves or is deleted from the tenant, another user has to take ownership of the task, or delete and recreate it. Otherwise, its scheduled refreshes will fail." Predict, not tested: deleting and recreating breaks any task chained on it (`apis-tasks-and-automate.md` section 2), so taking the task over is the safer route.
- To create and manage tasks: in a shared space, Owner, Can manage, Can edit data in applications or Can edit. In a managed space, Owner, Can manage or Can operate. On user-based subscriptions, also a Professional entitlement. Administrators need the same space roles.

Page: Managing tasks for data refreshes, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Refresh/refresh-manage-tasks.htm`, section "Reasons for task deactivation". Last updated 10/30/2026. Last verified 2026-10-30.

- A task is deactivated by hand, automatically "after failing to run five times in a row", or by moving its app between spaces.
- "When a task is inactive, it will not run based on time-based or event-based triggers. The task also cannot be run manually when it is inactive." The Tasks list shows its Next run as Inactive, with how it was deactivated.

Page: Managing applications for tenant and analytics administrators, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/mc-administer-apps.htm`. Last updated 10/30/2026. Last verified 2026-10-30.

- An administrator who edits a task becomes its owner too: "Editing a task changes the owner of the task."
- Wording difference: this page says "the application owner must still have the correct access to the application and its data sources", where the tasks page says the task owner. The task owner reading matches every owner rule on both pages (Inferred).

Script edits through the Qlik MCP server. Its script tool replaces the whole load script ("Replace the full application load script", Qlik MCP tools page, `apis-tasks-and-automate.md` section 8), and the edit is made under the connected user's own sign-in. Predict, not tested: such an edit moves ownership of all the app's tasks to that user, as their own edit in the data load editor would. Say so before making the edit. To confirm, read each task's owner before and after.

## 3. Managed spaces: publishing, republishing, new versions and downloads

Page: Using applications in managed spaces, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Spaces/managing-apps-in-managed-spaces.htm`, sections "Limitations", "Publishing applications to managed spaces", "Republishing applications" and "Exporting applications from managed spaces". Last updated 10/30/2026. Last verified 2026-10-30.

- Publishing creates a copy in the managed space, with a parent-child link: changes to the parent can be republished, and moving the parent between spaces keeps the link. "If the parent application is deleted, the application in the managed space will become an orphan and cannot be republished."
- "Publishing an application to a managed space that shares a name with an application in a managed space is treated as replacing the application." To publish beside it instead, change the name or click Publish new.
- To republish: "select the copies to replace", then "To include data with the application, select Include data." "The same application can be published to multiple managed spaces."
- "Republishing an application does not affect any tasks for scheduled reloads that have been configured on the existing published copy of the application."
- "Variables can be created in a managed space application, and are later removed when the application is republished."
- Sheets, bookmarks and stories that were public when the app was published from a shared space cannot be unpublished in the copy. The data model of a published app cannot be changed in the managed space.
- Apps in managed spaces can be exported without data only. Downloading one needs Owner or Can manage in that space, and tenant administrators cannot download from a managed space unless they also hold one of those roles. A downloaded copy can be uploaded to a shared or personal space and published back.
- Users cannot move a published app through the activity centers. Administrators can, in the Administration activity center.
- Managed spaces are not available in Qlik Cloud Analytics Starter or Qlik Sense Business.

A new version of a published app, one sound way (practice from Qlik practitioners, resting on the rules above). Build the new version in a copy in a shared space, with the version and its state in the copy's name (three-part version numbers, such as 2.4.0). Publish it over the managed app under the app's exact name, choose the copies to replace, and decide on Include data. If you republish without data, reload the published copy afterwards (the section access page gives that order, section 4). Archive the previous copy. Prefer this to copying changes back into the old source app just to keep its ID. When a release has known problems, list them in a header at the top of the script with the next version. Another route fits when published versions must coexist (Publish new) or when the team's deployment tool already handles releases.

A note to an app owner in a made-up food truck fleet, one way among several, written for a reader who does not work in Qlik every day. The app, space and data names are the example's: use the user's own.

> Before Fleet Sales is published to the Fleet Reports space, here is what changes for you:
> - The nightly refresh does not come along. We will set it up again on the new copy.
> - The automatic trend insights on daily sales by truck have to be set up again on the new copy.
> - Any variable someone adds in the new copy disappears at our next update, so ask us to add variables instead.
> - If the app limits who sees which data, Qlik Answers will by default read the new copy as the owner of Fleet Reports, so that person needs to see all the data.

Page: Downloading applications, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Apps/export-apps-cloud-hub.htm`. Last updated 10/30/2026. Last verified 2026-10-30.

- A download with data holds "Public content (sheets, stories, bookmarks)", "Private content belonging to you", the media library and the loaded data. Inferred from that list: other users' private content does not travel in a download someone else makes.
- "You can download the application without any data. This only exports the sheets and stories of the application." Not tested: whether the script, master items and variables arrive in a copy imported from such a download. Before relying on them, list what arrived in the imported copy.
- Tenant administrators cannot download apps from other users' personal spaces, but can take ownership of them and then download.

Front-end work in a data-free copy, one option for consultants or slow access (practice). Export the app without data into a tenant you control, fill it with made-up data that plants the awkward cases, build on a new sheet, bring it back, reload on the owner's data and check there, and only then swap the new sheet in. If the owner's copy changed meanwhile, bring that change in first, and confirm the current app ID each time. It does not fit when checks on real data are the point, or when the owner's policy forbids moving an app out.

## 4. Section access apps across spaces and tenants

Page: Managing data security with Section Access, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Scripting/Security/manage-security-with-section-access.htm`, section "Guidelines and tips for using Section Access". Last updated 10/30/2026. Last verified 2026-10-30.

- Changed section access applies in personal and shared spaces after a reload. In a managed space, the published copy needs either "Reload the source application, and then republish the source application to the managed space with data", or "Republish the source application without data and then reload the application."

Pages: Managing applications for tenant and analytics administrators (section 2) and Downloading applications (section 3). Last verified 2026-10-30.

- Private apps that use section access can be downloaded only by the app owner, from their personal space.
- A tenant administrator who is not the owner and downloads a section access app cannot reach its load script after uploading it to another Qlik Cloud tenant, and must duplicate the app to reach the data load editor. Wording difference: the administrators' page says "from a shared or managed space" and "manage the script", the downloading page "from a shared space" and "create a new script".
- Downloading an app that uses section access needs Can edit or Can manage in the shared space.
- If an app has no section access, a tenant administrator can take ownership of it and then download it.
- The section access tables themselves (GROUP, QlikCloudGroupMode, USER.EMAIL) belong to qlik-load-scripts-and-data-models.
- Practice: when a security setup someone else looks after hides something, route it to that person rather than changing the rules.

## 5. Template apps, on-demand apps and dynamic views

Page: Managing data with dynamic views, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DynamicViews/dynamic-views.htm`. Last updated 10/30/2026. Last verified 2026-10-31.

- "You cannot create dynamic views in applications in managed spaces. You cannot use applications in managed spaces as template applications. Dynamic charts in applications published to managed spaces can still be refreshed and users can make selections in the dynamic charts."
- Predict, from those three sentences, not tested: a dynamic view made in the source app before it is published reaches the published copy and works there, since no view can be made in the copy and the page says dynamic charts in published apps still refresh. The template app it uses stays in a personal or shared space. To confirm, publish a source app with one dynamic view to a managed space, then refresh its chart there.
- "Dynamic view ownership does not change with application ownership."
- "Only application owners can add new dynamic views to an application."
- Using another user's app in a shared space as a template needs Can edit, Can edit data in applications, Can manage or Owner in that space. Editing a dynamic chart in the template app needs ownership of the template app.
- Dynamic charts are refreshed by users from the chart, one dynamic view at a time.

Page: Using applications in managed spaces (section 3). Last verified 2026-10-31.

- "You cannot publish on-demand template applications to a managed space."

The quote below comes from Qlik's page Building an on-demand application, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/LoadData/creating-OnDemand-app.htm`. Last updated 10/30/2026. Last verified 2026-10-31.

- "If you are publishing to a managed space, you only need to publish the selection application." The template app stays where it is, and the sheets of both apps must be public first.

Page: Creating an on-demand template application, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/LoadData/creating-OnDemand-template-app.htm`. Last updated 10/30/2026. Last verified 2026-10-30.

- A template app's sheets must be public for other users to generate on-demand apps from it. Bindings: `apis-tasks-and-automate.md` section 7.

## 6. Content other users own: admin scopes, changes of owner, departed users and private content

Content another user owns, of any kind (an app, a private sheet, an automation, a space, a data product), raises two questions before anyone gives it a new owner. Does an M2M client with the admin scope for that kind reach it as it is? And what does a change of owner cost for that kind? Kinds differ in their admin scope and in their costs, so the answer for one kind says nothing about the next: look up the kind in question. Some kinds have no admin scope of their own: private sheets are reached through `admin.apps` with `admin_classic` in the tutorial below, and the Scopes table lists none for data connections or reload tasks.

Page: Scopes, `https://qlik.dev/manage/access-control/scopes/`, section "Administrator scopes", last_updated 2026-10-22 (the stamp on the page's `.md` copy). Last verified 2026-10-31.

- Administrator scopes "provide broad access to resources the user may not otherwise have access to in the user interface". User scopes "provide access to resources the user already has direct access to".
- Many kinds have an admin scope of their own. Some, in the page's words: `admin.apps` "Read and manage all apps in the tenant", `admin.automations` "Read and manage all automations in the tenant", `admin.spaces` "Read and manage all spaces in the tenant", `admin.users` "Read and manage all users", `admin.dataproduct` "Access and manage any data products without space restrictions." The table is long: read it for the kind in question before naming a scope, since a generic "admin scope" names nothing a user can select. Not every kind is in it: data connections have only the user scope `data-connections`, "Read and manage your data connections", and no scope names reload tasks.
- Child scopes narrow a parent, such as `admin.apps:read` "Read all apps in the tenant", `admin.automations:read` "Read all automations in the tenant" and `admin.spaces:read` "Read all spaces in the tenant". "A parent scope of a child will contain the same permissions as the child, so if you select the parent, you need not also set the child."
- The table's columns say where each scope can be used: OAuth, Custom Role, Default permissions. `admin.automations:strict`, "Manage all automations in the tenant.", is marked for custom roles only, not for OAuth.
- "Some scopes are only available depending on your subscription and enabled features."
- Practice, from the page's note on `admin_classic`: "Where possible, use a less permissive scope which grants access only to required administrative functions." So a job that only reads fits a read child scope, which limits what a leaked secret can change. The exception is a Qlik tutorial that lists its own scopes, such as the private content tutorial below: follow its list.

**Apps and private sheets.**

Page: Managing personal and private content, `https://qlik.dev/manage/platform-operations/private-content-bots/`, last_updated 2025-12-08. Last verified 2026-10-30.

- The tutorial reaches content a departed user left in a personal space or as private sheets. Prerequisites: "A Qlik Cloud enterprise tenant." and access to create an OAuth M2M client in the management console.
- Create the client with "the `admin.apps` scope", "the `admin_classic` scope" and the M2M grant type. With it, the tutorial lists apps in personal spaces with their owners, lists an app's sheets with their publish status, publishes a private sheet, or duplicates a sheet and gives the copy to another user with the change-owner endpoint.
- Not stated there: what happens to a deleted user's private sheets. Do not state it without a page.

Page: Apps API on qlik.dev, `https://qlik.dev/apis/rest/apps/`, endpoint `POST /api/v1/apps/{appId}/objects/{objectId}/actions/change-owner` (fetched 2026-10-30). Last verified 2026-10-30.

- "The user must be the owner of the object." So only an app object's owner can give it a new owner through this endpoint. The changelog entry that announced it, `https://qlik.dev/changelog/38-api-updates-changeowner/`, says administrators "can now migrate Qlik Sense apps with no loss of private or community content", for moves from Qlik Sense Enterprise Client-Managed.

The point below comes from Qlik's page Creating and managing OAuth clients (section 8), and it was last checked against Creating and managing OAuth clients on 2026-12-03.

- A Web OAuth client can be allowed M2M user impersonation, which Qlik's page Creating and managing OAuth clients describes in these words: "Your application authenticates on behalf of users and acts as them." Inferred, not tested: acting as an object's owner this way meets the owner rule above while that owner's account still exists. Try it on a copy first.

Page: Managing applications for tenant and analytics administrators (section 2). Last verified 2026-10-30.

- "To change the owner of a published application, first change the owner of the source application and then republish it to the managed space. The published copy of the application will have the same owner as the source application."
- Tenant administrators manage apps in managed, shared and personal spaces. Analytics administrators manage apps in managed and shared spaces only. An analytics administrator can change the owner of an app in a managed or shared space even when that moves it to the new owner's personal space, and can no longer manage it after that.
- Administrators change app owners in the Administration activity center.
- What else a new app owner touches sits with each object in this file: who owns the app's tasks (section 2), dynamic views, whose "ownership does not change with application ownership" (section 5), and the Qlik Answers index, built as the app owner for a standard app in a personal or shared space (section 7).

**Automations.**

Page: Managing automations programmatically, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/mc-managing-automations-programmatically.htm`. Last updated 10/30/2026. Last verified 2026-10-31.

- "Use an OAuth bot user with the `admin.automations` scope to manage automations across your tenant, including automations owned by other users." "The bot can also read and manage automations in personal spaces."
- On "any automation in the tenant, regardless of the owner or space", the bot user can create, read, update and delete automations, move one to another space, enable and disable them, change the owner, and read all runs. "The bot user cannot update or delete automation runs."
- "Connections are not in scope. The bot user cannot create, update, or delete automation connections."
- "When you create an OAuth client with the `admin.automations` scope and enable Allow Machine-to-Machine (M2M), the system automatically creates a bot user." The consent method an M2M client needs: section 8.
- "On the Events page in the Administration activity center, actions performed by the bot user appear as actions performed by the automation owner." So the Events page does not show the bot as the one who acted.

Pages: Automations API, `https://qlik.dev/apis/rest/automations/`, and the workflows Automations API, `https://qlik.dev/apis/rest/workflows/automations/`. Every endpoint on the first (`/api/v1/automations`) is marked deprecated and "Replaced by" one on the second (`/api/workflows/automations`). Neither page shows a date. Fetched and last verified 2026-10-31.

- A change of owner, `POST /api/workflows/automations/{id}/actions/change-owner`, in the words of both pages: "This action removes the history and change logs of this automation. All linked connections used in the automation are detached and not moved to the new owner." The requesting user "must be assigned `TenantAdmin` role or have at least one of the following scopes: `admin.automations`, `admin.automations:strict`."
- Wording difference: reading one automation by its ID (`GET /api/workflows/automations/{id}`, and the older path) says "The requesting user must be the owner of the automation" and names the scopes `automations`, `automations.private` and `automations.shared`, not `admin.automations`, while the Scopes page and the help page above say the admin scope reaches automations of any owner. Give both readings. To confirm, read one automation another user owns with the admin-scoped client before building on either.

Page: Managing automations, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/mc-managing-automations.htm`, section "Changing the owner of an automation". Last updated 10/30/2026. Last verified 2026-10-31.

- "The tenant admin can change the owner of an automation from the Administration activity center. An OAuth bot user with the `admin.automations` scope can also change automation ownership programmatically."
- "When the tenant admin changes the owner, the automation is disabled and it will try to pick up the new owner's credentials for any relevant connection". Internal (Qlik) connections pick up the new credentials. Connections to other services do so "if the new owner has access to the space where the connection resides". "Private connections will not work. These kind of connections need to be reconfigured in the individual block after a change of automation ownership."
- When the automation is enabled again after a change of owner, the page offers to renew its execution token. Renewing it "will break references to the automation that use a trigger URL or a Qlik Sense button object. Token renewal cannot be undone."
- Wording difference with the API pages: they say connections are "detached and not moved to the new owner", this page that the automation tries the new owner's credentials. Give both. Only the API pages speak of the history, which they say is removed. Not tested which reading holds for which route (this page describes the Administration activity center, the API pages their endpoints). To confirm, change the owner of a test automation with one made-up connection, then read its connections and history.

**Spaces, data products and other kinds.** The Scopes page above gives their admin scopes where it has one. What a change of owner costs for them is on no page fetched here: open the kind's own page before stating it.

## 7. Objects other skills hold: insight triggers, glossary links, the Qlik Answers index, bookmarks

The detail of each belongs to qlik-answers-and-ai-features or qlik-sheets-and-charts. What an app event does to them is carried here, since an app-event question often reaches only this file.

Page: Working with Discovery Agent insight triggers, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DiscoveryAgent/insight-triggers.htm`, section "Scenarios for moving, publishing, and duplication". Last updated 10/30/2026. Last verified 2026-10-30.

- "When you publish an application to a managed space, insight triggers must be created again."
- "When you move an application between spaces, insight triggers are preserved."
- Duplication includes "You duplicate an application" and "You export an application and then import it back into Qlik Cloud". "In these duplication scenarios, insight triggers must be created again."

Page: Linking terms to master items, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Catalog/BusinessGlossary/business-glossaries-master-items.htm`, section "Linked terms in published apps in managed spaces". Last updated 10/30/2026. Last verified 2026-10-30.

- "When an app is published to a managed space, the linked terms and definitions are included. You cannot link terms to master items in apps already published in a managed space." So link terms in the source app before publishing.
- Users need at least Can view in the space that holds the glossary to see the terms.

The page is Working with applications in Qlik Answers, at `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/QlikAnswers/Applications/working-with-apps-in-qlik-answers.htm`. The quotes below were last checked against the page on 2026-12-03, when the page showed "Last updated: 2026-12-02".

- "Standard applications use the following user when indexing: Personal space: Application owner. Shared space: Application owner. Managed space: Space owner. If the space owner does not have access to the application, then the application owner is used."
- "Section Access applications are indexed using the following users when indexing: Shared space: Stored index user. If no stored index user is available, the application owner is used. The user should have ADMIN access. Managed space: Stored index user. If no stored index user is available, the space owner is used. If no space owner is available, then the application owner is used. The user should have ADMIN access."
- Applications "are reindexed with every reload." So an owner change, a publish or a new space owner can change what Answers can see (Inferred from these rules). The index user's other advice is the qlik-answers-and-ai-features skill's. The section access page (section 4) adds: "If the indexing user is an EMEA user, the index will only contain EMEA data." Index user settings: the app's Manage, Section access settings.
- A reload is not the only way changes reach Answers. Page: Viewing the overview of business logic for Qlik Answers, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/QlikAnswers/BusinessLogicAI/business-logic-overview-qlik-answers.htm`, section "Sync application", Last updated 10/30/2026, last verified 2026-10-30: "Qlik Answers does not immediately include changes, such as hiding or unhiding items or adding or removing content, synchronizing automatically on a schedule." "Click Sync application to make changes immediately available to Qlik Answers." "Sync application does not reload application data."

Pointers (each answered 200 on 2026-10-30): variable states in bookmarks and the default bookmark, qlik-sheets-and-charts, Creating bookmarks, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Bookmarks/create-bookmark.htm`, and Including variable states in bookmarks and reports, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Variables/using-variables-with-bookmarks.htm`. A deleted app: Restore a deleted analytics app, `https://qlik.dev/manage/analytics-applications/restore-deleted-app/`.

## 8. Identity: who the engine thinks the user is

Page: GetUserAttr, script and chart function, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Scripting/SystemFunctions/GetUserAttr.htm`. Last updated 10/30/2026. Last verified 2026-10-30.

- "Use the GetUserAttr() function directly in the load script or in a chart expression", directly or through a variable. The page's own use: "you can show product-specific sheets to only those sales representatives who are responsible for a particular product group."
- In Qlik Sense Client-Managed it "returns only empty data values", with no error, so scripts can be written there and later uploaded to Qlik Cloud.
- 'userGroups' "Returns a comma-separated list of groups in a string. By default, `GetUserAttr` returns IdP groups unless the `QlikCloudGroupMode` system variable is set".
- Shown in tests in Qlik Cloud for one account on 2026-10-30, with GetUserAttr('userGroups') in a chart expression: the string it returned held 12 commas, 3 of them followed by a space, and no semicolon, pipe or double quote, the three other separators the test looked for. So a membership test should allow for a space after a comma. The test itself is taught in qlik-expressions-and-set-analysis and qlik-sheets-and-charts.
- In a chart expression "the attributes will automatically refresh without having to reload the application". In the load script, "Each time the application is reloaded, the attributes are evaluated and added to the application." Inferred: a scheduled reload evaluates them for the identity it runs as, the task owner (section 2), so logic that must follow the viewer belongs in chart expressions or section access.
- A show condition built on it hides a sheet, not its data. For sheets, Qlik's page Styling sheets, at `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Sheets/styling-sheets.htm`, says in its section "Setting a show condition for a sheet" (Last updated 2026-12-09, last verified 2026-12-09): "The sheet is only shown if the expression evaluates as true. Hiding a sheet does not hide or exclude data in an application." For objects the same is Inferred. Keeping data from a user takes section access.

Page: QlikCloudGroupMode, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Scripting/SystemVariables/QlikCloudGroupMode.htm`. Last updated 10/30/2026. Last verified 2026-10-30.

- Values: 0 for IdP groups, 1 for custom groups, 2 for both. It controls the groups used in Section Access and those 'userGroups' returns.

Page: Managing data security with Section Access (section 4), section "Reloading data in Qlik Cloud". Last verified 2026-10-30.

- "To reload an application without data reduction in Qlik Cloud, it is recommended to use the USER.EMAIL system field in the security table. The value for the USER.EMAIL field should be the email address of users who are able to edit and load the application. This applies to applications in both shared and managed spaces."
- A GROUP row with ADMIN works too: "If you are using groups, the following example would work equally for both Qlik Sense and Qlik Cloud". And a USERID row mapped to the identity provider's subject claim "is suggested for migrating from Qlik Sense to Qlik Cloud and for multi-cloud environments".
- The Qlik Cloud page names no service account for reloads. Client-managed Qlik Sense differs: its May 2026 section access page, `https://help.qlik.com/en-US/sense/May2026/Subsystems/Hub/Content/Sense_Hub/Scripting/Security/manage-security-with-section-access.htm` (Last updated 10/27/2026, last verified 2026-10-30), says "INTERNAL\SA_SCHEDULER, which is the scheduler service user, needs ADMIN access to perform reloads". Such a row names no Qlik Cloud user.
- Predict, not tested: a scheduled reload of a section access app needs a row that gives the task's owner access, as a USER or as an ADMIN, by email or by a group the owner belongs to, since the task runs as its owner. Qlik's page recommends a row by USER.EMAIL for the people who edit and reload the app (above). In tests on made-up data in Qlik Cloud on 2026-11-24, reloads started through Qlik's reloads service by the app's owner, in a shared space, succeeded when the owner had only a USER row, and a reload whose security table left the owner without access failed with "Error: No access after reload, check your section access script." and left the app with its last data and security table, so the owner could still open it. Whether the check follows the account that starts a reload or the app's owner was not shown, since they were the same account. A scheduled reload, a reload from the data load editor and a managed space were not tested.
- QlikCloudGroupMode is set before the Section Access statement. Section Access uses IdP groups by default. The GROUP field: "This functionality is not available in Qlik Sense Business, Qlik Cloud Analytics Standard, or when using Qlik Identity Provider (IdP)." Reread this edition note before relying on it.

This entry rests on three Qlik pages: Creating and managing OAuth clients, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/mc-create-oauth-client.htm`, the sections "Consent methods" and "Changing the consent method" of Publishing OAuth clients and consent methods, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/oauth-publishing-and-consent.htm`, and OAuth scopes reference, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/oauth-scopes.htm`. Qlik has moved the scopes table and the full consent rules from the first page to the other two. The first page keeps a short summary of the consent methods that links to the second. Each of the three pages showed "Last updated: 2026-12-02" when this entry was last checked against it, on 2026-12-03.

- On Publishing OAuth clients and consent methods: "For clients used as Machine-to-Machine (M2M), you must change the consent method to Trusted after you create the client." Trusted "is only available for unpublished clients", and "For published clients, the consent method is always Required". "OAuth Client ID Metadata Documents (CIMD) connections always use Required consent. You cannot change them to Trusted". To change it, open the Administration activity center, go to OAuth, open the client's More menu and choose Change consent method.
- On Creating and managing OAuth clients, M2M and M2M user impersonation are options of the Web client type: "Allow Machine-to-Machine (M2M): System-to-system communication without user involvement." "Allow M2M user impersonation: Your application authenticates on behalf of users and acts as them."
- On OAuth scopes reference: "Without scopes, clients cannot access any resources." `admin.apps`: "Read and manage all applications in the tenant." `admin_classic`: "Full administrator access to your tenant", "Not supported with the Single-page app or Native client types." `user_default`: "Full access to your account and content". The full scope list: `https://qlik.dev/manage/access-control/scopes/`.
- On Creating and managing OAuth clients: users of a connected client "still sign in with their own accounts".

Page: Managing API keys, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/mc-generate-api-keys.htm`. Last updated 10/30/2026. Last verified 2026-10-30.

- When a user asks who may generate new API keys, or how an administrator grants that right, read the section Generating API keys, under Generating and managing API keys, of Qlik's page Managing API keys before answering, and give its rule with the title and date of that Qlik page.
- A user makes a key in their own profile Settings, with a description and an expiration time. An administrator sets the maximum expiration for new keys in the Administration activity center's Settings.

Page: Generate your first API key, `https://qlik.dev/authenticate/api-key/generate-your-first-api-key/`, last_updated 2026-09-24. Last verified 2026-10-30.

- "An API key represents a token which provides access to Qlik Cloud with the same permissions as the user who created it. It is not possible to apply scopes to an API key."
- For apps and interactive use the page recommends an OAuth single-page app client instead, since API keys "grant full access to everything in that user's account". It says API keys are "useful for scripting, automation, and tools like Postman or qlik-cli", and that the tutorial "is intended for quick testing and scripting".

## 9. Shared script files in one space

One option, from a practitioner's practice (not a Qlik page). Keep shared script files as data files in one shared space set aside for them, where most people can only use the files and a few maintainers manage them. Check the role names on Qlik's pages Working in shared spaces and Working in managed spaces (section 10) before naming them. Give each piece one fixed file name, write its version inside the file and to the reload log, and try a new version under a test name before copying it over the live name. It does not fit a team that already has its own access-controlled file store, or apps that must move to new versions at different times, where versioned file names fit better.

## 10. Pointers

Each page below answered 200 on 2026-10-30, unless its line gives a later date on which it was read. Open the page before answering in that area.

- Roles, default permissions and custom roles are described on `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/permissions-scopes-capacity-model.htm`, read on 2026-12-03, for capacity-based subscriptions, the Standard, Premium and Enterprise editions of Qlik Cloud Analytics and of Qlik Talend Data Integration, and on `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/permissions-scopes.htm` for Qlik Sense Enterprise SaaS, Qlik Sense Business and Qlik Cloud Government.
- Identity providers: `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/mc-create-idp-configuration.htm`.
- Administering spaces is covered on `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/mc-administer-spaces.htm`, and space roles are covered on Qlik's pages Working in shared spaces, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Spaces/working-in-shared-spaces.htm`, and Working in managed spaces, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Spaces/working-in-managed-spaces.htm`, both read on 2026-12-03.
