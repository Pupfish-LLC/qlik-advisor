# Qlik Cloud scripts

Read this before you move a script or a file to Qlik Cloud, write a Binary, read a set of files that grows, write an on-demand template script, or tell a user that Qlik Cloud cannot do something. Each rule here is Qlik's product rule as its page stood on the date given, or a test result from that day, and Qlik changes these rules in its releases. So before you rely on one, read its page again, and when you give it to a user, give the page's name and its date.

## 1. Where current facts live

Your training ends before Qlik's latest releases, and the answer most likely to be out of date is that something does not exist or cannot be done. Read Qlik's current page on it before you give that answer.

- **Qlik's help for Qlik Cloud** starts at https://help.qlik.com/en-US/cloud-services/ . Each script statement, function and system variable has its own page under `Subsystems/Hub/Content/Sense_Hub/Scripting/`. Each page shows a date it was last updated, but in the readings for this file, most pages read on the same day showed the same date, whatever their subject, so that date most likely marks when Qlik last published its help, not when that page's text changed. When you cite a page, give the date you read it rather than the date the page shows. When a search does not find a page for a statement or function, the page may still exist under another title, so before you say that the statement or function does not exist, search the help site itself for its name.
- **What's new in Qlik Cloud**, at `.../Sense_Hub/Introduction/saas-change-log.htm` under that address, fills in its list with a script in the browser, so a plain fetch of that address shows its filters and no items. Its feed, the same address with `.rss` added, listed 729 items with their titles, dates and descriptions in a fetch on 2026-11-24, from February 2021 on, with from 11 to 29 new items in each month from January to October 2026. Its copy at the same address ending in `.md` in place of `.htm` also holds every item with its date. Both held every item in fetches on 2026-12-09, the `.md` copy in about one megabyte and the feed in about 2.7 megabytes, so fetch the `.md` copy first and the feed if that fails. Search the copy you fetched for the statement, function or feature by name.
- **Qlik's developer changelog**, https://qlik.dev/changelog/ , which the What's new page links to, covers the APIs and qlik-cli.
- **Qlik's Load script modifications page**, https://help.qlik.com/en-US/migration/Content/Global_Common/Migrate/migrate-load-scripts.htm , lists what Qlik Cloud does not support in a script (section 2).
- **Qlik Sense on Windows** has its own help for each release, such as https://help.qlik.com/en-US/sense/May2026/ for May 2026, and its rules on paths and section access differ from Qlik Cloud's. Ask which release the user runs when the answer turns on it.
- **The capacity limits page**, `.../Sense_Hub/Introduction/qcs-specs-capacity.htm`, holds the limits on an app's size, a reload's memory and a reload's time, which `references/large-apps-and-qvds.md` section 1 covers.

These items from the feed, read on 2026-11-24, each change an answer a model may give from memory. Every item in the feed notes that a feature may reach some regions later.

| Date in the feed | Item in the feed | What it changes |
|---|---|---|
| June 16, 2026 | Script: New Exit Error statement | A script can end the reload as failed with its own message, which `references/script-statements.md` section 7 tested |
| February 19, 2026 | New script and chart functions | Quarter() returns a date's quarter from 1 to 4, and MakeGeoPoint(), MakeGeoLine(), MakeGeoPolygon() and MakeGeoRegion() check geographic data written as JSON. `Quarter(MakeDate(2026, 8, 15))` returned 3 in a test reload on 2026-11-24 |
| February 4, 2026 | Option reload of ODAG generated apps | An on-demand app can be made reloadable, with its script kept in it. This is an option in the dialog of the on-demand app navigation link |
| December 11, 2025 | Script-only variables and drop mapping tables | A mapping table can be dropped once it is no longer needed, and a script can have variables that do not appear in the finished app |
| December 11, 2025 | Dynamic reload engines for all reloads | Every reload, one started from the script editor included, runs on an engine of its own, the item says, except in Qlik Cloud Government, where the feed lists the same change on February 12, 2026 |
| August 12, 2025 | Window script function enhancements | Window() can work through rows in the order of a sort expression |
| July 15, 2025 | Include and reuse editable scripts | A script made in the catalog can be included in another script by its ID, as `$(Include=script://...)`, which Qlik's Include page shows |
| June 24, 2025 | Reload-time variable updates and variable constraints | A reload started through the Reloads API can set variables, and a script can constrain the values they may take |
| February 20, 2025 | Custom group support for Section Access | Section access can match GROUP against custom groups, as `references/section-access.md` section 4 says |
| January 28, 2025 | Native support for regular expressions | Load scripts and chart expressions have functions for regular expressions |

