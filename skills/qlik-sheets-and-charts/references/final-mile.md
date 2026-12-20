# Final mile: practices that make an app easy to use

Mostly evergreen. Recommended practices with their reasons and the cases where they do not fit, the facts behind them with the Qlik Cloud help page that states each one (read 2026-10-30), the tested expressions with what the tests showed, and the method behind the consistency pass. Product rules a release could change that SKILL.md points to here (the viewer's groups, default bookmark rules, Always one selected value, default sorting, what each route for changing objects can do) carry their page's address, its "Last updated" stamp and the date last verified, so an audit can update them. Addresses are under `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/`. Status, deprecations, and theme, table and extension settings are in references/front-end-changes.md, each with its date. The Qlik Sense on Windows May 2026 copies of the bookmark, Always one selected value, sheet action, sorting, master item and best practices pages said the same when compared on 2026-10-29, except where a line names Qlik Cloud or Qlik Sense on Windows.

Examples use a made-up kayak rental chain: sites, boat types (kayaks, canoes, paddleboards), rentals (each one an outing), boat hours and rental income. Each is one way among several. Use the user's own names, never these.

Contents
1. Why the final mile matters
2. What decides what a sheet shows, and content per viewer
3. The starting view
4. Sheets built around the use case
5. Text users read
6. Chart choice
7. Color and ink
8. Filters
9. Sorting
10. Master items and measure names
11. Inherited apps and changes by any route
12. The consistency pass
13. What other skills hold

## 1. Why the final mile matters

By the time a data model is right, the front end often gets rushed. What users then meet: too much on each sheet, labels that disagree, charts and sheets that were not made to work together, master items started with good intentions and then left out of order, and an app that opens on all the data so they must filter before anything makes sense. Users judge the whole app by this last stretch, so it is worth a deliberate pass before delivery.

## 2. What decides what a sheet shows, and content per viewer

**Four layers.** Sheet requests usually go wrong at a boundary between them: rows cut from the load to make an opening view, one default bookmark asked to open each person on their own data, or "no function returns the viewer's groups" when a show condition can read them. Place each request in its layer before building, and say what the neighboring layers cannot do.

| Layer | Set by | Applies to | Users see it and can undo it |
|---|---|---|---|
| Data in the model | The load script and section access | Which rows exist, for each user | No. Rows cut there are gone from every chart, and every total that held them changes |
| Selection state | The default bookmark when the app opens, sheet actions when users arrive, buttons, users | The app's sheets | Yes, in filter panes and the selections bar |
| Each object's expressions | Set analysis, variables, If() | One measure | No selection shows, so the sheet must say in words what period or group it shows |
| Visibility | Show conditions on sheets, layout container objects and table columns, calculation conditions | One sheet, object or column | Hidden, not protected |

**Facts.**
- Sheet show condition (Styling sheets page): "The sheet is only shown if the expression evaluates as true. Hiding a sheet does not hide or exclude data in an application."
- Layout container (Layout container page): "You can use conditions in the layout container to control which visualizations display. For example, you could show visualizations based on: Which user is accessing the chart. The value of a variable." It is a Dashboard bundle object (references/front-end-changes.md section 2).
- Table column: Show column if, under the column's Presentation properties (references/front-end-changes.md section 4).
- Calculation condition (Customizing data representation in a straight table page): "If the condition is not fulfilled, the message or expression entered in Displayed message is displayed." The page suggests it for a chart that is slow on a large amount of data, hidden "until the user has filtered the data to a more manageable level by applying selections". The same use fits a chart that would mislead until users narrow the data, such as a selection finer than the chart's grain. Predict that other charts carry the same setting among their add-ons, and check the object's properties.

**Worked example, one way among several.**
> "Site managers want the rentals sheet to open on the latest day, and head office wants a Staff costs sheet the others do not see."
```
Opening view (selections): one default bookmark for everyone, selecting the
  latest-day flag. It cannot differ by person.
Staff costs (visibility): a show condition on the sheet. It hides the sheet, but
  anyone who can open the app can still build a chart on staff costs. If the
  costs must stay private, that is section access (data).
```

**Content per viewer.** Route by what must differ:
- The data each person may see: section access (qlik-load-scripts-and-data-models).
- What each person sees on screen: GetUserAttr() in a show condition on a sheet, a layout container object or a table column, or in a title.
- Where each group starts: a bookmark in Public or Community per group, shared with a link, or users' own private bookmarks. Sharing links to bookmarks page: "You can create and share links to bookmarks in Public or Community." and "Using the link takes users to the application with the bookmark applied."

**The viewer's groups.** Page: `Scripting/SystemFunctions/GetUserAttr.htm` (GetUserAttr script and chart function), section "User attributes that can be returned by the GetUserAttr() function", row userGroups. Last updated: 10/30/2026. Last verified 2026-10-30. Kept here in the page's words because SKILL.md points here and a question about who is viewing often reaches only this skill.
- As of 2026-10-30, the page says of 'userGroups': "Returns a comma-separated list of groups in a string. By default, `GetUserAttr` returns IdP groups unless the `QlikCloudGroupMode` system variable is set in a load script statement." IdP is the identity provider. The page's example sets `QlikCloudGroupMode` to 2, so that userGroups returns "both the IdP and custom groups to which the user belongs".
- Qlik Sense on Windows: "If you use this function in Qlik Sense Client-Managed, it returns only empty data values."
- In the script it is evaluated at reload: "Each time the application is reloaded, the attributes are evaluated and added to the application."
- The same function returns the viewer's language ('userLocale') and time zone ('userZoneinfo'), for titles in their terms.
- The identity rules behind the groups: qlik-cloud-administration.

**Testing membership in a group.** In tests in Qlik Cloud (one account), the string was one text with some commas followed by a space, while the page's example result has none. This form allows for both:
```
Staff costs sheet, Show condition (Qlik Cloud):
  =Index(',' & Replace(GetUserAttr('userGroups'), ', ', ',') & ',', ',Head office,') > 0
```
Head office stands for the user's own group name, written as the text object below shows it. Wrapping the list and the name in commas matches whole group names only, and Replace() drops the space that follows some commas. Predict that this is true for a member of the group and false for everyone else. To confirm, show `=GetUserAttr('userGroups')` in a text object for a test user and read the exact text. Note for the app owner, in plain words: "This hides the Staff costs sheet from everyone outside the Head office group. They could still build their own chart on staff costs. If the costs must stay private, the data itself needs to be restricted."

**Drill-down groups.** Drill-down groups page: "If the currently made selections cause the field to have only one possible value, the next field in the list is used instead, provided that it has more than one possible value." It goes on: "If no field in the list has more than one possible value, the last field is used anyway."

**Drill-down and section access.** Predict that a drill-down from region to site serves both users who see every region and users whom section access limits to one region, who start on its sites. Check it with one limited user before relying on it.

**A drill in one click, an option.** Where confirming a drill-down selection is a real hurdle, two charts in a layout container can stand in, swapped by show conditions on the upper field's possible values: the boat type chart while `GetPossibleCount(BoatType) > 1`, the boat model chart while `GetPossibleCount(BoatType) = 1`, and a button above the model chart that clears BoatType to go back. GetPossibleCount() "Returns the count of possible values" (field functions table on the GetSelectedCount page). Predict that one click on a bar switches the charts with no confirm step, and check it on the sheet. Costs: no breadcrumbs, a button as the only way back, and two charts to keep in step. Choose the drill-down group when those costs outweigh the click.

## 3. The starting view

**Practice.** A sheet should give information before users do anything, so think through how each sheet, and the app as a whole, behave with nothing selected. Make each sheet open on a view that already works, usually the latest period that suits the use case, and let users change the filters from there. The routes below get there in different ways, and the best one depends on what the app is used for. Keep a blank start where users want one.

**Facts.** Pages: `Bookmarks/set-default-bookmark.htm` (Setting a default bookmark to create an application landing page) and `Bookmarks/create-bookmark.htm` (Creating bookmarks). Last updated: 10/30/2026. Last verified 2026-10-30. As of that date:
- "When you open the application, the layout state and the selection state of the default bookmark are used." Without a default bookmark, the app overview is shown.
- "You can only set one default bookmark for an application." A duplicated app keeps it. So one default bookmark cannot open each person on their own data (section 2 has the routes for that).
- Users can clear the default bookmark's selections while viewing a sheet, and "the bookmark will be applied when you re-open or reload the sheet".
- "If you have the same application open in an active session in another tab, the default bookmark will not override the selections made in the other tab." So an app open in another tab keeps its selections, which is why the page's test is to "close and then reopen the application."
- In Qlik Cloud, a bookmark is removed as the default from the Bookmarks window of an unpublished app. On Qlik Sense on Windows (May 2026 help), "You can only set or remove a default bookmark in an unpublished application."
- A bookmark can hold static values, dynamic selections made with a selection search, or both. "The search needs to result in at least one selection when creating the dynamic bookmark."
- "Save sheet location: Toggle this on if you want the bookmark to switch to the sheet that was open when it was created."
- Selection states page (`Selections/selection-states.htm`, Last updated: 10/30/2026, last verified 2026-10-30): "Selections are global. This means that when you make a selection in a visualization, the selection is reflected in all related visualizations, no matter what sheet they are on." So the one default bookmark opens the app on its sheet, and its selections then hold on every other sheet. Put it on the sheet most users open the app for. When only one other sheet should show a period, write that period into that sheet's own measures. Do not have the default bookmark select it in the default state, which is the selection state every sheet uses unless the sheet is given another state, since a selection there narrows every sheet that uses that state. Giving that sheet an alternate state of its own, as below, is predicted to keep the period to that sheet too, without narrowing the other sheets. Predict that a selection made by a sheet action (Apply bookmark, or Select values matching search criteria) stays when users leave that sheet, since selections are global. Check this prediction by leaving the sheet and seeing whether the selections bar still shows the selection. So while every sheet shares one selection state, a selection cannot keep a period to one sheet. To keep a period to one sheet, write it into that sheet's own measures, or give the sheet an alternate state of its own. Qlik's "Using alternate states for comparative analysis" page (`Visualizations/alternate-states-comparative-analysis.htm`, Last updated: 2026-12-08, read 2026-12-08) says that when a state is applied to a sheet, every visualization on the sheet inherits it unless another state is applied to that visualization, and that a visualization with a state applied reflects the selections made in that state. The Creating bookmarks page says a bookmark shows the alternate states it saved, with the set expression of each state's selections. Predict that a period selected in the sheet's state, by a filter pane on that sheet or by a bookmark, narrows only the objects in that state, and that those objects no longer follow the selections users make on the other sheets. Check both: select the period on this sheet and read a chart on another, then select on another sheet and read a chart on this one. A filter pane needs users to act, so for the sheet to open on the period, something must select it in the sheet's state when users arrive. Predict that a bookmark that saved the period in that state does it, applied as the default bookmark or by the sheet action Apply bookmark, and that a default bookmark used this way narrows no sheet in the default state. Check this prediction by closing and reopening the app: a chart on this sheet should show the period, and a chart on another sheet should not be narrowed to it. The Creating bookmarks page says of its Apply bookmark option, "Any previous selections are cleared." So predict that the sheet action may clear the selections users made on other sheets each time they arrive at this sheet. The alternate state was meant to keep this sheet from changing what the other sheets show, and a sheet action that clears their selections changes it. Check it by selecting a value on another sheet, going to this sheet, and seeing whether the selections bar still shows that value. The same alternate states page says that a variable expanded with no state named, as in `$(vMyVar)`, is expanded in the default state, and that `$({MyState} vMyVar)` expands it in the state MyState. So predict that a measure on that sheet that reads a variable, such as vNoOutingDate in the fallback measure below, sees the default state's selections through it unless the expansion names the sheet's state. Creating bookmarks page: when a bookmark is made with Save sheet location on "and its target sheet is public", other users "are brought to that sheet when they open the bookmark". Predict the same for the default bookmark: set it on a public sheet, and check by opening the app as another user.
- Exploring with selections page: "If a master dimension exists in the asset library for the corresponding selection, then the label for that master dimension will be displayed in the selection bar." So a flag users see in the selections bar can carry a plain label.
- What's new in Qlik Cloud lists "Application preview: View a sheet while the application loads" under November 19, 2026. The Configuring application previews page (`Apps/set-preview-sheet.htm`, Last updated: 2026-12-17, last verified 2026-12-18) says "Preview is not supported for applications using Section Access."

**Routes, with when each fits.** No route is the default. Choose by what the app is used for and by how its sheets should behave with nothing selected. A default bookmark fits less often than the toggle and the measure that falls back to a recent period, the first two rows of the table: its selections are global, so they narrow every sheet until users clear them, and they apply again when users reopen or reload the sheet, which often makes the app more restrictive than either of those two routes. This section gives the measures for the toggle and the fallback, each with how it was tested, under "A toggle tied to a variable" and "A recent period while nothing is selected", below. The controls that can set the toggle's variable, such as a button, a slider or a variable input, are not all native to Qlik Sense. Section 2 of references/front-end-changes.md, under "Controls that set a variable or switch a view", gives for each whether it is native or comes from the Dashboard bundle.

| Route | Fits | Does not fit | How to test |
|---|---|---|---|
| A toggle: a control sets a variable that the measures read, and the variable's default value gives the view the sheet opens on until users change it. The sheet action Set variable value puts the default back each time users go to the sheet | A sheet that should open on a sensible period, view or measure and let users switch to another period, view or measure in one click | A start that must show as a selection in filter panes, since a variable selects no value | Open the sheet: the default view shows. Click each choice and check in a straight table that the measures' figures change to match it |
| A measure that uses a recent period while no calendar field has a selection | A sheet that should open on a recent period and follow any date users pick | Sheets where every object, filter panes included, must show the same period | Open with nothing selected, select a month, then clear it |
| Measures that pick the period themselves | Users must stay free to select anything, with no selection shown | Apps where users expect their date selection to drive every chart | Select another period and read each chart |
| A field set to Always one selected value (section 8) | A field that every figure needs exactly one value of, such as a currency | A field that any sheet compares or totals across values | Open the published app as a consumer: one value is selected, and it cannot be cleared |
| Default bookmark selecting a flag the script sets at each reload on the period the request names | One landing sheet whose period should move with each reload, where the need is met by a real selection: filter panes show it, every object follows it and users clear it in one click | Apps where nobody can change the script, which sets the flag. Apps whose other sheets users explore on selections of their own, since its selections hold on every sheet until users clear them and apply again when users reopen or reload the sheet | Reload with data that holds a day later than the one flagged now, close and reopen the app, and see that later day selected |
| Default bookmark with static selections | A fixed start, such as one site | A period that moves with new data | Close and reopen the app |
| Default bookmark made from a selection search (a dynamic bookmark) | A period rule one search can express, when the script cannot change | A rule the search cannot express, or a search that may select nothing | Reload newer data, reopen, check the selection moved |
| Sheet action: Apply bookmark, or Select values matching search criteria | A period set when users arrive on a sheet, which may then hold on every sheet (predicted above) | A period only that sheet should show, and embedded sheets and mashups, where sheet actions do not run | Navigate away and back to the sheet, then read the selections bar on another sheet |
| A Public or Community bookmark per group, shared by link | Each group starts on its own region or team | Data a group must not see, which needs section access | Open the link as a member of each group |
| Nothing selected | Users who want a blank start | Most apps for a recurring task | Reopen the app: the overview shows |

**A default bookmark on a flag, and its prediction.** A bookmark stores field selections, so predict that a bookmark selecting the flag value 1 lands on the newly flagged period after each reload, when the script moves the flag. This has not been tested yet: check it once in the user's app by reloading with a newer day, then closing and reopening the app.

**Setting the period a sheet opens on.** Open on the period the request names (yesterday, the last full month, the season so far), not simply on the latest data. Keep the opening period in the view and every row in the load. Rows cut from the load to shape the opening view are gone from every chart in the app, for every user, and every total that held them changes. Removing rows is a data scope decision for the owner: written in the script, said on the sheet. Use one calendar field on every sheet, so a period chosen on one sheet holds on the next. Leave users' own selections alone when a sheet opens unless the sheet's purpose needs a period.

**Sheet action details** (Adding actions to sheets): "You can set actions to sheets that trigger when users navigate to the sheet." "The actions are performed in the order they are listed under Actions." "All expressions used in sheet actions are evaluated before the actions are performed", so one action cannot use another's result. Select values in a field: "It is not possible to use fields with date, timestamp, or money data type." For a date period, use Apply bookmark, or Select values matching search criteria, whose section lists no such limit (test it on the field). An expression used in a search is enclosed in single quotes. "Sheet actions are not triggered if the sheet is an embedded sheet or in a mashup." Predict that a sheet action runs each time users arrive, as the page says. When one seems not to, check it in a fresh session (sign out and in, or as another user) before changing its settings.

**Dates in searches.** On a date field loaded with a date format of its own, made with Date(), a search in a set modifier that matches a date is written in that format. In tests on made-up data in Qlik Cloud, set modifiers searched a date field formatted YYYY-MM-DD, in an app whose DateFormat was M/D/YYYY, with range searches such as `">=2026-01-01<=2026-01-31"`, whose dates are called bounds here. A bound written as a bare serial number matched nothing, though the same bound worked on a number field holding the same days. A bound written YYYY-MM-DD matched, and one written M/D/YYYY matched nothing. Used as a bound through a dollar expansion, as in `">=$(=Date(Max(d) - 30))"` with d as the date field, `Date(Max(d) - 30)` expanded in the app's DateFormat and matched nothing, while `Date(Max(d) - 30, 'YYYY-MM-DD')` matched. So on such a field give Date() the field's own format. Other kinds of date field read a bound differently. In tests in an app whose DateFormat was M/D/YYYY, on a date read from text by Date#() alone and shown as DD.MM.YYYY, a bound written as DD.MM.YYYY matched nothing, while a bound written as YYYY-MM-DD or as M/D/YYYY, the app's DateFormat, matched. The skill qlik-expressions-and-set-analysis has the rule for each kind of field. Predict the same for a dynamic bookmark's selection search and the sheet action Select values matching search criteria, which were not tested: write the date in a form the field reads, as above, and check that the search selects the expected days before relying on it.

**Example, one way among several.**
> "The rentals app should open on the latest day of rentals."
```
Script:  a flag field, 1 on the latest OutingDate in the data, 0 elsewhere
         (qlik-load-scripts-and-data-models), with a master dimension labeled
         Latest day so the selections bar reads plainly.
Sheet:   on Daily rentals, select Latest day = 1, create a bookmark with Save sheet
         location on, then set it as the default bookmark.
Text under the title, for users:
         "Opens on the latest day. To see other days, clear Latest day at the top
          and pick dates."
Check:   reload with a newer day, close and reopen the app, and see the newer day selected.
```

A default bookmark fits this request when users open the app for the latest day on one sheet. When they also explore other sheets on selections of their own, the measure in "A recent period while nothing is selected", below, opens on the latest days and narrows no other sheet, and the toggle, also below, lets them switch period in one click.

### A toggle tied to a variable

**Practice.** A control on the sheet sets a variable. The variable's definition is its default, and the sheet's expressions read it, often through master items so every chart follows the same toggle. The sheet opens useful with nothing selected, and users adjust it to their liking with one click. What the variable can switch:
- A period (quarter, year) or a timeframe (today, this month, last month, year to date, this year), or any other value inside a set expression.
- A value or field inside the aggregation, or the whole expression. A variable that holds an expression's text, used as `$(vMeasure)`, recalculates every chart that uses it when its value changes (Examples of using a variable in an expression page). If(), or Pick() with Match(), on the variable can also choose between whole expressions.
- The dimension (routes below), and which table columns show: the same page hides measure columns with a Show column if condition on a variable that two buttons set.

How a variable reads inside a set, and why an expansion gives one value for the whole chart: qlik-expressions-and-set-analysis.

**Routes that set the variable or switch the view.** Which of these are native and which are bundle objects: references/front-end-changes.md section 2.

| Route | What it does | Notes |
|---|---|---|
| Button with the action Set variable value | Assigns a value to a variable on click | Several actions run in the order listed. The background color can be an expression, so the active choice can stand out |
| Sheet action Set variable value | Assigns the value each time users go to the sheet | Set to the default, it puts the default back on each arrival, which also overwrites a user's last choice. Does not run in embedded sheets or mashups |
| Slider, as a variable slider or a field slider | A variable slider changes one or two numeric variables by dragging. A field slider selects in a field, and a range of values as a multi-value slider | Variable values are numeric only. The field slider makes a real selection, as a filter pane does. Its limits: references/front-end-changes.md section 2 |
| Variable input control | Buttons, a drop down, an input box or a slider for one variable | A Dashboard bundle object, with the bundle's limits |
| Cyclic dimension, with the button actions Step cyclic dimension and Set active field | Switches the field shown, in every chart that uses it | A type of master dimension. Starts on the first field in its list. The cycle icon shows only in bar, bullet, combo, grid, line and pie charts |
| Alternative dimensions and measures | Users switch them in the chart's exploration menu, chart by chart | Both switch only in bar, line and combo charts. Pie charts switch dimensions only, scatter plots measures only |

**Practices with a toggle.**
- A variable from the variables dialog can keep a user's choice in a bookmark when one of the bookmark options is on (references/front-end-changes.md section 1). In Qlik Cloud, create it in the source app: "Variables can be created in a managed space application, and are later removed when the application is republished" (Creating a variable page).
- A variable from the load script cannot be kept in a bookmark. Changed in the app without a reload, it changes only for that user and returns to the script's value when the session expires or the app reloads (Editing a variable page, said of edits: test that a button's change behaves the same). That can suit a toggle that should fall back to its default.
- Show users which choice is on, in plain words: a color expression on the buttons, and a subtitle such as "Showing the latest 7 days of rentals". Button labels name what users get ("Last 7 days", "This month so far"), not the variable or its values. When the toggle changes the period, the measure keeps its one label. When it switches to another measure, the title and labels name the measure shown, with the name it has everywhere else.
- Whether a choice in a dialog variable is still set at the next visit is not stated on the pages read and is not yet tested. Test it where users will open the app: pick a choice, close the app, reopen. Where the sheet must always start on the default, add the sheet action Set variable value.
- Prefer the native Button or Slider over the variable input control where accessibility matters, since bundle objects do not support accessibility features.

