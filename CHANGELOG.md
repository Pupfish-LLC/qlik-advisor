# Changelog

Every release of Qlik Advisor by Pupfish is listed here, newest first, in plain words for Qlik people. Each entry says what you can now do, what works better and what was fixed, so you can tell whether an update matters to your work.

Version numbers: the first number changes when the plugin changes how it works in a way you would notice, the second when a skill gains or loses something, and the third for corrections.

## 1.3.0, 2026-12-19

The expressions and set analysis skill gains rules on comparing two fields' texts inside an aggregation, a dimension limit beside a measure that gives the totals row a figure of its own, ValueList() and ValueLoop() dimensions and a set on a field with no link to the data. It also gives test results in places where 1.2.1 gave only a prediction or a page's word, and it corrects what 1.2.1 said of TOTAL inside another aggregation. The sheets and charts skill now explains the order of the segments in a stacked or grouped bar chart, adds two sorting rules and says when to look up what a user says about an object. The load scripts and data models skill now says where Qlik Cloud shows a QVD read's mode. The other two skills are as in 1.2.1.

**Corrected**

- **TOTAL with a field list inside another aggregation.** Qlik's Nested aggregations page lets an inner aggregation use TOTAL, and 1.2.1 gave that exception with no limit. It holds for TOTAL with no field list. Inside a Sum(), an inner aggregation with TOTAL and a field list gives NULL with no error, so `Sum(If(HarvestedOn = Max(TOTAL <HiveID> HarvestedOn), Kilos))` gave NULL on every row and in the totals row. A figure for each hive inside an outer aggregation goes through an Aggr(), and the skill gives three forms and says where they differ. Outer aggregations other than Sum() were not tested. Written on its own, `Max(TOTAL <HiveID> HarvestedOn)` gives each row its hive's latest harvest.
- **Telling a QVD read's mode.** In Qlik Cloud the data load editor's progress window shows `(QVD (row-based) optimized)` before an optimized read's `Lines fetched` line and nothing there for a standard read, matching Qlik's QVD files page on every tested read whose mode the page names. Read the mode there, or work it out from Qlik's pages, and never from how long a read took. 1.2.1 offered the read's time as a less sure guide. The message was read in Qlik Cloud only.
- **An object's own setting and the theme.** An object's own setting wins over the theme, where 1.2.1's list of values that can come from somewhere else had it the other way round. Read all of an object's properties before and after a change, and check what users will see.

**New**

