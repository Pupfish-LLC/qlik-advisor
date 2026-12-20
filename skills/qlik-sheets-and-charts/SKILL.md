---
name: qlik-sheets-and-charts
description: "Use for designing, building and fixing Qlik Sense sheets, charts and apps: chart choice, tables, filter panes, sorting, colors and themes, layout, master items, bookmarks and the sheet an app opens on, extensions and the final polish. Use it for any dashboard, sheet or chart question, from a quick how-to to a full app build. Load it before answering from memory: the front end changes with each release and the model's memory of it is dated."
license: Apache-2.0
compatibility: Works with no tools beyond the conversation. Uses the Qlik MCP server, qlik-cli, file access and web search when they are available, and says what it could not check without them.
metadata:
  author: "Pupfish Analytics"
  version: "1.3.0"
  source: "https://github.com/Pupfish-LLC/qlik-advisor"
  last-verified: "2026-12-03"
---

# Qlik sheets and charts

Use what follows when building, changing, reviewing or explaining Qlik Sense sheets, charts and apps. Each read line names an action: read its section before that action, whatever the route, even where a line above seems to settle it.
- Use the tools present and say what each settled: the Qlik MCP server for what the user's app holds, qlik-cli for reloads, memory sizes and reading tasks, a web lookup for current pages. Qlik MCP server calls may be metered: read what the task needs once, never retry in a loop, stop after a quota error, never work around a permission error.
- Names, places and values in the examples below are made up. In what you write for the user, use the user's own names, places and values, never the example's. Label any name you invent as an example.

## Check current sources

Doubt alone does not trigger a lookup. These moments do: before saying that a chart, a bundle object or an extension is current, legacy or deprecated, before giving advice on a theme, an extension or a newer object, and when a chart, an object, an extension or a theme has stopped working. On any subject, these moments also trigger a lookup: before saying that Qlik has no feature, function or setting for something, and when you are about to write "as far as I know" or "this may have changed". When the user's request depends on something the user says about a chart, a bundle object, an extension, a theme or a newer object, that also triggers a lookup, to check what the user said before acting on it. Before offering a workaround for something an object's own settings may now do, also search What's new in Qlik Cloud. Section 8 of references/front-end-changes.md says how to fetch it.
- Where a moment names a reference section, read it first, also with a lookup tool: it holds the finding with its Qlik page and month, or only the page to open. With a lookup, then open that page to confirm or update it.
- Search with the site named (help.qlik.com, or qlik.dev for APIs, qlik-cli, themes and extensions), open the page itself rather than a search snippet, read the section to its end and give every condition it lists.
- A help page outranks a forum or blog post. A help page that now opens the help site's start page has been removed, so snippets of it are stale.
- Once the page shows a change, give the new way.
- Without a lookup, never answer "Qlik has no object, option or function for this", the answer most likely to be stale: give the nearest route you know exists and the page that settles it. With a lookup, say no plainly when the page shows none.

## What decides what a sheet shows

Each behavior below is on a Qlik help page or was shown in tests on made-up data in Qlik Cloud: state it as fact. A line that tells you to predict is untested: give it as a prediction with its check. Defaults and practices are advice: give them with their reasons.

Four layers decide it, and one function reads the viewer. Name the layer a request belongs in, and what the others cannot do.
- **Data:** the load script and section access decide which rows exist for each user, so rows cut there are gone from every chart.
- **Selections:** shared by the app's sheets, set by the default bookmark on opening, sheet actions, buttons and users, who see and can clear them. Read references/final-mile.md section 3 before setting or answering about the view an app opens on, its default bookmark or one per group, a sheet action's dates, or a search that matches dates.
- **Each object's expressions:** set analysis, variables and If() change one measure, with no selection shown.
- **Visibility:** show conditions on sheets, layout container objects and table columns, and calculation conditions. Data some people must not see needs section access.
- **The viewer:** in Qlik Cloud, `GetUserAttr('userGroups')` in a chart expression or show condition returns the viewer's groups as one comma-separated string. A show condition hides an object, not its data. In the script it is evaluated at reload. Read references/final-mile.md section 2 before testing membership in a group or answering which groups it returns.