**Example, tested in this form.** The rentals app's Daily rentals sheet should open on the latest 7 days. In the variables dialog of the source app, vRentalPeriod has the definition `Week`. Three buttons, labeled "Last 7 days", "This month so far" and "This year so far", each use Set variable value to set vRentalPeriod to Week, Month or Year. A second variable holds the start date, so the rule lives in one place, and the master measure Rental income reads it. OutingDate was loaded with Date() and the format YYYY-MM-DD, so vPeriodStart writes its date with Date() in that format too, which lets the search on OutingDate match.

```
vPeriodStart:   =Date(Pick(Match(vRentalPeriod, 'Week', 'Month', 'Year'), Max({1} OutingDate) - 6, MonthStart(Max({1} OutingDate)), YearStart(Max({1} OutingDate))), 'YYYY-MM-DD')
Rental income:  Sum({<OutingYear=, OutingMonth=, OutingDate={">=$(vPeriodStart)"}>} RentalFee)
```

In tests on made-up data in Qlik Cloud (2026-10-30), this form, with other names and one cleared calendar field, followed the variable (the week's total under Week, the month's under Month) and ignored a month or a date selection. Under Month it did the same in a saved straight table (2026-10-31), on every row and in the totals row, also with two months or two days selected. Week and Year were checked only by evaluating the expression alone, not in a chart. The Year choice was checked with its start date written inline rather than through the variable. Every chart on the sheet uses Rental income, so all follow the buttons. The measure clears the other calendar fields, so the toggle owns the period: leave those filters off the sheet, or keep them out of the modifier and say how both apply. Check it in the user's app: for each button, a straight table of OutingDate and Rental income shows income only from the period's first day to the latest rental day.