- **Comparing two fields' texts inside an aggregation.** Inside Sum(), Count(), Avg(), Min() or Max() in a chart, a `<`, `>`, `<=` or `>=` comparison between two field values gave false on every row where either side was a text, with no error, even with the same text on both sides. So `Sum(If(Grade <= PriorGrade, 1, 0))` counts no harvest while the grades are texts such as A and B. Put the comparison in an Aggr() over the field that tells each row apart, as in `Sum(Aggr(If(Grade <= PriorGrade, 1, 0), HarvestID))`, or use `precedes`. The same comparison was right outside an aggregation, in the script, with a written value on one side and when both sides were numbers. These results held for values made in the script and worked out through Qlik's engine. That the same holds for texts read from a file or a database, and in a chart on a sheet, is inferred.
- **A dimension limit beside a measure that gives the totals row its own figure.** A limit that keeps the largest values, such as a top three, ranks each value by the figure the measure gives the totals row, worked out for that value alone, while each row shows its row figure. So with a Dimensionality() form the limit can keep values the rows do not show as the largest, with no warning. The skill gives four ways to keep both the limit and a figure of its own in the totals row, such as letting the limit rank a plain `Sum(Kilos)` placed first and putting the Dimensionality() form in another measure. Under such a limit with the rest suppressed, a totals row under the expression total still counted the values left out, while the Sum totals function added up the rows shown. These results held in tables with one dimension, made through the engine and sorted by the dimension's text, with nothing selected.
- **ValueList() and ValueLoop() dimensions.** Beside such a dimension a plain `Sum(Kilos)` shows the same figure on every row, and its totals row counts each record once for every row, so beside `ValueList('A', 'B')` it shows twice the row figure. A measure that matches each record to one value, such as `Sum(If(Grade = ValueList('A', 'B'), Kilos))`, gives each grade's kilos on its row and the right total. A measure picked for each row with Pick() and Match() gave NULL in the totals row. To keep a figure the same whatever grade the user selects, name the grade in each row's set, or clear the field, as `Sum({<Grade =>} If(Grade = ValueList('A', 'B'), Kilos))` does. These results held in straight tables whose only dimension was the ValueList() or ValueLoop() one, and where a measure compared ValueList() with a field, that field held texts.
- **A set on a field with no link to the data.** A set on a field in a table with no link at all to the data the aggregation reads never filters it, whether it names a value the field holds, a value it does not hold or nothing, as an inner set or as a lone outer set. The measure gives its figure as if that condition were not there, and the set's other assignments still apply. A user's selection in that field does not change the figure either. Tests showed this in Sum() and Count(), and no Qlik page read says what such a set does.
- **The order of the segments in a stacked or grouped bar chart.** When the second dimension is a plain field and comes before the measure in the chart's sort order, a sort on it is worked out once for the whole chart, so its values come in the same order in every stack or group of the chart's rows. A grouped bar chart whose second dimension is sorted by an expression draws its bars in that order, even where a later bar is larger, and this holds also when its first dimension is sorted by an expression to order the groups. In a grouped bar chart with the measure, sorted descending, between the two dimensions, each group's bars come in order of their own values instead. A bar chart that the Qlik MCP server makes with one dimension and no sort, and then gives a second dimension, stores the measure first in its sort order, so read the stored order, qInterColumnSortOrder, before relying on a sort on the second dimension. To give each bar its own order, the skill gives a second dimension that ranks each boat type inside its site's bar by `Rank(Sum(RentalFee))`, with a color expression that keeps each boat type one color, at the cost of the legend. The row orders were seen in the engine's straight mode, and the ranking dimension with two segments in each bar.
- **Numbers and text in one field.** In a table, a numeric ascending sort puts the text values before the numbers, and so does the default sort of a straight table made in the sheet editor. An alphabetical sort alone puts the numbers first, in numeric order, then the text. For a Slip field holding 1, 4, 9, 20, Beach and Ramp, numeric ascending gives Beach, Ramp, 1, 4, 9, 20.
- **A sort expression that gives NULL.** In a table sorted by one Sort by expression alone, a row whose expression gives NULL, as Only(SiteRank) does for a site with no rank, sorts as if the expression gave 0. So in an ascending sort of ranks from 1 up, the unranked sites come first, and `Alt(Only(SiteRank), 1E9)` puts them last. A NULL from Null() or from the data was not tested.
- **When to look something up.** When a request depends on something the user says about a chart, a bundle object, an extension, a theme or a newer object, the skill looks it up to check before acting on it. Before offering a workaround for something an object's own settings may now do, it searches What's new in Qlik Cloud. Before saying a straight table has no option for something, it reads Qlik's other straight table pages, such as Styling a straight table, and What's new.
- **Application preview and section access.** What's new in Qlik Cloud lists application preview, which shows a sheet while the app loads, under November 19, 2026, and Qlik's Configuring application previews page says preview is not supported for apps that use section access.
- **Drill-down groups.** When no field in the group has more than one possible value, the last field is used anyway, as Qlik's Drill-down groups page says.

**Now tested**

- **A variable with the name of a field.** Outside an aggregation a bare name read the variable, on every row and in the totals row, with a calculated label or without one, so adding such a variable silently changes every bare use of that field, with no error. Qlik's Examples of using a variable in an expression page gives a field before a variable when a measure's label is calculated, and that order did not show in the tests. Inside an aggregation, as in `Sum(Kilos)`, the field comes first. This held for a variable set in the script and for variables made through Qlik's engine, each sharing its name with a field that had one value on each row. The page advises against such names and suggests starting every variable's name with v.
- **Alternate states.** In a chart set to an alternate state, a variable defined with an equals sign gives the default state's figure unless its own set names the state, as `=Sum({Compare} Kilos)` does, while a variable without the equals sign follows the chart's state. An inner set that starts with `$` follows the default state too, and behind an outer set it ignores both the chart's state and the outer set, while an inner set with no identifier keeps them. 1.2.1 predicted the sets' part. In the default state, `{$}` alone, with no outer set in front of it, gave the same figure as no set, with one value selected and with nothing selected.
- **Chart functions beside a measure with a set.** In a table by one dimension with zero values shown, a Column(), NoOfRows() or Rank() column, with the measure's set kept inside the Rank(), brought back no value that the set left out, as RowNo(), Above(), Below(), Top(), Bottom() and Dimensionality() already did not. A Rank() whose own aggregation had no set brought every value back. So any measure in the same table that holds an aggregation with no set brings back every value the user's selection leaves possible, as long as the table shows zero values.
- **How an Aggr() breaks a tie.** With no sort criteria, an Aggr() breaks a tie in the order its dimension's values were first loaded, not in their text order, the order of their first records or how many records each has. Sort criteria on the Aggr()'s dimension set the order: (TEXT, ASCENDING), (TEXT, DESCENDING) and (LOAD_ORDER, DESCENDING) each broke the tie in their own order, and (FREQUENCY, DESCENDING) put the value with the most records first. These orders were seen in an Aggr() with one dimension, where three values tied.
- **Sorting by a Rank() column.** A chart sorted numerically by a Rank() column orders its rows by the rank's number, with the tied rows together. Set to sort that column as text instead, a chart of twelve rows gave the same order, with ranks 10 to 12 after 9.
- **MinString() and MaxString() over words and numbers.** Over a field that mixes words with numbers, with no dual among them, MinString() gave the lowest number and MaxString() the last word, with lowercase after capitals. The numbers came first, ordered by their number, and the words after them.
- **NullInterpret and Coalesce().** After `SET NullInterpret = '';` a blank cell in an inline table and an empty cell in a CSV file each loaded as NULL, and Coalesce() gave its fallback there. NullInterpret turns into NULL only the symbol it names: after `SET NullInterpret = 'n/a';` a cell holding n/a loaded as NULL and a blank cell as an empty text.