Two of these items were checked for this file against more than the feed: Quarter() by the test reload, and the `script://` form against Qlik's Include page as read on 2026-11-24. Exit Error was tested earlier, as `references/script-statements.md` section 7 records. Before you use any of the others, read its own page for its name and arguments.

## 2. What Qlik Cloud does not support, and how each kind fails

Qlik's Load script modifications page (last updated 2026-11-20, read 2026-11-24) says Qlik Cloud does not support Windows file system paths in functions, statements and variables, and that library connections take their place, such as `lib://DataFiles/myData.txt`. In a space, the connection's name starts with the space's name, as in `lib://Coop:DataFiles/hives.csv`. The page also says that nothing shows a variable, statement or function to be unsupported while you edit the script. The kinds fail differently:

| What is unsupported | Names on the page | What happens |
|---|---|---|
| A statement | Execute, and Connect in every form but `LIB CONNECT TO`, the only form Qlik's Connect page (last updated 2026-11-23) says Qlik Cloud supports | The page says it produces an error when the script runs, with the message in the script log |
| A variable | Floppy, CD, QvPath, QvRoot, QvWorkPath, QvWorkRoot, WinPath and WinRoot | The page says it gives no error and no log entry, and returns NULL. In a test reload, `$(QvWorkPath)` expanded to nothing |
| A function | GetFolderPath(), DocumentPath() and GetRegistryString() | The same. In a test reload, DocumentPath() and GetFolderPath('Desktop') returned NULL, and the log showed no error or warning. GetRegistryString() was not run in a test reload. The page also calls it a QlikView function, so Qlik Cloud may not know the name at all. In that case a call to it would be a syntax error and not a NULL, since a call to a name that is not a Qlik function is a syntax error (`references/script-statements.md` section 6) |
| A Windows path in a LOAD | a drive path such as `C:\...`, and by the page a network share too, which was not run | In a test, the reload failed at that LOAD with `Error: No qualified path for file: C:\...` and then `Execution Failed`, after the loads before it had run and stored their files |

So a path built from an unsupported variable, such as `'$(QvWorkPath)\data.csv'`, becomes `\data.csv` or another wrong path, since the variable expands to nothing. Going by the table above, a LOAD that reads that path would then fail or read the wrong file, and it would do so at a line far from the variable. That was not run. The page lists what does work with a `lib://` path: `$(include=...)`, Binary, Directory, LOAD from, Store into, and For each with a file or directory mask. It also lists as working with a `lib://` path the file functions, such as FileSize(), FileTime(), FileDir() and FilePath(), and the QVD file functions, such as QvdCreateTime(). Store into can write QVD, Parquet, CSV and TXT files, the page says.

## 3. Moving a script from QlikView or Qlik Sense on Windows to Qlik Cloud

These steps follow from section 2 and from the parts of the skill this file points to. They are one sound order, not the only one.

1. Replace every Windows path, network shares included, with a `lib://` path to a connection, in every LOAD, STORE, Directory, Binary and include, and in every variable that builds a path.
2. Search the script for each unsupported variable and function in section 2's table, since the Load script modifications page says each returns NULL with no error, and GetRegistryString() may instead be a syntax error, as the table says.
3. Replace each Connect that carries a connection string, such as ODBC CONNECT TO or OLEDB CONNECT TO, with `LIB CONNECT TO` and the name of a data connection made in Qlik Cloud, and remove Execute. A data connection is made in Qlik Cloud, and the script only names it.
4. Check that each include ran, since in a test a plain `$(Include=...)` of a file that was not at its path ran nothing and the reload succeeded (`references/script-statements.md` section 7). `$(Must_Include=...)` fails the reload instead, as Qlik's Include page says and the same section tested.
5. Reload and read the log, then prove the result against the old app as `references/checking-and-reviews.md` section 2 says, since a reload that succeeds proves little.
6. Read each security table again under `references/section-access.md`, since Qlik's page says section access set up for Qlik Sense on Windows will not work in Qlik Cloud, where an identity provider, not the proxy service of Qlik Sense on Windows, says who someone is.