### A recent period while nothing is selected

**Practice.** A measure checks whether users have selected any date. If not, it calculates a recent period, the past week for example, and otherwise it follows their selection. The sheet opens useful, and the user's first date selection takes over.

**Facts** (GetSelectedCount, if, and References to fields, measures, and variables pages):
- GetSelectedCount() counts the selected values in one field, and "If no selections are made then `0` is returned." A selection in one field leaves another field's count at 0. Its third argument names an alternate state.
- If() returns its then value when the condition is true and its else value otherwise. Logical functions return -1 for true and 0 for false.
- `$(vName)` is always read as the variable. A bare name outside an aggregation is read first as a measure label (section 10).

**Trade-offs.**
- Count every calendar field users can select, or a month selection leaves the default on.
- Each measure carries the condition. Put it in master measures, and the field list in one variable, so every chart agrees and a calendar field added later changes one place.
- Objects without the condition, filter panes among them, show all dates, and nothing shows as selected. Since nothing else tells users the period, the sheet says it plainly, for example a subtitle that reads "Showing the latest 7 days of rentals. Pick dates to see others." while no date is selected.

**How it differs from a default bookmark.** A default bookmark makes a real selection: filter panes and the selections bar show it, every object follows it, and it is applied again when users reopen or reload the sheet. This measure makes no selection, so filter panes show nothing selected, and clearing a date selection brings the default back at once.