**Clearer**

- Notes that only said who ran a test, or how, are gone, and the source notes at the end of four reference files now say what the new lines rest on.

Each change was checked against Qlik's documentation or tested in Qlik Cloud. The test results in the README are from version 1.0.0.

## 1.2.1, 2026-12-17

The load scripts and data models skill now gives a test result in places where 1.2.0 said a behavior was predicted or not tested, and in one of them the result is the opposite of the prediction. It also drops passages that only repeated another one or only described how a test was run. The other four skills are as in 1.2.0.

**Corrected**

- **A renamed two-field Exists() on a QVD file.** When the same load writes the first field that Exists() names from the second, as in `LOAD HarvestID AS HarvestKey ... WHERE Exists(HarvestKey, HarvestID)`, the read stayed optimized, in a test on a small file. 1.2.0 predicted a standard read. A two-field Exists() whose first field the load does not write still gave a standard read.

**Now tested**

- **A copy kept apart with NoConcatenate.** A RESIDENT copy of a table of one field links to its source through that field. A copy of a table of two or more fields gets one synthetic key with its source over all of their fields, and a Sum() of a copied field then adds each distinct combination once, so two identical rows of the source count once. Drop one of the two tables, or rename the copy's fields, to keep them apart.
- **ApplyMap() with no default.** A value the map lacks comes back unchanged: a text as that text, a number read from text such as 007 as that number with its own text, and NULL as NULL.
- **Mapping keys that share a number.** Read from an inline table or a CSV file, keys such as 012, 12 and 0012 act as one key, with the text and the value of the first of them loaded, so ApplyMap() returns that value for any input with that number, whatever its text.
- **Keys built with `&` across apps and reloads.** Stored in a QVD file, such a key links to the same key built in another app or a later reload, as long as each part writes the same text. A date from Date() with no format code writes the app's DateFormat, and a computed number with a fraction writes the app's number separators, so keys with such parts stop linking between apps whose settings differ.
- **A field's first number format.** Every later number shows in it, and later text is read only through it, after a first load with Date() or Num() with a format code, Timestamp(), Money(), Interval(), Time(), MakeDate() or MonthStart(). In a field first loaded with Time(), later dates showed as 12:00:00 AM.
- **The memory of Num() and Timestamp() values.** As with Date(), they add no bytes in a field that has a format only while the field holds no text-only values. Once it held a few, a Num() value written #,##0.00 took 18 bytes and a Timestamp() value with a fraction of a day took 33, against 9 for a plain number.
- **Text() after a QVD file.** In a later load of a file the reload stored, and in a later reload that reads it, Text() gives the text each value arrived with, as tested on numbers read from text, such as 007.
- **A Join with no table named, under a preceding LOAD.** On an inline, generated or RESIDENT lower LOAD it is ignored with no error, as a Join that names its table is. The table loaded just before keeps its rows and fields, and the stack makes a table of its own.
- **Errors in Window().** Under the default ErrorMode, WRank() in a Window() with no sort, or RowNo() in a sliding window, fails the reload and the app keeps its earlier data. In the tests, the line the reload's record named was that of the statement just before the failing one.
- **DISTINCT after a join and after DROP FIELD.** A join into a table made with LOAD DISTINCT leaves it removing duplicates from later plain loads. A DROP FIELD that removes a field from that table ends this, while a DROP FIELD of another table's field does not.
- **Synthetic keys built on other keys.** In a model where one table shares two fields with each of two other tables, the engine built three synthetic keys, one of them on the other two, gave no loop message, and sums by a field of the third table came out right. The skill's way of counting loops cannot draw such a key, so read from the reload's `$Syn` lines which keys the engine built.
- **IntervalMatch with a key field.** A join of its result into either table left a synthetic key, and a repeated interval repeated rows in either join, so a sum over the values came out double after a join into the table of values. In a test of the key form, an interval whose start or end was NULL was left out, and one whose start or end was text, such as the text NullAsValue stores, acted as an open end on that side, where Qlik's page says such an interval is disregarded.
- **Section access and the reload's access check.** The check that fails a reload when the new security table leaves the reloading account without access also failed reloads in an open engine session, saved or not, and in a reload task started on a schedule.
- **ReloadTime() in the script.** It gives the finish of the last reload that succeeded and saved the app, so a failed reload leaves it where it was. In the first reload of a new app it gave the time the app was created, not NULL, so a script that tests it for NULL never finds its first reload.