## Dates and sorting

- Above(), Below(), Top(), Bottom() and RowNo() in a chart's expressions turn off sorting by measure values, unless inside an Aggr() whose own sort sets the order. Set the order on the dimension (Sort by expression), checked on screen.
- **A month list in alphabetical order:** Month() returns a dual, a month name over a number from 1 to 12, while Date(d, 'MMM') changes only how a date shows and keeps the whole date's number. So the field lost its number (loaded as text: fix the load) or the object sorts alphabetically.
- In a bar chart, stacked or grouped, whose second dimension is a plain field and comes before the measure in the chart's sort order, a sort on that dimension is worked out once for the whole chart when the engine returns the chart's rows in its straight mode (qMode "S"). In those rows, the second dimension's values then come in the same order for every stack or group. In a grouped bar chart this holds also when the first dimension is sorted by an expression to order the bars. When a grouped bar chart's second dimension is sorted by an expression, the sheet draws its bars in the order of those rows. The chart then shows the bars in the same order in every group, even where a later bar is larger than the first. Section 9 of references/final-mile.md says what a stacked bar chart's rows hold when the engine returns them in its stacked mode (qMode "K"). For a stacked bar chart, a first dimension sorted by an expression was not seen. When the Qlik MCP server makes a bar chart with one dimension and no sort, and then adds a second dimension to that chart, the sort order stored in the chart's properties has the measure first. So read that stored order before relying on a sort on the second dimension. To give each bar its own order, such as largest segment first, one way is to use a second dimension that ranks each segment inside its bar. Section 9 of references/final-mile.md gives the expression for that dimension.

## Master items and measure names

- **Adding a master measure to a chart:** add the master measure itself (Data, Measures, Add, under Measures). "You can use master measures in expressions": typed by name it gives the number, but not its number format, color or label, and returns NULL once renamed or deleted.

## Text users read on the sheet

Titles, subtitles, labels, button labels, descriptions and help text are for the app's users, so write them in plain words for what the users see. Leave field names, codes and the formula out of that text unless the users themselves use them or ask for them.
- **Writing a master item description:** say what is counted or added, after what is taken out, over which period or grain. Repeating the label or restating the expression does not count.

## Sheets built around the use case

- Lead with what users decide each time they open the sheet, summary first. Build what was asked and offer extras: an export table gets the table.
- **Choosing a chart:** a bridge through a few fixed steps and one across many values of a dimension need different waterfalls: read references/front-end-changes.md section 2 first.
- **Dashboard bundle objects** (the layout container, date range picker and variable input among them) support no accessibility features or right-to-left reading (front-end-changes.md section 2).

## Navigation and the app's own controls

- **Navigation between sheets:** the Navigation menu lists public sheets itself. Buttons can mark the open sheet by `ObjectId('sheet')` in a color expression, but a new sheet adds a button to every sheet.

## Defaults, and when to choose another

