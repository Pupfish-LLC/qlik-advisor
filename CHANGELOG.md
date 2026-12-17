# Changelog

Every release of Qlik Advisor by Pupfish is listed here, newest first, in plain words for Qlik people. Each entry says what you can now do, what works better and what was fixed, so you can tell whether an update matters to your work.

Version numbers: the first number changes when the plugin changes how it works in a way you would notice, the second when a skill gains or loses something, and the third for corrections.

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