**Shorter**

- Notes that only described how a test was run are gone, and four passages that appeared twice in the reference files now appear once.

Each change was checked against Qlik's documentation or tested in Qlik Cloud. The test results in the README are from version 1.0.0.

## 1.2.0, 2026-12-16

The load scripts and data models skill covers five topics it was missing, corrects statements that could lead to a wrong script, and now says the same thing wherever two of its passages disagreed. The other four skills are as in 1.0.1, apart from one correction in two of them.

**Corrected**

- **Exit Error.** The example now says the whole statement, its message and its condition, has to stay on one line, and that a long condition can be worked out first into a variable.
- **What a preceding LOAD can sit above.** The skill now says that when the lower LOAD of a preceding load reads an inline table, AUTOGENERATE or a RESIDENT table, most prefixes written on it are ignored with no error. So a preceding LOAD above a CrossTable gets the wide columns, and fails when it names a field the CrossTable would have made.
- **DISTINCT in a preceding load.** It belongs on the top LOAD. On an inline, generated or RESIDENT lower LOAD it is ignored, and the identical rows stay.
- **File paths in an app in a shared space.** A path that names the space, such as `lib://Coop:DataFiles/hives.csv`, reads that space's data files. A path that starts `lib://DataFiles/` does not, so a LOAD of a file that is only in the shared space fails with `Cannot open file`.
- **IntervalMatch when the intervals table repeats an interval.** It gives one row for each intervals row that holds the value, so a repeated interval repeats rows, and `LOAD DISTINCT` gives each pair once.
- **Reading Qlik's What's new page.** The Qlik Cloud administration skill, and the sheets and charts skill's guide to recent changes, now say to fetch the page's `.md` copy first, and its feed if that fails, as the skills' other instructions for reading it already do. The page's usual address returned none of its entries when checked.

**Made consistent where two passages disagreed**

- **A stop when a source arrives empty.** Stopping the reload is now a choice everywhere, the delivery checklist included, for when a mistake would cost too much or the owner wants it. A script without one is not at fault for that alone.
- **Testing a change.** A test runs in a scratch app the user agrees to, and the real app is reloaded only when that is the task.
- **Section access.** The script gets no reduction field and no security table unless security is asked for, each person who edits and reloads the app gets a row of their own, as Qlik's page recommends, and several apps share one security routine only once their security blocks are already the same and their owners agree. The cases where a reload fails on section access are now listed the same way in both places.
- **When a calendar table earns its place.** When each day carries data of its own, such as a holiday, when a fiscal period comes from a table of its own, or when its fields make set analysis simpler, such as a field that holds each date's comparable date last year.
- **The minute of the day.** On a whole number of seconds, Floor() after dividing by 60 gives the same minute as Div(), so the example and the caution beside it now agree.
- **Age in years from dividing days by 365.25.** On the anniversaries tested it came out a year short of Age(), and it agreed on the day before and the day after each one.
- A worked count of synthetic keys now follows the rule the skill gives, and says to read which keys the engine built from the reload's output before counting a model whose keys share a field.
- Two statements that went further than their tests now say what was tested and what is expected: how a field's first number format carries to later loads, and which read a renamed two-field Exists() gets on a QVD file.

**New**