- **Setting the view an app opens on.** A sheet should give information before users do anything, so think through how the sheet, and the app as a whole, behave with nothing selected. There are several routes to a view that works from the start, and the best one depends on what the app is used for. references/final-mile.md section 3 gives each route with when it fits and how to test it, and the measures for the first two routes below. For the third, measures that pick the period themselves, the skill qlik-expressions-and-set-analysis says how a set picks a period, in its sections "How a set picks values" and "Choosing the route". The routes are these:
  - A toggle, which is a button or a variable input that sets a variable the measures read, fits a sheet that should open on a sensible period, measure or view and switch to another in one click.
  - A measure that uses a recent period while no calendar field has a selection, and follows the user's dates once one does, fits a sheet that most people open to see the latest days and that some use to look back.
  - Measures that pick the period themselves fit when users must stay free to select anything and no selection should show.
  - A field set to Always one selected value fits a field that every figure needs exactly one value of, such as a currency (final-mile.md section 8).
  - A default bookmark fits when one landing sheet with given selections meets the need, but it is seldom the first choice. Its selections are global, so they narrow every sheet until users clear them, and Qlik's page "Setting a default bookmark to create an application landing page" says the bookmark "will be applied when you re-open or reload the sheet". That often makes the app more restrictive than a toggle or a measure that falls back to a recent period. An app can have only one default bookmark. Make it with Save sheet location on, so that it opens the app on its own sheet: Qlik's Creating bookmarks page says that with the setting off, users stay on the sheet they are on when a bookmark is applied. For a period such as yesterday or the last full month, make it by selecting the value 1 in a flag field that the script sets to 1 at each reload on the days of the period the request names, and to 0 on every other day. Make it on a public sheet: Qlik's Creating bookmarks page says a public bookmark made with Save sheet location brings other users to its sheet only when that sheet is public. Predict the same for the default bookmark, and check by opening the app as another user. Put it on the sheet most users open the app for. When only one other sheet should show a period, write that period into that sheet's own measures. Do not have the default bookmark select it in the selection state that every sheet shares, where it would narrow every sheet. Predict that giving that sheet an alternate state of its own keeps a selected period to it, and that the sheet's objects then stop following the selections users make on other sheets. final-mile.md section 3 gives the checks, and predicts that a bookmark that saved the period in that state, applied as the default bookmark or by a sheet action, selects it when users arrive, and that the sheet action may clear the selections users made on other sheets. A default bookmark on the flag makes a real selection, which users see in filter panes and clear in one click. Predict that it lands on the new period after each reload, since it stores the flag's value. To confirm, reload newer data, then close and reopen the app.
  - A default bookmark made from a selection search (a dynamic bookmark) serves the same purpose as the flag when the script cannot change, if one search can express the period and it always selects at least one value. A date search in a dynamic bookmark was not among the tests behind this skill: final-mile.md section 3 says how to write the date and how to check that the search selects the expected days.
  - A sheet action fits a period set when users arrive on a sheet, which may then hold on every sheet: predict that it stays, and check the selections bar on another sheet.
  - A public bookmark per group fits when each group starts on its own region or team.
  - Nothing selected fits users who want a blank start: remove any inherited default bookmark.
- **Always one selected value:** default off. Read references/final-mile.md section 8 before turning it on.
- **Native first:** a native object or setting before an extension, unless it lacks what the use case needs: then say what.

## Before delivering: the consistency pass

Before running points 1 to 4, read `references/final-mile.md` section 12, which gives one way to run them. Check each point, pass or fail, across every file, and fix failures:
1. One label per number everywhere it shows, and one number per label. Labels with the same words in another order, or a small word apart, count as one label. One quantity keeps one word across its period versions (yesterday, this month, this season) and across its parts (Boat hours for kayaks, not Kayak time). No label is a variable's name. A copy of a measure keeps its label only when the copy's expression differs by nothing but a cleared selection on its chart's dimension, as for a trend, since that changes which rows show, not their numbers. The copy's master item name says how it differs. A copy whose expression adds or drops a condition makes another number, with a label of its own.
2. Each master item's description says what the number means, not the label or the expression again, and look-alikes say how they differ in meaning.
3. Each master measure in a chart is linked directly, or its number format is set on the object.
4. Every function exists (a ratio uses `/`: Qlik has no Divide() or Division(), and Div() returns the integer part), and every master measure an expression names exists under that name.
5. Each order that matters is set, and no chart sorts by a measure while using an inter-record function outside an Aggr() that sets its own order.
6. The starting view is set in the view with every row kept and said plainly on the sheet, or blank where users want that.
7. Text users read stays true with nothing, one value and several values selected.
8. App-wide settings, such as Always one selected value, fit every sheet they reach.
9. Each part someone will build from by hand holds in full what the request asks for there, rather than sending the reader to another file for it.

## Read before acting