A file that something else keeps rewriting, such as a spreadsheet a team saves each week, is best read through a connection to the place where each new version lands, since a copy uploaded once keeps that day's content. A copy fits a file that no longer changes. That is reasoning, not a page or a test.

## 4. Binary

Qlik's Binary page (last updated 2026-11-23) says Binary loads the data of another Qlik Sense app or QlikView document, its section access data included, and no other part of it, such as its sheets, its charts or its master items. Only one Binary is allowed, and it must be the script's first statement, even before the SET statements that usually open a script. Its syntax is `binary [[path] filename]`. The file name ends in .qvw or .qvf, or it is the ID of an app in a space of the tenant, which needs no path, and with no name Binary loads the app that holds the statement.

- **A QlikView document or a .qvf file** cannot be put in DataFiles, Qlik's Binary page says. It goes on a file share, and the Binary page names AWS S3 and Google Drive, and Binary reads it through a `lib://` path to a data connection to that share. Whether any other place can serve was not checked. No Binary of a file was run here.
- **An app in the tenant** is named by its ID, which Qlik's Binary page says shows in the address of the open app, as in `Binary [4f1c2e8a-7b3d-4c9e-a6f0-2d8b5e1c7a94];`, an ID made up for this file. That form was tested.
- **A Binary that is not first** did not fail the reload. In a test, `SET vNote = 1;` followed by a Binary gave the warning `BINARY statements must be the first statement. Otherwise it is ignored.`, the reload succeeded, and the app was left with no data, the data of its last reload gone with it. So read the warnings of a reload that has a Binary, and count its tables afterwards.
- **A script made in Qlik Cloud,** rather than an app, is the subject of a note on Qlik's Binary page. The note says that loading scripts with binary statements is not supported, and that since a script stores no loaded data, loading from one that holds a Binary results in empty tables. Whether the page means a script that holds a Binary or a Binary that names a script is not clear, and neither was run.

In a test, a Binary of an app with section access in the same shared space, by that app's ID and with nothing after it, gave a copy that showed the account that ran the test the same rows the source showed it, three hives of nine, which that account reached in the source through a GROUP row. So the copy is reduced as its source is, and changing who sees what in the copy means a security table of its own after the Binary, which was not run.

## 5. Sets of files that grow

Read a set of files, such as one file a month, with one load for each file a mask finds, so a new month needs no change to the script. The loads append to one table because their fields are the same, as `references/model-wiring.md` section 4 says.

```
FOR EACH vFile IN FileList('lib://Coop:DataFiles/weighings/*.csv')
  Weighings:
  LOAD HiveID, WeighedOn, Kilos
  FROM [$(vFile)] (txt, utf8, embedded labels, delimiter is ',');
NEXT vFile
```

On a space's own DataFiles connection, in a test, `*` and `?` in a FileList() mask each found both files in a subfolder, and `*` in a FROM path read both. Qlik's For Each page (last updated 2026-11-23) still warns that the Qlik Web Storage Provider Connectors and other DataFiles connections do not support masks with `*` and `?`, while its own examples and the Load script modifications page's table use masks with library connections. So on any connection, make the first reload write each file name the loop finds with TRACE, and when a mask finds nothing, list the files in a small inline table and loop over that. In a test, `LET vFileName = SubField('$(vFile)', '/', -1);` followed by `TRACE File found: $(vFileName);` printed the file's name, and the LOAD after it ran. In the same test, `TRACE $(vFile);`, whose text held the full `lib://` path, also printed whole and let the LOAD after it run, although `references/script-statements.md` section 10 found that a `//` elsewhere in a TRACE's text swallows the next statement, so the name alone is the safer form.

## 6. Where the app runs

`GetSysAttr('spaceType')` works in a script and in a chart. In a test it returned the text `shared` in a shared space. Qlik's GetSysAttr page (last updated 2026-11-23) says spaceType is defined only for an app in a shared or managed space, that an empty value in Qlik Cloud means a personal space, and that in Qlik Sense Client-Managed the function returns only empty values. What it returns in a managed space was not run, so write it with TRACE once before a script compares against it.