- A Join prefix on an inline, generated or RESIDENT lower LOAD of a preceding load is ignored with no error, so it joins nothing while the reload succeeds. A table shows what every prefix and clause does on the lower LOAD and on the top LOAD.
- **Comparisons with NULL in a LOAD.** A value compared with NULL gives false for `=`, true for `<>` and NULL for `<` or `>`, so `WHERE Treatment <> 'Oxalic'` also keeps the rows that have no treatment. Also covered: an empty text is a value, not NULL, and text comparisons are case sensitive.
- **How a new table is named when its label is already in use.** It gets the label, a hyphen and its table number, such as Harvests-4, so a later statement that guesses the name fails the reload. Give each table a label of its own, or read the name with TableName().
- The script's Window() function, with WRank() and ties: partitions, sorts, running totals, conditions, how a tie's rank shows, and how to get both Window() and GROUP BY, which fail together in one LOAD. In a chart, an expression that holds Window() gives no value.
- **The regular expression functions in a script.** MatchRegEx() needs the pattern to cover the whole text, ExtractRegEx() and SubFieldRegEx() with no field number make one row for each match, and a pattern that is not valid gives no error, so test it with IsRegEx() first.

**Moved**

- Four passages went from the skill's main file to its reference files, word for word, so the main file stays no larger than it was: TableName() in a loop, ReloadTime(), how a later QVD load can change a field's format, and the counts MERGE writes to the reload log. The main file says when to read each one.

Each change was checked against Qlik's documentation or tested in Qlik Cloud. The test results in the README are from version 1.0.0.

## 1.0.1, 2026-12-09

Corrections to a few small errors that could lead to a wrong answer, plus one date function that was missing.

- **Fixed:** Setting the view an app opens on. The sheets and charts skill suggested a default bookmark first, though its selections narrow every sheet. It now asks how each sheet should look before anyone selects anything, and suggests the approach that fits, such as a button that switches the period or a measure that shows the latest period until a date is selected.
- **Fixed:** Keeping a period to one sheet. The sheets and charts skill now also suggests giving that sheet its own alternate state.
- **Fixed:** Loading from a table name that was never created. When a load's rows are added to an existing table because the field names match, its own table name never exists, so a later RESIDENT load from that name fails the reload. The load scripts skill now says so plainly.
- **Fixed:** When `//` starts a comment in TRACE text. The advice now matches what was tested, including that the `//` in a path such as `lib://` does not start one.
- **Fixed:** Checking whether a master measure ignores the filter Qlik Answers applies. The old check could report a problem that wasn't there. The Qlik Answers skill now compares the result with the same figure worked out a second way.
- **Fixed:** A modifier such as `{<Region=>}` inside a master measure. The Qlik Answers skill now confirms, from a test, that it removes Answers' filter on that field while Answers' other filters still apply.
- **Fixed:** Two Qlik Cloud administration notes, on reading a user's group list and on what a show condition hides, said more than was tested. They now say only what was checked.
- **Fixed:** Reading Qlik's "What's new in Qlik Cloud" page. The skills now fetch it in a form that returns the full list of changes.
- **New:** Quarter(), including its option for a fiscal year that starts in another month.
- **ChatGPT:** In the ChatGPT download, set identifiers such as `$1` appeared with a backslash in front, as `\$1`, which Qlik doesn't accept. They now appear as Qlik writes them.
- **Checked:** Each correction was checked against Qlik's documentation or tested in Qlik Cloud. The test results in the README are from version 1.0.0.

## 1.0.0, 2026-12-06

The first public release.

- **New:** Load scripts and data models, covering QVD files and incremental loads, joins and mapping, calendars, dates and time zones, reload errors, synthetic keys, section access, large apps, and moving scripts to Qlik Cloud.
- **New:** Chart expressions and set analysis, covering set modifiers and identifiers, Aggr(), TOTAL, Above() and the other functions that look at other rows, and measures that return 0, give wrong totals or ignore selections.
- **New:** Sheets and charts, Qlik Cloud administration, and Qlik Answers and the other AI features in Qlik Cloud, including Qlik Answers custom skills and the Qlik MCP server's tools for changing sheets.
- **New:** Every Qlik behavior it relies on was checked against Qlik's documentation or tested in Qlik Cloud. Where something couldn't be confirmed yet, it says so.
- **Checked against:** Qlik Cloud as of December 2026, on Claude Haiku 5.5, Sonnet 5.5 and Opus 5.5, and on the hard tasks also on Claude Fable 5.2.