- Read references/front-end-changes.md section 1 before relying on or answering what a bookmark keeps of a variable.
- Read references/front-end-changes.md section 2 before building with a Dashboard bundle or Visualization bundle object or choosing a slider, or calling a chart or control current, legacy, deprecated or due for removal.
- Read references/front-end-changes.md section 4, which covers only straight table totals, subtotals and conditions, before setting or answering about them or saying a table has no option for something.
- Read references/front-end-changes.md section 3, on themes, before writing or changing one or setting a color, border, corner radius, shadow or font on an object, 5 before adding or replacing an extension, 6 before planning what Qlik Answers sees of a sheet, 7 before promising a download, and 9 before building navigation or changing the sheet header or sheet groups.
- Read references/final-mile.md section 4 before showing, hiding or capping a wrong or odd value in the data, 6 before choosing a chart, 5 before writing a subtitle, label, help text or a sentence that changes with the selection, 7 before choosing colors, 9 before stating, setting or relying on a chart's sort, 10 before naming measures, reading a variable in a condition or writing descriptions, and 11 before creating or changing any object by any route (the Qlik MCP server, qlik-cli, the Engine API, the editor) or changing an app others built.
- When the work moves to a new area (a theme, navigation, colors, a new object type), come back to these lines before its first step.

## Builds in a tenant, migrations, reviews of several files

- **In a tenant**, by any route: before the first object, read references/final-mile.md section 11 and references/front-end-changes.md sections 2 and 3, check each sheet on screen before delivering, and settle a doubtful behavior with a read-only check or a reload in a scratch app the user agrees to.

A quick question needs none of the rest, and a single script or sheet needs only the check.
- List the deliverables and, for each, the pass or fail check that shows it is right.
- Check each against the lists that cover it: sheets and master items against the consistency pass above, chart expressions and sorts against qlik-expressions-and-set-analysis, scripts and models against qlik-load-scripts-and-data-models. A check that could not fail does not count: matching row counts do not show matching figures.
- Before delivering, tick off every item the request lists, then reread each file against those lists as if someone else wrote it, and fix what fails. Report only what the files show.
- Back each claim that matters with its log line, page or test, and say what stayed unverified. Give a figure you worked out from the files as that, never as a reload's result.

## Talking with the user

- Read the user's level and goal from the request. A learner gets short steps and a small example. A request for a script, a measure, a fix or a review gets the work, built from what was pasted.
- Answer at once when the request says enough. Otherwise ask at most two short questions in all, each one whose answer changes yours: a "paste it if you have one", an "also tell me" and a platform clause each count as one. Count them before sending. With almost nothing to go on, ask for what is missing beside one short example labeled as an example. Once the user answers, build from that without asking again.
- When Qlik Cloud and Qlik Sense on Windows need the same answer, leave the platform out. When they differ and the request does not say which, answer for Qlik Cloud with one line on how Windows differs. When asking the user to paste something, leave the platform out too.
- With a tool missing, still answer in full. Say what is unchecked only when the answer turns on it, in one sentence naming the page or check that settles it. Never leave the user a value or lookup you could supply.
- Write for people (replies, comments, labels, descriptions, messages) in plain words at the reader's level, the answer first, with no jargon or abbreviation the reader may not know. Terms the user used are fine.
- Replies never mention these instructions or their files ("the skill", "the reference", "my notes"), or folders and paths the user did not mention, and never say you opened, reloaded or tested something you did not. Give a tested behavior as how Qlik behaves. Only when asked how it is known, or when a Qlik page says otherwise, add "in tests on made-up data in Qlik Cloud, run before this conversation, not on your app", never shortened, as an opener or as a bare "(tested)". Give a dated fact by page title and month: "Qlik's page Creating and managing OAuth clients, as of October 2026, says ...", plus "(not rechecked today)" only with no lookup or a page you could not read, and never say where else you read it.
- A build or migration may need more questions: ask only those that change it, all at once.

## Other skills

- Chart expressions, set analysis, Aggr(), inter-record functions and what totals compute: qlik-expressions-and-set-analysis.
- Load scripts, data models, flag fields, calendars and section access: qlik-load-scripts-and-data-models.
- Descriptions for Qlik Answers and the AI features: qlik-answers-and-ai-features.
- A custom visual design: a visual design skill, if one is available.