**Example, tested in this form.** In the kayak rentals app, Rental income shows the latest 7 days until users pick a date.

```
vNoOutingDate:  =GetSelectedCount(OutingDate) + GetSelectedCount(OutingMonth) + GetSelectedCount(OutingYear) = 0
Rental income:  If($(vNoOutingDate), Sum({<OutingDate={">=$(=Date(Max({1} OutingDate) - 6, 'YYYY-MM-DD'))"}>} RentalFee), Sum(RentalFee))
```

In tests on made-up data in Qlik Cloud (2026-10-30), this form, with other names and two calendar fields, gave the latest 7 days with nothing selected, the month with a month selected, and the day with one day selected. It did the same in a saved straight table (2026-10-31), on every row and in the totals row, and with two months or two days selected it followed the whole selection. Written with the bare name, `If(vNoOutingDate, ...)`, it worked alone but took the false branch and showed the full total in an object that also held a measure titled with the variable's name. `$(vNoOutingDate)` gave the right value beside that measure (section 10). Here the week ends on the latest rental in the data. Ending on today is the other common choice (qlik-expressions-and-set-analysis). Check it in the user's app: with nothing selected, a straight table by OutingDate shows income only on the latest 7 days. Select a month: that month shows. Clear it: the 7 days come back.

### Buttons that stand in for a field selection

Give each button one direct action on the field, and base its highlight on the live selection. A variable that mirrors a selection goes out of step when users clear filters, apply a bookmark or select elsewhere. Keep a variable for a switch that changes something that is not a selection (a measure, a period inside the measures, a view), as in the toggle above.

BoatType holds the values Kayak, Canoe and Paddleboard.
```
Buttons "Kayaks", "Canoes", "Paddleboards": action Select values in a field, BoatType, one value each.
Button "All boats":                          action Clear selections in field, BoatType.
Background color of "Kayaks":   =If(GetSelectedCount(BoatType) = 1 and Only(BoatType) = 'Kayak', RGB(0,104,120), RGB(236,236,236))
Background color of "All boats": =If(GetSelectedCount(BoatType) = 0, RGB(0,104,120), RGB(236,236,236))
```
Built from the Creating buttons and GetSelectedCount pages, not run: click each button and see one highlighted at a time. Avoid comparing GetFieldSelections() text with a value: "If all but two, or all but one of the values are selected, the format 'NOT x,y' or 'NOT y' will be used respectively" (GetFieldSelections page). The Select values in a field action "does not select numeric values that are stored or classified as text" (Creating buttons page): use Select values matching search criteria for those.

