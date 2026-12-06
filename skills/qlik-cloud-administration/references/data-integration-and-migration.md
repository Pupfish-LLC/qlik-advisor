# Moving to Qlik Cloud, changes others depend on, and Data Integration pointers

Dated pointers and practice. Each pointer names an area that moves and the page that settles it, and each address answered 200 on 2026-10-30, the migration help site's root after one redirect to its start page (last verified 2026-10-30). Open the page before answering in that area, read the relevant section to its end, and give every condition it lists. Qlik Talend Data Integration gets broad guidance and pointers only: name the Qlik page, or say plainly what is not certain and where to check. "Ask your account team" alone is not an answer.

## Contents

1. Moving apps and tasks from Qlik Sense on Windows
2. Moving QlikView apps
3. Data Integration: gateways, subscriptions, existing tables and client-managed estates
4. A migration plan that can be checked
5. Before a change others depend on: impact analysis and lineage
6. When a pipeline pays off

## 1. Moving apps and tasks from Qlik Sense on Windows

- Tools and planned steps for moving Qlik Sense Client-Managed content to Qlik Cloud, and what each covers: the Qlik migration help site, `https://help.qlik.com/en-US/migration/`. Read its Qlik Sense Client-Managed pages before planning the move.
- Reload schedules and task dependencies during a move: the migration help site's pages on reload schedules, then the Qlik Cloud tasks page, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Refresh/refresh-work-with-tasks.htm`, for how tasks behave once there (owners and moves: `app-events-and-identity.md` section 2).
- Private and community content, and who owns each object after the move: Migrate apps from Qlik Sense Enterprise Client-Managed to Qlik Cloud, `https://qlik.dev/manage/migrate/qlik-cli-app-objects-migrate/`, and `app-events-and-identity.md` section 6 for the owner rule.
- Load script changes (file paths, statements and variables Qlik Cloud does not support): Load script modifications, `https://help.qlik.com/en-US/migration/Content/Global_Common/Migrate/migrate-load-scripts.htm`. The script work itself belongs to qlik-load-scripts-and-data-models.
- Section access after the move: a client-managed script that names `INTERNAL\SA_SCHEDULER` for reloads names no Qlik Cloud user. Qlik Cloud recommends a USER.EMAIL row with ADMIN for each person who edits and reloads the app. A GROUP row with ADMIN works too, and the page suggests a USERID row mapped to the identity provider's subject for migrations (`app-events-and-identity.md` section 8). The table design belongs to qlik-load-scripts-and-data-models.
- The source side (tasks in the Qlik Management Console, streams, the release the site runs): the Qlik Sense on Windows help site on help.qlik.com, the pages for the user's own release.

## 2. Moving QlikView apps