In an app in a shared space, a path that names that space, such as `lib://Coop:DataFiles/hives.csv` in the space Coop, reads that space's data files. A path that starts `lib://DataFiles/`, such as `lib://DataFiles/hives.csv`, does not read them, so a LOAD of a file that is only there fails with `Cannot open file`. Qlik's Store page lists that form as the personal space, which was not tested. A path that names a space is predicted to go on reading the named space after the app is moved or published, so a copy published to a managed space would still read the shared space its paths name, or fail when the reload's owner cannot read that space. That needs a managed space and publishing, and was not tested.

## 7. On-demand template scripts

An on-demand template app's script reads the values a user selected in the selection app through bindings. Qlik's page on binding expressions describes them (read on 2026-11-24, when it gave 2026-11-23 as the date it was last updated). `$(odag_Apiary)` is replaced by the selected and optional values of the field Apiary in the selection app, each in single quotes and separated by commas, so it goes straight into a SQL list: `WHERE Apiary IN ($(odag_Apiary))`. Do not store the binding's quoted list in a variable with SET before the SQL statement uses it. In a test reload, a SET statement whose value was one quoted value on its own lost its quotes, while a SET statement whose value was a list of more than one quoted value kept them, so a selection of one value would reach the SQL without its quotes. No on-demand app was generated in that test, so this case is predicted. The prefix `odagn_` is replaced by the same selected and optional values in their numeric form, with no quotes around them.

When nothing is selected in a field, `odag_` holds all of its values and `odags_` none, the page says, and it gives `WHERE ($(odagscnt_Apiary) = 0 OR Apiary IN ($(odags_Apiary)))` as a way to load everything in that case with a shorter query than one that lists every value through `odag_`. The administration skill warns that such a list can be left empty, `IN ()`, which many SQL databases reject. With `$(odag_Apiary)[1+]`, the page says, the selection app must have a field named Apiary and the user must select at least one of its values before the on-demand app can be made. Neither form was run here. A binding can be followed by settings that change the quote around each value and the delimiter between values, as in `$(odag_Apiary){"quote": "|", "delimiter": ";"}`, the page's own example with this file's field, which was not run here. The page says the default quotes and commas work for most standard SQL databases, but might not work for some SQL databases, and do not work for many other sources, such as NoSQL and REST sources, which need such settings. The prefixes for optional values and `noValue` are in the administration skill. On Qlik Sense on Windows, Qlik's section access page for May 2026 says a template app with section access needs INTERNAL\SA_API as ADMIN in its security table.

## Limits

The tests behind this file did not run these: a Binary of a .qvw or .qvf file, a Binary of an app in another space, a network share path in a LOAD or in `$(Include=...)`, the unsupported names other than QvWorkPath, DocumentPath() and GetFolderPath(), a reload on a connection other than a space's own DataFiles, a test in a personal or managed space, a reload from the data load editor, a reload started by someone other than the app's owner, and the making or reloading of an on-demand app. Every page-based rule here is as the page stood when read, on the dates given.

## Sources

Qlik's pages, read 2026-11-24 with the date each showed. The pages under https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/ are these: Introduction/saas-change-log.htm and its feed saas-change-log.htm.rss, Scripting/ScriptRegularStatements/Binary.htm (2026-11-23), Scripting/ScriptRegularStatements/CONNECT.htm (2026-11-23), Scripting/SystemVariables/Include.htm (2026-11-23), Scripting/ScriptControlStatements/For%20Each.htm (2026-11-23), Scripting/Security/manage-security-with-section-access.htm (2026-11-23), Scripting/SystemFunctions/GetSysAttr.htm (2026-11-23), LoadData/bind-expressions-OnDemand-template-app.htm (2026-11-23), Introduction/qcs-specs-capacity.htm (2026-11-23). Load script modifications, https://help.qlik.com/en-US/migration/Content/Global_Common/Migrate/migrate-load-scripts.htm (2026-11-20). Managing data security with Section Access for Qlik Sense May 2026, https://help.qlik.com/en-US/sense/May2026/Subsystems/Hub/Content/Sense_Hub/Scripting/Security/manage-security-with-section-access.htm (2026-11-13).