### The date range picker's Start date

Creating date range pickers page: "Set the date to show when the date range picker is opened with Start date." It sets the calendar the picker opens on, not a selection. Predict that a Start date written in a form the field does not read is ignored, as a search written that way matches nothing (Dates in searches, above). Check it by opening the picker. The date range picker is a Dashboard bundle object (references/front-end-changes.md section 2).

## 4. Sheets built around the use case

**Practices, with reasons.**
- Start from the decision users bring each time they open the sheet and the step they take next. Put the summary first, leading to the detail. A sheet built around a decision gets used. A sheet built around the data model gets skimmed.
- For a sheet the request leaves open, ask first who opens it and what they decide next, then the period, within the two questions a reply may ask. The answers shape every object on it.
- List every item of a kind with the ones needing action first and a switch to show only those, rather than a list of problem items alone.
- Show figures at the precision the reader acts on.
- A sheet whose output feeds someone else's template follows that template's measures, unit and columns, and adds nothing.
- Leave out a total whose data cannot be trusted.
- Give users things to click on, and filters that support the use case.
- Do not put too much on one sheet. Qlik's best practices page: "Too much information defeats the purpose of clarity." Under visual clutter it says "Use a maximum of nine KPIs", without saying whether per sheet or per app. It also suggests several smaller charts in place of one line chart with many measures, and alternative dimensions and measures so users can switch without a crowded chart.
- One purpose per sheet. Make the charts on a sheet work together: they answer related questions and respond to the same filters. Make the sheets work together: an order users can follow, with the overview first and the detail after.
- Build what was asked, and offer extras rather than adding them.
- Test on the devices where the app will be used. Qlik's page notes that on small screens bar and line charts show a scrollable subset, filter panes collapse, and legends, labels and titles can be cut or dropped.

**When these give way.**
- A wall display: a few large objects, no filters, nothing to click.
- An export table: the table with the requested columns, nothing added around it.
- A prototype: speed over polish, and no master library yet.
- A request for exactly one object: that object, built well.

**Data shown as it is.** Load wrong values as recorded and keep them visible and selectable. Point them out on the sheet (a flag users can select, a note beside the figure), note the problem in the script header, and tell the owner the source let it through. Remove, cap or replace a value only by a rule the owner agrees to, written in the script and said on the sheet. Anchor only the default view of a date picker or filter on a sensible range, so far-off wrong dates stay reachable. In a design review or a demonstration on thin test data, show every metric that renders, with at most a factual caption. After any fix, check that nothing users rely on was hidden. Another choice fits when the owner agrees a stated rule.
```
"One rental shows 900 boat hours and lifts the site's monthly average far above
 every other month."
Keep the rental. Add a flag, Unusual hours, that users can select, and a note under
the chart: "One rental on 12 June shows far more hours than normal. Select Unusual
hours to see it." Tell the owner the booking system accepted the value.
```

## 5. Text users read

Everything users read on a sheet (titles, subtitles, labels, button labels, descriptions, help and tour text) is in plain words at their level, with no field names, codes or abbreviations that the users themselves do not use or ask for, and stays true when the data, the selection or the sort changes.
- Use good titles, headers and footers when they help the reader, and leave them out when they only take space, so attention stays on the data.
- A subtitle says what the object shows, not its sort order or the current selection, which users can change.
- A label names what the data shows, not a conclusion about it: "Boats returned after closing", not "Problem rentals".
- A sheet description says what the sheet is for, not a list of fields. Help and tour text explain how to use the sheet, not today's state of the data.
- A KPI needs context. Qlik's page suggests supporting information beside the value, such as the same figure for the previous year, or a small bar chart without axes or values that shows the trend.
- A sentence that depends on the selection is one measure whose whole text changes, with a branch for no matching data (telling users how to widen it), one item and several items. The text and image object "does not support selections. However, the measures in the text & image visualization are updated when selections are made" (Text & image page), so such a measure works there.

```
Subtitle that goes stale:  "Busiest sites first, June"
Subtitle that stays true:  "Rental income by site for the dates selected above"
Sentence under a chart of rentals:
=If(Count(OutingID) = 0,
    'No rentals match these filters. Choose more dates or clear a filter.',
 If(Count(DISTINCT Site) = 1,
    'Average fee per rental at ' & Only(Site) & ': ' & Num(Sum(RentalFee) / Count(DISTINCT OutingID), '#,##0.00'),
    'Average fee per rental across ' & Count(DISTINCT Site) & ' sites: ' & Num(Sum(RentalFee) / Count(DISTINCT OutingID), '#,##0.00')))
```
Built from the function pages, not run: check it with no site, one site and three sites selected before delivering.

## 6. Chart choice

Chart choice follows the question, and then the shape of the data the chart takes. Qlik's Best practices for choosing visualization types page groups the charts by purpose (comparisons, relationships, compositions, distributions, performance, precise values, geography, organizational structure) and is the place to look for the current list. Rows below are where a wrong choice is common.

| Question | Usual choice | What Qlik's pages add |
|---|---|---|
| How does a starting value become an end value through a few fixed steps? | Waterfall chart | One measure for each bar. Its steps add measures only and name no dimension. Status and limits: references/front-end-changes.md section 2 |
| The same, across the values of a dimension (many sites, products or accounts)? | Variance waterfall | "You need to use two measures, start value and end value, and one bridge dimension." Both measures need the same number format |
| What share of the whole is each part? | A sorted bar chart, or a pie chart with few slices | The best practices page warns against pies side by side and pies holding too much |
| How does a measure stand against its target? | Bullet chart, or a KPI with the target beside it | The bundle's bullet chart is deprecated in favor of the native one (references/front-end-changes.md section 2) |
| Which exact values, to read or export? | Straight table | Totals, subtotals and column conditions: references/front-end-changes.md section 4 |
| What is the one number that matters now? | KPI | Add context beside it (section 5) |

**Check the shape before recommending.** Before recommending a chart, read on its page how many dimensions and measures it takes and where its bars or points come from. The habit reaches every chart with a fixed shape (bullet, KPI, gauge, scatter, Mekko, waterfall).

**Example, one way among several.**
> "Show how last year's rental income became this year's, site by site."
```
Three sites: a native Waterfall chart with five measures: last year's income (Add),
  one change per site (Add), and this year's income with the measure operation
  Subtotals.
Twenty sites, or a list that grows: a Variance waterfall with last year's and this
  year's income as start and end, and Site as the bridge dimension.
```
The example above was built from Qlik's pages Creating waterfall charts and Variance waterfall chart, which references/front-end-changes.md section 2 cites, and was not run. The Creating waterfall charts page says an Add measure "adds to the previous bar", so predict that a negative change drawn with Add falls, and check how the chart draws one when you first build it. Set the measure for each site's change to Add, as the example does. Setting a change that can be negative to Subtract would draw a fall as a rise, since Qlik's page Creating waterfall charts says "If the data already contains a negative sign, the result of subtraction will be a positive change." Subtract fits a measure written as a positive amount, such as a cost.