- Tools and routes for moving QlikView documents to Qlik Cloud, and what each covers (the user interface, the script, connections, users): the QlikView sections of the Qlik migration help site, `https://help.qlik.com/en-US/migration/`, and What's new in Qlik Cloud, searched for "QlikView" (`apis-tasks-and-automate.md` section 1).
- Reading another app's or document's data with Binary, and where each kind of file it reads can sit in Qlik Cloud: Binary, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Scripting/ScriptRegularStatements/Binary.htm` (answered 200 on 2026-10-31), read to its end. The script work belongs to qlik-load-scripts-and-data-models.

## 3. Data Integration: gateways, subscriptions, existing tables and client-managed estates

- Which gateway serves which job and where each runs: Data gateways, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Gateways/setting-up-gateways.htm`, then each gateway's setup page: Setting up Qlik Data Gateway - Direct Access, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Gateways/direct-access-gateway-setting-up.htm`, and Setting up Data Movement gateway, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Gateways/dm-gateway-setting-up.htm`, with its system requirements, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Gateways/dm-gateway-prerequisites.htm`.
- Where Direct Access runs. Setting up Qlik Data Gateway - Direct Access (address above), Last updated 10/30/2026, last verified 2026-10-30: "You can set up Qlik Data Gateway - Direct Access either on a Windows server or in a containerized environment." Each has its own setup workflow and software requirements, linked there.
- What an analytics subscription includes of Data Integration. Page: Qlik Cloud Analytics subscription options, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/subscription-options-analytics.htm`, Last updated 10/30/2026, last verified 2026-10-31: "All analytics subscriptions also include access to Qlik Talend Data Integration, allowing users to create QVD files in the Qlik Cloud data platform for use in analytics applications." Each tier includes the one below it. Starter lists "Data movement to Qlik Cloud from relational database sources and SaaS sources", and Premium adds "Data movement to Qlik Cloud from all sources, including SAP and mainframe sources". Before saying an analytics subscription lacks Data Integration, read that page.
- What each Qlik Talend Cloud subscription includes: Qlik Talend Cloud subscription options, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Admin/subscription-options-QTC.htm`.
- Using tables another tool already loaded into the data platform: Registering data that is already on the data platform, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/Onboarding/Registering-data.htm`.
- Moving a client-managed Data Integration estate (Qlik Replicate, Qlik Compose, Qlik Enterprise Manager) or Talend on-premises work: Migrating to Qlik Talend Cloud, `https://help.qlik.com/en-US/migration/Content/Migration/migrate-to-qlik-talend-cloud.htm`, and the Qlik Talend Cloud Migration Toolkit introduction, `https://help.qlik.com/en-US/migration/qtcmt-introduction`.
- Where Data Integration starts in Qlik Cloud: Introducing Data Integration, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/DataIntegration/Introduction/Data-services-introduction.htm`.
- Reloading an app when a pipeline updates its data: `apis-tasks-and-automate.md` sections 3 and 6.

## 4. A migration plan that can be checked

One sound way, from practitioners' practice, adapted to the size of the move. A single app needs only the first two points.

- **List and check.** List every app, script, task, connection and identity that moves. For each, write the check that shows it arrived working: the same figures compared before and after across every link of the model, not only row counts. Row counts can agree while a key joins nothing.
- **Follow changes.** Follow every changed or renamed field, key, connection or space to each copy and app that uses it (section 5).
- **Many apps and several developers: start with a table.** Give each app a planned outcome (move, rebuild or retire) and how sensitive its data is.
- **Two passes.** Pass one changes only what Qlik Cloud requires (connections, file paths, the script header, section access) and leaves the model and the sheets as they were. Standardizing comes later, app by app, with standards that also run on the old platform. Doing both at once stalls both and lets the developers drift apart.
- **Proof order.** Keep the original untouched as the reference until release, and reload both on the same day. Check first a case where the old app is right (the new one must match it exactly), then a case where it is wrong (the new one must fix it), then the selection path that broke before. Then look for whatever the comparison found in every other converted app.
- **After each app lands,** walk the app-event questions (tasks, data, section access, ownership, template apps, objects other skills hold).
- **Say what could not be checked** from here, and which page or test settles it.
- When it does not fit: one app nobody else depends on can do both passes together, and a new app has nothing to compare with.
- **Plans and messages for app owners** say what changes for them and what to do, in plain steps, with no Qlik terms they do not use.

## 5. Before a change others depend on: impact analysis and lineage

Page: Working with lineage and impact analysis in Analytics, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Catalog/work-with-lineage-impact-analysis.htm`. Last updated 10/30/2026. Last verified 2026-10-30.

- "Lineage represents the history of a field or dataset, back through applications and transforms, to the original data source."
- "Impact analysis shows a downstream view of a data element's dependencies - which databases, applications, files or links would directly or indirectly be impacted if the value or structure of that particular field was changed."
- So a lineage check cannot show what depends on a field. Before renaming or removing one, run impact analysis (Analyzing impact analysis in Analytics, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Catalog/impact-analysis2.htm`), then search the scripts that name it, since load scripts refer to fields by name. Keep old and new side by side until every user has moved (practice).
- Upstream questions (where a field comes from): Analyzing lineage in Analytics, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Catalog/lineage.htm`.

## 6. When a pipeline pays off

Broad guidance, Inferred from what the Data Integration pages describe, not a rule. A plain load into an app, from a connection or files, is enough for a few sources that one app uses. A pipeline in Qlik Talend Cloud pays off with many sources, changes captured often from databases, a warehouse or lake as the target, or tables that several apps and teams reuse. Say which applies, and say plainly when the plain load is enough.

A plain load reaches many sources through Qlik Cloud Analytics' own connectors. Page: Data sources in Qlik Cloud Analytics, `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Helpsites/Connectors_SaaS.htm`, Last updated 10/30/2026, last verified 2026-10-30:
- "The following data sources are supported in Qlik Cloud Analytics." Look the user's source up by name in that list. "Data source connectors that support Qlik Data Gateway - Direct Access are marked with an asterisk."
- "A tenant admin can enable or disable access to individual data sources via an API call." So a listed source can still be switched off on the user's tenant.
- "If your enterprise data source is located behind a firewall and can be accessed via Qlik Data Gateway - Direct Access, it is strongly recommended to connect to it via the Direct Access gateway."
- The list's "Office 365 Sharepoint" opens the Office 365 SharePoint Metadata connector, `https://help.qlik.com/en-US/cloud-services/Subsystems/Integrated_Web_Connectors_help/Content/Connectors_QWC_BuiltIn/Integrated%20connectors/Office-365-Sharepoint-Connector-integrated.htm` (Last updated 10/30/2026), which "does not support loading files from Office 365 SharePoint. You can use the Office 365 SharePoint storage provider connector to load files." That one: Office 365 Sharepoint, `https://help.qlik.com/en-US/cloud-services/Subsystems/Web_Storage_Provider_Connectors_help/Content/Connectors_StorageProvider/Storage%20provider%20connectors/Office365-Sharepoint-storage-provider-connector.htm` (Last updated 10/30/2026).
- Before saying a source needs an add-on, a gateway or a manual upload, find it in that list, and for SharePoint files the storage provider connector above, which the list does not show.