**Straight table totals.** A measure's Totals function decides its total row. The expression total works the measure out again over the data of all the rows, and Sum adds up the rows' values, so the two differ whenever the measure worked out over all the data is not the sum of its values on the rows, as for a share or for an If() that leaves some rows empty. Choose it on purpose, and tell the user which one the table uses. references/front-end-changes.md section 4 says where the totals function is set in the properties panel, lists its options, and says what its Auto option is inferred to give, with the check. What a total computes for a ratio or distinct count: qlik-expressions-and-set-analysis.

**Layout mechanics.** The tab container shows charts on tabs. The layout container places charts freely in one space and can show or hide each by a condition, with the Dashboard bundle's limits. Alternative dimensions and measures switch chart by chart: both only in bar, line and combo charts, pie charts dimensions only, scatter plots measures only (Changing the data of a visualization page).

## 7. Color and ink

**Practices.**
- Ink on the screen should carry data. Gridlines, borders, backgrounds and effects that carry none can go.
- Use color on purpose, and keep one meaning per color across the app. Qlik's page warns against overdoing color ("Do not overdo colors.") and notes that one color can mean different things in different parts of the world.
- Neutral figures get neutral colors: green, amber and red side by side read as good and bad even where nothing is. Show an expected difference by size (a gradient), not an alarm color. A KPI that belongs to a chart takes that chart's color, others stay gray. Status color sits in a small indicator rather than a whole background, and its bands use the thresholds the business publishes.
- Red against green alone is hard to tell apart for people with red-green color vision deficiency, which the page calls the most common form. Pair color with a shape or a label. Qlik's page gives an example: an empty red circle for bad, a full green circle for good, and a triangle that appears only when a KPI reaches an unacceptable level.
- Color set on a master measure, like its number format and label, applies only where the master measure is added directly, not where its name is typed into an expression (section 10).

**Color expressions** (Color by expression page).
- With "The expression is a color code" on, the expression returns a color: RGB(), ARGB(), HSL(), color keywords such as 'cornflowerblue', Qlik's color functions such as magenta(), or a hex string ("the color blue has the string '#0000ff'").
- Objects turn gray "if the expression contains errors or if objects in the visualization have multiple colors they could be assigned in the expression." "Visualizations that are colored by expression with a color code do not support legends."
- A color held in a variable, in evaluations on made-up data in Qlik Cloud: with a hex code stored, `$(vAlertColor)` gave NULL, while `'$(vAlertColor)'` and the bare name gave the text. With `RGB(...)` stored as text, `$(vAlertRGB)` gave the color number and the bare name gave only the text. So write `'$(vAlertColor)'` for a hex code and `$(vAlertRGB)` for an RGB() definition. The page lists hex strings, so predict that a chart's color expression shows the quoted hex text as a color. Check it on one object before using it across the app.

## 8. Filters

- Pick filters that serve the use case, not every field the model holds.
- Placement: Qlik's best practices page notes that left-to-right readers look most at the left side, and that filters stacked there carry equal weight (the opposite holds for right-to-left languages). Filters along the top read as separate from the content, and the left-most one carries the most weight.
- **Always one selected value.** Page: `DataSource/select-single-value.htm` (Always one selected value). Last updated: 10/30/2026. Last verified 2026-10-30. As of that date: "Always one selected value is a field setting within the data model." It cannot be cleared while viewing a sheet, only by editing the sheet. Once the app is published, the value applies to all sheets and "The application consumer cannot clear the value." A duplicated app keeps it, an app exported without data does not, and it is not supported for derived fields. For an app in a managed space, change it in the source app and republish with the Include data option. It starts on the field's first value, and users can change which value is selected.
  - Fits: a field that must never be added up across values. In the rentals app, a currency field fits, since amounts in two currencies must not be summed.
  - Does not fit: a field that any sheet compares or totals across values. Site does not fit, since a network sheet compares sites. Use a default bookmark, a sheet action or a filter pane there.
- A default bookmark and Always one selected value can work together: the setting keeps one value, and the bookmark picks which one and which sheet opens.

## 9. Sorting

Facts. Page: `Visualizations/change-sorting-of-visualization.htm` (Change the sorting of a visualization), sections "Default sorting" and "Internal sorting". Last updated: 10/30/2026. Last verified 2026-10-30. As of that date:
- By default, dimensions and measures sort in the order they were added. Numbers sort ascending, text alphabetically.
- Defaults differ by chart. A bar chart with one measure and one dimension sorts descending by the measure, but by the dimension, alphabetically, when the dimension has fewer than 10 values. A line chart sorts by its dimension. A pie chart sorts by the measure, descending. A table sorts ascending by the first item under Sorting. A treemap sorts by measure size, and a histogram and a scatter plot have no Sorting section.
- In a bar chart with several dimensions, sorting is locked to the first dimension. To order the bars by a measure, use Sort by expression on the first dimension.
- Sort by expression is available for dimensions only. Switching to Custom sorting with no option selected sorts by load order.
- A custom order set on a field overrides the internal sort order chosen in the chart.

**Segments in each bar.** In a bar chart, stacked or grouped, whose second dimension is a plain field and comes before the measure in the chart's sort order, a sort set on that dimension, such as a Sort by expression, is worked out once for the whole chart, so the second dimension's values come in the same order in every stack or group. The engine sets that order in the rows of data it returns for the chart, before anything is drawn. With BoatType sorted by the expression Sum(RentalFee), descending, the boat type with the most income across all sites comes first in every site's bar, even where another boat type's segment is larger there. In a grouped bar chart the boat types also keep one order when the first dimension is sorted by an expression: with Site also sorted by Sum(RentalFee), descending, to order the bars, the sites come in order of their total income, and the boat types come in the same order in every site's group. In a grouped bar chart with the measure, sorted descending, between Site and BoatType in the chart's sort order, each site's boat types come in order of their own income at that site instead, largest first. When the Qlik MCP server makes a bar chart with one dimension and no sort, and then adds a second dimension to that chart, the sort order stored in the chart's properties has the measure first, ahead of both dimensions. The chart's rows then come in order of each row's own value, largest first, whatever site each row belongs to. So before relying on a sort set on the second dimension, read the sort order stored in the chart's properties, qInterColumnSortOrder, for example with `qlik app object properties <ID>`, and check that the second dimension comes before the measure there. A second dimension that ranks each segment inside its bar gives each bar its own order. One way, for rental income by site stacked by boat type, largest first in each bar:
```
First dimension:   Site
Second dimension:  =Aggr(Dual(BoatType, Rank(Sum(RentalFee)) * 1000 + FieldIndex('BoatType', BoatType)), Site, BoatType)
                   Sorting: numerically, ascending
Measure:           Sum(RentalFee)
Colors, by expression, as a color code:
                   =If(Only(BoatType) = 'Kayak', RGB(0,104,120), If(Only(BoatType) = 'Canoe', RGB(214,140,40), RGB(150,150,150)))
```
Rank() gives each boat type its place inside its site, 1 for the largest. Multiplying that by 1000, which must stay larger than the count of boat types, and adding FieldIndex(), the boat type's place in its field, gives each boat type at each rank a number of its own, and Dual() shows the boat type's name over that number. The chart's rows then come largest first in each site. In the stacked bar chart the first row is drawn at the bottom, so each bar's largest segment sits at the bottom, and the color expression keeps each boat type one color in every bar. The cost is the legend: colored by this expression the chart shows none, while a chart colored by dimension shows one (section 7). This was seen with two segments in each bar. In a grouped bar chart whose BoatType comes before the measure in the chart's sort order and is sorted by an expression, the sheet draws the bars in the order of the chart's rows. The chart then shows the boat types in the same order in every site's group, even where another boat type's bar is larger there. In a grouped bar chart whose sort order has the measure, sorted descending, ahead of both dimensions, the sheet draws each site's bars together, largest first. The sites then come in order of their largest bar, from the largest down. The stacked bar chart that ranks each boat type inside its bar was not seen on the sheet colored by dimension. Nor was the sheet editor seen: what it shows under Sorting for a chart the Qlik MCP server made, whether opening that chart there changes its stored sort order, and which order it sets when a second dimension is added in the editor. For a stacked bar chart, a first dimension sorted by an expression was not seen. Every row order above was seen in the engine's straight mode (qMode "S"). A stacked bar chart can also have its rows returned in the engine's stacked mode (qMode "K"). In that mode the rows hold only each bar's total unless qAlwaysFullyExpanded is set true in the chart's properties. With it set true, the second dimension's values come in one order in every stack, as in straight mode. It was not seen whether that order comes from the second dimension's sort or from the load order of its values. Nor was it seen which of the two modes the sheet editor sets for a stacked bar chart.

**Numbers and text in one field.** In a table, a numeric ascending sort puts the text values before the numbers, and so does the default sort of a straight table made in the sheet editor, which sorts numerically before alphabetically. An alphabetical sort alone puts the numbers first, in numeric order, then the text in alphabetical order. For a Slip field holding 1, 4, 9, 20, Beach and Ramp, numeric ascending gives the two text values, then 1, 4, 9, 20, and alphabetical alone gives 1, 4, 9, 20, Beach, Ramp, with 20 after 9.

**A sort expression that gives NULL.** In a table sorted by one Sort by expression alone, a row whose expression gives NULL, as Only(SiteRank) does for a site with no SiteRank row, sorts as if the expression gave 0: after any negative values and before any positive ones, among any zeros. So in an ascending sort of ranks from 1 up, the unranked sites come first. `Alt(Only(SiteRank), 1E9)` gives them a value above every real rank and puts them last in an ascending sort. A NULL from another source, such as Null() or a NULL loaded in the data, was not tested.

Inter-record functions (the Above, Below, Top, Bottom and RowNo chart function pages): when any of these is used in a chart's expressions, sorting on y-values in charts or by expression columns in tables is disabled, and the sorting reverts to the sorted input to the function. Engine tests on made-up data in Qlik Cloud (table hypercubes sorted by a measure first) showed the same for each of the five. The exception is the function inside an Aggr() whose own sort sets the order (qlik-expressions-and-set-analysis). In tests on made-up data in Qlik Cloud (table objects read through qlik-cli, not on a sheet), a straight table sorted by its own Aggr() running share kept that order, ascending or descending, and each row kept its value. Otherwise set the order on the dimension instead (Sort by expression, for example) and check the result on screen.

Months and dates: Month() "returns a dual value: a month name as defined in the environment variable MonthNames and an integer between 1-12" (Month page). A month list in alphabetical order means the field lost its number (loaded as plain text, so fix the load in qlik-load-scripts-and-data-models) or the object sorts alphabetically. Date() returns a dual too, and a format changes only how the date shows: its number stays the date's (Date page). So `Date(d, 'MMM')` sorts and counts as the whole date, not as a month.

Practice: whenever order matters, set the sort explicitly rather than trusting the default, and state it in a build's notes.

## 10. Master items and measure names

Facts (Reusing assets with master items, Using master measures in expressions):
- Visualizations, dimensions and measures can be master items. "Any updates you make to the master item are applied everywhere the master item is used."
- In Qlik Cloud, the master items of a published app cannot be created, edited or deleted there: make the change in the source app and republish it to the managed space.
- "You can use master measures in expressions. You can use the master measure by itself, or use it to build a more complex expression." Typed by name, it gives the number.
- Number formatting, color and label set on a master measure are not applied when the master measure is referenced in an expression. Add the master measure itself to the chart (Data, Measures, Add, then pick it under Measures) to apply them.
- "The old reference will return NULL in the expression as there is no measure by that name" once a master measure is renamed or deleted, since references in expressions are not updated.

**How a bare name is read** (References to fields, measures, and variables page, and Examples of using a variable in an expression page, section "How names are interpreted"):
- "When the name of a measure is used inside an expression, it is interpreted as an alias for the measure." "You can use the labels of master measures and chart measures in this way. However, the chart measure must be in the same chart."
- "Outside an aggregation, a measure label has precedence over a variable, which in turn has precedence over a field name." "This order is reflected in any objects or contexts in which these entities are used."
- "Inside an aggregation, a field has precedence over a variable. Measure labels are not relevant in aggregations and are not prioritized."
- `$(XXX)` is read as a variable, always. The page also says: "You should not use the same name for a field and a variable (or a measure)."
- In tests on made-up data in Qlik Cloud (2026-10-30, session hypercubes made through qlik-cli, whose measures carry no label, so each is titled by its expression text), a measure could name another measure of the same object by its title. A measure whose expression was only a variable's name, `vName`, was titled `vName`, came out NULL, and made `If(vName, ...)` in the same object take the false branch, while `If($(vName), ...)` beside it took the true branch. Inside an aggregation no title captured the name: beside that measure, `Sum(If(vName, RentalFee, 0))` read the variable, and beside a measure titled with a field's name, a Sum() of that field gave the field's total. Predict that an unlabeled measure in a sheet chart is titled by its expression text the same way.
- So: avoid giving a master measure or a chart measure a variable's name as its label, and write `$(vName)` wherever a variable must be read as a variable, in conditions above all. A label that matches a field's name is common and does no harm inside an aggregation, where the field wins. Outside one the label wins, so a bare field name in a condition beside such a measure reads the measure: rename the label there, or keep the field inside an aggregation. A measure meant to show a variable's value can be written `$(vName)`, which gave the value in the same tests, and given a label of its own.

**Practices.**
- Use master items throughout a lasting app, and keep them consistent to the end of the build: one name per number, one number per name, the same format wherever the number appears. In the rentals app, the measure is "Rental income" in the master items, in the KPI, in the chart title and in the table header, not "Revenue" on one sheet and "Takings" on another.
- A plan or build note that names a copy by its master item name writes beside it the label users will see, as in "Boat hours by month, month selection cleared (label: Boat hours)", so a reader takes the name for a library name, not a second label.
- A measure's master item name keeps its label's quantity word and adds only how it differs: "Boat hours, month selection cleared", not "Water time trend". In the made-up rentals app these names stand for the user's own.
- A ratio uses `/`, the arithmetic division operator. Qlik has no Divide() or Division() function, and Div() returns only the integer part of a division (Div and Numeric operators pages).
- Exception: a prototype or a one-off analysis needs no master library.

**Descriptions.** A description tells a reader what the number represents: what is counted or added, after what is taken out, over which period or grain. One that repeats the label, restates the expression or lists field and measure names does not count. Where two items look alike, the descriptions say what sets them apart in meaning, not which one to use where. Written in plain words for business users. Descriptions meant to guide Qlik Answers follow qlik-answers-and-ai-features.
```
Label: Boat hours
Weak:  "Boat hours."    or    "Sum(Hours) minus Sum(RefundedHours)."
Good:  "How many hours customers had boats out on the water, after refunds for
        trips cut short, for the dates and sites selected."
Label: Boat hours this season
Good:  "Adds boat hours only from rentals since the season opened on 1 May, whatever
        dates are selected, so it differs from Boat hours when the dates selected
        reach outside the season."
```

## 11. Inherited apps and changes by any route

**An app others built or use.**
- Add new master measures, variables and sheets beside the old ones, rewire a duplicate of a broken sheet, and keep the original until the owner approves.
- Old sheets become private rather than deleted, and old sheets people still open go in a sheet group of their own.
- Keep conventions users rely on, such as which sign means what, and say on the sheet where two objects read in opposite directions. Keeping what the original did covers content and function, while the house style still applies.
- Before writing to a colleague about a fault, check who built the object.
- Of less use in a new app nobody uses yet.

**Creating and changing objects, by route.** Each route can make and change different things, as of 2026-11-01 (tests on made-up data in Qlik Cloud, through qlik-cli and the Qlik MCP server). Whatever the route, check the result the same way, by the bullets after this list.
- **The Qlik MCP server.** Its chart tool makes the chart types its definition lists (bar chart, line chart, pie chart, combo chart, scatter plot, heatmap, treemap, KPI, gauge, pivot table and table), and its filter tool a filter pane. In tests it refused a Navigation menu ("Unknown chart type") and added nothing to the sheet. Qlik added more tools on November 26, 2026 (What's new in Qlik Cloud). On 2026-12-03 Qlik's page Qlik MCP tools listed, in its group Visualization & Sheets, a tool that adds a layout container or a tab container to a sheet, and tools that change a chart, a filter pane or a container. It listed tools that rename a sheet, change its description, move and resize the objects on it, and duplicate it. It listed two delete tools there, one for a sheet and one for a chart, a filter pane or a container, and says master items have their own delete tools. The page also says "New tools are not available in your client until after you re-authenticate with the Qlik MCP server." The chart tool and the filter tool can put an object inside a container. The page says the two delete tools "permanently delete content. You cannot undo these actions.", so ask the user before deleting anything through the server. It also says "You cannot edit published sheets directly", and that duplicating a published sheet gives an editable copy. On 2026-12-03 no tool on the page made a button, a Navigation menu or a text and image object. What's new in Qlik Cloud says these tools "are releasing in phases and may not be immediately available on all tenants", so check which tools the user's Qlik MCP server offers before relying on one. In tests, its sheet tool put every sheet it made into the same sheet group, titled "AI Generated", which it did not publish (references/front-end-changes.md section 9). Its calls may be metered.
- **qlik-cli's object commands.** `qlik app object set <file>` creates objects from JSON files or replaces them ("The JSON objects can be in either the GenericObjectProperties format or the GenericObjectEntry format", the second with its children), and `qlik app object properties <ID> --full` reads one back with its children ("Using 'GetFullPropertyTree' to retrieve properties for children as well"). `layout`, `ls`, `publish`, `unpublish` and `rm` do what they name, by qlik-cli's help, `unpublish` and `rm` not tested (what publishing changes: references/front-end-changes.md section 9). In tests one GenericObjectEntry file made a sheet holding a layout container with a Navigation menu and a button inside, a text and image object and a second button, and the full readback kept every key. Underneath is the Engine API over a websocket: the `--traffic` flag showed CreateObject, SetFullPropertyTree, SetProperties, Publish and DoSave. `set` on an object that exists replaces its whole property set, so read it whole, change it, and write it whole. A child set alone stays a child. The engine stored a made-up type in tests, so predict it stores any type, and a readback proves what is stored, not that the editor draws it.
- **The editor.** Every object and setting, by hand. It is also the way to learn a property shape no page gives: set it in the editor, read the properties back with qlik-cli, and look at the sheet.

**Checks, whatever the route.**
- Before and after a change, read all of the object's properties, not only the property you set. A value can come from somewhere else (a title expression over a plain title, an object setting over a theme, a master item over a chart's own measure), so check what users will see: the object's layout, or the screen.
- A selection made in one call can be gone in the next: each qlik-cli eval opens its own engine session, and a selection made with `where` lasts only for that session. Make a selection and the read that depends on it in the same call.

## 12. The consistency pass

The list is in SKILL.md, "Before delivering: the consistency pass". One way to run its points 1 to 4: make a single list of every measure, with its master item name, every title and label that shows it, its format and its description. Two rows that mean the same number get one name. One name on two rows that mean different numbers gets two names a reader cannot take as one: not the same words in another order, nor a small word apart. The period versions of one quantity (yesterday's, this month's, this season's) share its one word, and so do its parts: in the made-up rentals app, kayaks' share of Boat hours is "Boat hours" with a kayak filter or a "for kayaks" ending, not "Kayak time". A copy of a measure that only clears the selection in its chart's own dimension, such as one that ignores the month selection so a trend by month shows each month, changes which rows show, not their numbers: each month gets the number the original gives it when that month is selected. As the Set analysis page (`ChartFunctions/SetAnalysis/set-analysis-expressions.htm`, Last updated: 10/30/2026) says of `sum ({1} Sales)`, a set can be "disregarding selections but not the dimension". So in that chart the copy keeps the label, and only its master item name (or description) says how it differs. It is not the same single figure: under a month selection, the copy on a KPI or in a total gives the figure as if no month were selected and the original the figure for the months selected, so the copy goes only in charts split by the field it clears. A copy that also clears a field the rows do not fix, such as the day selection in a trend by month, changes each month's number under that selection: a different number, with its own label. So does a copy that adds or drops a condition (only paid rentals, say): compare its expression with the original's, and keep the label only when the cleared selection is the one difference. Use the user's own measures in place of these. A label that is also a variable's name gets a new one, and so does one that matches a field's name used outside an aggregation. Then read each sheet against the list, and check each text users read with nothing, one value and several values selected. A check that could not fail does not count.

## 13. What other skills hold

- Script documentation, flag fields, calendars and section access: qlik-load-scripts-and-data-models.
- Measures that pick a period, set analysis, dollar-sign expansion, what a total computes and the inter-record functions: qlik-expressions-and-set-analysis.
- Master item descriptions for Qlik Answers, business glossaries across apps, when machine learning fits, and Qlik's data quality tools: qlik-answers-and-ai-features.
- Identity rules, publishing and spaces: qlik-cloud-administration. Uploading themes and extensions: references/front-end-changes.md sections 3 and 5 name the pages.
