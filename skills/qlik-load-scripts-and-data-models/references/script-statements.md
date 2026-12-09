# Script statements

Read this when you store an expression in a variable or pass a parameter to one, write a TRACE, a preceding LOAD, a GROUP BY, a MERGE, an include or a row limit, use a name made with AS, stop a reload on purpose, or need to predict what a statement will do. Sections 1 to 3 hold how a script runs, how dollar-sign expansion changes a statement before it runs, and how the order of statements decides what Exists() sees. Sections 4 to 11 hold the tested rules of GROUP BY and names made with AS, the SQL forms that fail in a LOAD, functions, missing inputs and how a reload ends, MERGE, TableName(), TRACE, and row limits. ReloadTime() and time zones are in `references/values-and-dates.md` section 7. Section 12 says how to run a small test, and section 13 what to read for before delivering a script.

Everything here was tested in Qlik Cloud on made-up data, reloaded through the reloads service or through the Qlik MCP server, under a script header with DateFormat M/D/YYYY and the default ErrorMode, unless a line says otherwise. A result is a fact for the shape tested. A rule tested for one statement says nothing about a statement next to it or like it. So for a statement that has no entry here, read its own Qlik page, and when the rule of a similar statement suggests what it will do, tell the user that as a prediction, with the test that would settle it.

## 1. How a script runs

The engine runs the script one statement at a time, from its first line to its last, and each statement sees only what the statements before it left in the model and in the variables. Control statements, such as IF, ELSE, FOR, NEXT, SUB and CALL, change which statement runs next. Qlik's page on script statements and keywords sets two rules of form. A regular statement, such as LOAD, SET, LET, STORE, DROP or TRACE, may run over any number of lines and must end with a semicolon. Each clause of a control statement must stay on one line and ends at a semicolon or at the end of the line.

A LOAD runs in Qlik's engine and uses Qlik's syntax. A SQL SELECT is sent, after dollar-sign expansion, through the connection to the database, which runs it, as Qlik's SQL page says of the SQL statement, so the database's syntax applies inside it and nowhere else. Under the default ErrorMode the first statement that fails stops the reload, and nothing after it runs. Section 7 says what a failed reload leaves.

A preceding LOAD is a LOAD with no source of its own, none of the source clauses Qlik's Load page lists: FROM, RESIDENT, INLINE, AUTOGENERATE, FROM_FIELD and EXTENSION. It reads the rows of the LOAD or SELECT directly below it, and Qlik's page on loading data from a previously loaded table says that any number can be stacked, with the bottom statement evaluated first and the top one last. These were tested:

- The table holds the top LOAD's fields and rows only, since the statements below it pass their rows up and make no table of their own. The reload log printed one line of fields found and one count of lines fetched for the whole stack, those of the top LOAD.
- Exists() in the top LOAD saw only the rows the top LOAD had kept so far. The values of the statement below did not count as loaded, over an inline load and over a RESIDENT load alike (section 3).
- The semicolon that ends the upper LOAD, which is the form in Qlik's own example, did not cut it from the statement below, and neither did a LET written between the two. Each of these was tested in one reload.
- With a label above each of the two LOADs, the table took the lower LOAD's label, and the label above the top LOAD was not used. This was tested in one reload. A stack with one label, above its top LOAD, took that label in the checks of section 3, so give a stack one label only, written above its top LOAD.
- The upper LOAD can use a name the lower statement made with AS, while a LOAD cannot use a name it makes itself (section 4).

To sort, or to use the Join, Crosstable or IntervalMatch prefix, use a RESIDENT load instead of a preceding LOAD. A preceding LOAD cannot sort with ORDER BY, which Qlik's Load page allows only when the source is a table already loaded, and Qlik's page on loading data from a previously loaded table says those three prefixes cannot be used with a preceding LOAD.

## 2. Dollar-sign expansion and variables

Qlik's dollar-sign expansion page says the replacement is made just before the statement is evaluated. So every `$(...)` becomes text first, and the engine then reads the statement as if that text had been typed. Its effects, each tested:

- `$(vOther)` inside a SET stores the text vOther held at that moment, not a reference to vOther.
- A variable that does not exist is replaced by nothing, with no error, so `SET vMeasure = Sum($(vNoSuchVariable));` stored `Sum()`.
- SET stores the text after expansion and does not evaluate it. LET evaluates it, as Qlik's Let page shows with `3+4`, which SET stores as text and LET as 7.
- SET removes square brackets around a whole value, so `SET vField = [Hive Name];` stores `Hive Name`, while brackets around part of a value stay. It also removes single or double quotes around one value, while quotes around a list such as `'North', 'South'` stay. The reload log prints a SET line after expansion and before those brackets and quotes are removed, so read what was stored from the variable itself, not from the log.
- A comma inside one actual parameter splits it into two parameters, in the script and in a chart, with no error, and parameters beyond those the variable uses are dropped, as Qlik's page on expansion with parameters says. So `$(vKilos(Year={2025}, Region={'North'}))` passed only `Year={2025}`. In a chart, a comma inside quotes, square brackets, parentheses, or quotes inside braces split the parameter too. In the script only a bare comma was tested. Passing one modifier per parameter, or building the whole text in a LET, should avoid the split (not tested), so check the stored text.

**`$(=...)` in the script.** In a SET or a TRACE, every `$(=...)` was replaced by nothing, a constant such as `$(=2024+1)` included, with no error line. That held when the reload ran through the reloads service and when it ran in an engine session, whether or not the field that the expression names had been loaded, with the SET or TRACE placed before the script's LOAD of that field and after it. So `SET vLatestKilos = Sum({<Year={$(=Max(Year))}>} Kilos);` is stored as `Sum({<Year={}>} Kilos)`, which returned 0 in a chart, while the same text typed in a chart works. Why the expansion comes out empty in the script is not known. The data load editor was not tried, and since its reload also runs in an engine session it is predicted to behave the same. To store such a measure for charts, write a stand-in character where the dollar goes and put the dollar back in a LET, which stored the measure whole and gave the right figure in a chart:

```
SET vLatestKilos = Sum({<Year={@(=Max(Year))}>} Kilos);
LET vLatestKilos = Replace('$(vLatestKilos)', '@', '$');
  // the SET stores the @ form untouched, and the LET puts the dollar back, so the text is expanded only in the chart
```

To use a value the data gives inside the script itself, load it into a table and read it into a variable with Peek(), such as `LET vLatest = Peek('LatestYear', 0, 'YearList');`, which read the first row's value in a test.

## 3. Order, and the first row per key

Exists() reads a field's list as it stands when each row is read, and that list holds what every earlier load into the field put there (`references/model-wiring.md` section 6). So the place of a load in the script decides what its Exists() sees. These ran in one reload, each with field names of its own, all on the same five inspection rows for three hives:

- A preceding LOAD with `WHERE NOT Exists(AHive)`, over an inline load whose rows came latest first for each hive, kept 3 rows, the latest of each hive. Had the lower statement's values counted, it would have kept none.
- Over a RESIDENT load sorted with `ORDER BY BSrcHive, BSrcDay DESC`, whose source table used other field names, it again kept the latest row of each hive. With no ORDER BY, it kept the first row of each hive in the order the source table held them. So the sort decides which row is the first.
- When a table loaded above this load had already put the three hives into the same key field, the same load kept no rows, with no error, since every hive was already in that field's list. Its table still existed with its fields and 0 rows, so NoOfRows() returned 0, not NULL. In another reload, an Exit Error line after such a load, with the condition that the load's table had 0 rows, failed the reload with its text.
- The two-argument form of Exists() worked in the shape where the one-argument form kept nothing in the check above. With the hive table again loaded first, into DHive, the preceding LOAD `LOAD DHive, DInspectedOn, DNote, DHive AS DSeen WHERE NOT Exists(DSeen, DHive);` over the same rows kept the latest row of each hive, and after `DROP FIELD DSeen;` the table had its three fields. The hive table's values did not count, since DSeen is a field only this load writes.

A SQL SELECT below the preceding LOAD was not tested, since the test space has no database. The main file's example rests on two things: that the database returns the rows in the order that the SELECT's ORDER BY asks for, and the tested behavior of the LOAD above the SELECT.

The other route to one row per key is a RESIDENT load sorted by the key, whose WHERE keeps a row when its key differs from the key of the row before, which `Previous()` returns. That was tested, and also with a sort by key and load order that kept the last row loaded for each key (section 8). A load that compares keys with NOT Exists() in an incremental load is in `references/model-wiring.md` section 6.

In the same way, the order of the loads decides which values reach a field first. `references/values-and-dates.md` section 2 says what each kind of first load into a field does to the later loads into that field.

## 4. GROUP BY, and names made with AS

- **GROUP BY needs an aggregation.** A grouped LOAD that aggregated nothing failed the reload with `Aggregation expressions required by GROUP BY clause.`, also when every loaded field was listed in the GROUP BY. Under ErrorMode 0 the error was listed in the reload log, the next statement ran, and no table was made. The same load with one Count() added loaded. To remove duplicate rows, use LOAD DISTINCT, which acts on the whole table (`references/model-wiring.md` section 4).
- **Every other field must be grouped.** Qlik's Load page says no field other than those in the GROUP BY may be used outside an aggregation function. A grouped load that used such a field outside an aggregation failed the reload with `Invalid expression`, from inline rows and from a file. Under ErrorMode 0 it left a table with its fields and 0 rows. Add the field to the GROUP BY when it belongs to the group, or wrap it in an aggregation that fits its meaning, such as Only(), which Qlik's Only page says returns the value when the group holds one and only one, and NULL otherwise, or MaxString(), which returns the last text value in sort order.
- **A name made with AS is unknown in the same LOAD.** A load such as `LOAD Kilos * PricePerKilo AS Revenue, Revenue - Costs AS Margin` fails with a `Field '...' not found` error that names the field made with AS. A load of this shape was tested with other field names, and its error named its own field made with AS. Three fixes loaded and gave the same figures: a preceding LOAD that uses the name, the expression written out again, and a RESIDENT load of the table already made.
- **A filter on grouped rows** goes in a preceding LOAD above the GROUP BY, as its WHERE, which loaded and kept the expected rows in a test. HAVING fails in a LOAD (section 5).

In ten failed reloads whose summary and script are both on record, among them a missing file, an Exit Error, a field not found, a semicolon in TRACE text, and GROUP BY and CONCATENATE failures, the line number in the reload's summary was one less than the line where the failing statement starts. For a missing Must_Include it was two less. So look at the lines just after the one the summary names.

## 5. SQL forms in a LOAD

Each SQL form below failed in a LOAD, and the Qlik form beside it loaded in the same tests unless the row says otherwise. Inside a SQL SELECT, the database decides whether these forms work and what they do, which was not tested here.

| SQL form | What happened in a LOAD | A Qlik form |
|---|---|---|
| HAVING after GROUP BY | `Unexpected token: 'Having', ...`, and the reload failed | A WHERE in a preceding LOAD above the GROUP BY |
| `Count(*)` | `Unexpected token: ')', ...` | `Count(Field)` or `Count(1)` |
| LIMIT n | `Unexpected token: 'Limit', ...`, and the reload failed | `First n LOAD ...` (section 11) |
| IS NULL | `Unexpected token: 'IS'` | `IsNull(Field)` |
| BETWEEN | `Unexpected token: 'BETWEEN'` | `Field >= 5 and Field <= 12` |
| IN with a list | `Unexpected token: 'IN'` | `Match(Field, 101, 102)`, which Qlik's Match page says is case sensitive, or MixMatch(), which is not |
| CASE WHEN | `Unexpected token: 'WHEN'` | `If()`, or `Pick(Match(...))` for several cases (not run) |
| ROW_NUMBER() OVER | `Unexpected token: '('` | RowNo() in a RESIDENT load with ORDER BY. For a number that starts again at 1 for each key, a RESIDENT load sorted by the key with `If(Key = Previous(Key), Peek('Counter') + 1, 1) AS Counter` gave 1, 2, 1, 2, 3, 1 over three keys, and so did `AutoNumber(RowNo(), Key)` |
| UNION | `Unexpected token: 'UNION'` | CONCATENATE, with DISTINCT on that load if duplicates must go. DISTINCT then acts on the whole table, and goes on removing duplicates that later CONCATENATE loads add to it (`references/model-wiring.md` section 4) |
| WITH name AS (...) | `Unknown statement: WITH ...` | A RESIDENT or preceding LOAD, then DROP TABLE of the working table (not run as a replacement) |
| JOIN ... ON | No ON clause exists, by Qlik's Join page (not run) | A JOIN matches on every field name the two tables share, so rename fields until only the key is shared (`references/model-wiring.md` section 5) |
| An alias used in the LOAD that makes it | `Field '...' not found`, naming the alias | Section 4 |

`Count(*)` was tested in the field list of a GROUP BY load. IS NULL, BETWEEN and IN were tested in a WHERE clause. CASE WHEN and ROW_NUMBER() OVER were tested in the field list. UNION was tested between two LOADs, and WITH was tested before a label. Each of these ran under ErrorMode 0, which lets the script go on after a failed statement, and each was listed in the reload log with ScriptError "Syntax Error", while the statement that held it made no table. HAVING and LIMIT failed the reload under the default ErrorMode.

## 6. Functions that do not exist, and ones that do something else

- **A name that is not a Qlik function is a syntax error.** `LOAD Divide(6, 3) AS Ratio AUTOGENERATE 1;`, a LOAD of `YearMonth(46200)`, and `LET vRatio = Divide(6, 3);` each gave `Unexpected token: '(', expected one of: ...`, ScriptError "Syntax Error", and no table, under ErrorMode 0. The log printed the error and not the failing statement's text. The message does not name the function, so a missing function reads like a typo. Divide() and Division() were on none of Qlik's function pages, in a check of 40 of them on October 31, 2026, and the date and time functions page lists no YearMonth(), only SetDateYearMonth(), which sets the year and month of a date. Check each function you write, and each one you name in an explanation, on its Qlik page.
- **Division.** `/` returns the ratio, and in a chart test `1/0` returned NULL, not an error, as IsNull() showed. `Div(a, b)` returns only the integer part, so Qlik's Div page gives 3 for `Div(7, 2)`. In the same chart test, a division by 0 inside Alt() returned the fallback: `Alt(1/0, 99)` gave 99.
- **Alt() is no fallback for text.** Qlik's Alt page says it returns the first argument that has a valid number representation. On a text field, `Alt(Keeper, 'None given')` returned 'None given' on every row, the filled ones too, since no text value has a number.
- **A blank cell in a CSV file is an empty text, not NULL.** `Coalesce(Keeper, 'None given')`, which returns its first argument that is not NULL, kept the blank cells blank. `Coalesce(EmptyIsNull(Keeper), 'None given')` and `If(Len(Trim(Keeper)) = 0, 'None given', Keeper)` filled them. `references/values-and-dates.md` section 6 covers NULL.
- **Text() takes one argument.** With a format as a second argument it was an invalid expression in a chart test. To format a number, use Num() or Date() with the format code.

## 7. Missing inputs, and how a reload ends

Qlik's ErrorMode page gives three settings. ErrorMode 1 is the default, and the script stops at a failure. ErrorMode 0 ignores the failure and goes on with the next statement. ErrorMode 2 raises an "Execution of script failed..." error at once.

| What happened | Under the default ErrorMode | What the app held afterwards |
|---|---|---|
| A LOAD of a missing file | The reload failed with `Cannot open file: '...' (Connector error: File not found)`, and nothing after it ran | All of the last good data |
| The same under ErrorMode 0 | The error was listed, the script went on, and the reload succeeded | The new tables, without that one |
| `$(Include=...)` of a missing file | No error was raised, nothing in the file ran, and the reload succeeded | The new tables, without any table the file would have made |
| `$(Must_Include=...)` of a missing file | The reload failed with `$(MUST_INCLUDE= ... file not found.`, and nothing after it ran. Tested with the folder present | All of the last good data |
| A CSV file that holds only its header row | No error. The table existed with its fields and 0 rows | The new tables |
| `Exit Error 'text' when condition;` with the condition true | The reload failed with `Error raised by script: text`, and nothing after it ran | All of the last good data |
| `Exit Script` | The script stopped there and the reload counted as succeeded | Only the tables loaded before it, so the previous data was gone |
| A syntax error, such as HAVING in a LOAD | The reload failed at that statement | Not checked, and predicted to be all of the last good data, as after the other failures |

So a failed reload is the safe way to stop: the app keeps the data of its last successful reload, and whoever opens the failed reload sees the error. That was tested in six failed reloads: four failed on purpose by Exit Error, one by a missing file and one by a missing Must_Include file. Exit Script is no way to stop on bad data, since the app is left with what loaded before it.

Qlik's Include page says plain Include fails silently when the file cannot be found and Must_Include gives an error. A later sentence on the same page, in its section on folders in spaces, says the file and every folder must already exist or the reload fails. That sentence did not hold for the plain include: in three tests of an include whose file was missing, among them one with the folder that should hold the file present and one with that folder missing, the reload did not fail, and the reload log showed no line at all for the include. So use Must_Include for a file the script cannot run without, and after a change to include paths check that each include ran, for example with one TRACE line at the top of each included file, since a missing include leaves no line of its own in the reload log.

`Exit Error` takes `when` or `unless` with a condition, which may call a function, as `when NoOfRows('LatestInspection') = 0` did. Since it is a control statement, Qlik's Exit error page says it must not cross a line. Write its text in plain words, since the person who opens the failed reload reads it. An empty source does not fail a reload, so where an empty source must not replace the data, count its rows with NoOfRows() and fail the reload on purpose with Exit Error when there are none, as the main file's example does. Write the condition as `Alt(NoOfRows('LatestInspection'), 0) = 0`. When the table was never made, for example because its rows went into an earlier table with the same field names, NoOfRows() returns NULL, and in a test `NoOfRows('X') = 0` then did not fire, while the form with Alt() did. The form with Alt() also fired on a table that existed with 0 rows.

Some checks return NULL rather than failing, which makes them safe tests before a load:

- FileSize(), FileTime() and QvdCreateTime() of a missing file returned NULL with no error, in a test under ErrorMode 0 that would have listed any error, so any of them can tell a first run, before the file exists, from a later one, as in `IF IsNull(FileSize('lib://Coop:DataFiles/harvests.qvd')) THEN`.
- NoOfRows() returned NULL, with no error, for a name that no table carried, also when that table's rows had gone into an earlier table with the same field set, and 0 for a table that existed with no rows. Peek() on row 0 of a table with no rows returned NULL.
- CONCATENATE into a table name that no table carried failed the reload with a `Table '...' not found` error naming it.

**ScriptError** holds the last error, and it is reset after each statement that succeeds, so read it in the statement right after the one that may fail. Reading it after a failure needs ErrorMode 0, since under the default the script stops. It is a dual value. A missing file through a `lib://` connection gave the text "Connector error" and the number 23, not 8, the number Qlik's ScriptError page gives for "File not found" and uses in its example. So a test of ScriptError against 8 skipped its branch after a missing file, while `ScriptError <> 0` caught it. The SQL forms of section 5 and the missing functions of section 6 gave "Syntax Error". ScriptErrorCount counts the errors so far, and ScriptErrorList lists them.

What a failed reload does to a task chained after it was not observed, since these reloads were started through the API and not by a task. Qlik's page on working with tasks describes starting a task when a chosen task runs successfully, so a task chained that way should not start after a failed reload, which was not tried. The same page also offers starting a task when another task fails, or when it finishes whatever its result, so a task chained in either of those ways should start after a failed reload, which was not tried either.

## 8. MERGE beside plain loads

The form is `MERGE ON HiveID CONCATENATE (Hives) LOAD ...`, and Qlik's Merge page says the first field of the load must hold the operation as text: 'Insert', 'Update' or 'Delete', or 'i', 'u' and 'd'. Each MERGE writes a line to the reload log with its counts, such as `Merge processed: 1 inserts, 1 updates, 0 deletes`. The operation field was not added to the table. An updated row kept its place in the table, and an inserted row was added at the end.

The tested shape was one table built in four steps: a base load, a first MERGE, a plain CONCATENATE that added a row with a key the table did not yet hold, and a second MERGE that updated that key. The second MERGE overlooked the plain row in exactly the runs where the first MERGE counted 0 inserts and 0 deletes, which happened when it only updated keys the table already held, one or two of them, or when it loaded no rows. The second MERGE then counted an insert, so the key was left with two rows, the old and the new. In the runs where the first MERGE counted at least one insert or delete, whether or not it also updated rows, the second MERGE located the plain row, and one row was left for that key. A row marked Update whose key the table did not hold was counted as an insert, and the second MERGE then found the plain row. Why the first MERGE's counts decide this is not known.

Reading the base from a QVD file, and the MERGE input and the plain row from CSV files, changed nothing. In every test, a second MERGE found a row that a MERGE had inserted, or one loaded before the first MERGE. Adding a sequence number field to both MERGE statements left the duplicate in place too, with or without a sequence number on the plain row. What removed it was a RESIDENT load sorted by key and then by load order, newest first, which kept a row only when its key differed from Previous() of the key.

Every MERGE test ran in a normal reload. Qlik's Merge page describes how MERGE behaves in a partial reload too, which was not tested. Since a second MERGE can overlook a row that a plain load added, keep a table's changes to one method: MERGE for every change, or plain loads with a step at the end that keeps one row per key. When a script must mix them, read the `Merge processed` line of each MERGE in a test reload. Other shapes were not tested, so predict them from the first MERGE's counts and confirm with a small test on inline tables (section 12) that writes out the key's rows after each step.

## 9. TableName() and the table functions

Inside a LOAD, TableName() returned NULL when its argument came from RecNo(), IterNo() or a field, and NoOfRows() of that NULL was NULL too. It worked with a constant, with arithmetic on constants, with a loop variable written as `$(i)`, and inside Evaluate(). FieldName(RecNo(), 'Hives') did work inside a LOAD. Qlik's table functions page says the first table has number 0, and its own example loops over tables from 0 and over fields from 1, so check each function's starting number on its page. This loop listed each table with its row count:

```
FOR i = 0 TO NoOfTables() - 1
  TableList:
  LOAD TableName($(i)) AS TableListed, NoOfRows(TableName($(i))) AS RowsListed AUTOGENERATE 1;
NEXT i
  // each pass loads the same two fields, so the passes add their rows to one table, TableList
```

In a test of this loop with two tables loaded before it, it listed those two with their row counts, and not its own table, since the bound is worked out when the FOR line runs.

## 10. TRACE

TRACE is a regular statement, so it needs its own semicolon, and its text is read after dollar-sign expansion. Each case below was tested, most in one reload:

- **A TRACE left without its closing semicolon** ran on to the next semicolon in the script, and everything in between became its text. In a test, a whole LOAD became text and never ran, the script went on, and only a later DROP TABLE of that table failed, with `Table not found`. In another, where no later statement touched the table that the swallowed LOAD would have made, the reload succeeded with no error, and no table carried that name afterward. Neither swallowed LOAD held quotes or square brackets, and a swallowed statement that holds them was not tried. At the end of an IF branch it swallowed the ELSE, and as the script's last statement it did no harm. Other regular statements left open are predicted to run on in the same way.
- **An apostrophe in the TRACE text, outside quotes,** opened a string that ran to the next apostrophe anywhere in the script, and what lay between was skipped with no error while the reload succeeded. With no later apostrophe, the rest of the script was skipped. Inside a SUB it behaved the same way: an END SUB inside the open string did not end the SUB, which ended at the next END SUB after the string, and when no later apostrophe came, the rest of the script was skipped.
- **A semicolon in the TRACE text, outside quotes,** ended the statement, and the rest failed the reload with `Unknown statement: ...`. A variable can bring one in, since a SET drops the quotes that surround a single value, so `SET vNote = 'hives checked; honey next';` followed by `TRACE $(vNote);` failed the same way. Inside quotes written in the TRACE itself, a semicolon was printed as text, with the quotes.
- **`//` in the TRACE text after expansion** made the rest of the line a comment, its semicolon included, so the TRACE swallowed the next statement, and the statement after that ran. It did so where the `//` came right after a space, in three tests, and right after a letter, right after a digit or at the start of the text, in one test each. Right after a colon, as in a `lib://` or `https://` path that a variable put in the text, it started no comment in three tests, and the TRACE printed its whole text. Inside a SUB, a TRACE text whose `//` did start a comment ran past END SUB, the SUB then called itself again and again, and the reload was cancelled after about 8 minutes.
- **`[[` after expansion,** in a TRACE inside a SUB, ran past the semicolon and past END SUB, the rest of the script then ran again and again inside the SUB, and the reload was cancelled after about 5.5 minutes. This rests on one reload log, whose TRACE text held other brackets too, so it is inferred, not shown, that `[[` alone set it off.

So end every TRACE with its own semicolon, and keep its text, after expansion, free of apostrophes, semicolons, `//` and `[[`, apart from a `//` right after a colon in a path. Inside single quotes written in the TRACE itself, a semicolon and a `//` each printed as text, with the quotes. An apostrophe or `[[` inside single quotes was not tested, and neither was any of the four inside double quotes or square brackets. The text a TRACE prints for a value can differ from the text the finished app shows for it, since during the reload a value keeps the text it arrived with, as "What a field holds" in the main file says. So to learn what users will see, evaluate the value with an expression in the app after the reload, rather than trusting what the TRACE printed.

## 11. Row limits, row order, Peek() and Previous()

- **The top rows.** `First 3 LOAD ... RESIDENT HiveTotals WHERE Kilos > 100 ORDER BY Kilos DESC;` kept the 3 highest rows among those over 100. First stops once it has loaded that many rows, as Qlik's First page says, and a row the WHERE drops is not loaded, so it does not count toward the number. With fewer rows passing than the number asked, every passing row was kept.
- **RowNo() and RecNo() in a WHERE.** Inside a WHERE, RowNo() is the number of rows already kept, not counting the row being tested, so `WHERE RowNo() <= n` kept one row more than n. `WHERE RowNo() < n` and `WHERE RecNo() <= n` kept n. In a RESIDENT load with ORDER BY, RecNo() is the row's place in the sorted order, rows the WHERE drops included, so in a test `WHERE Kilos > 160 and RecNo() <= 2` kept only the passing rows among the first 2 of all rows, and dropped a row that passed the condition at the third sorted place. These row-number forms in a WHERE were tested in RESIDENT loads with ORDER BY. With no ORDER BY, RecNo() was the row's place in the source.
- **RowNo() in a preceding LOAD.** Qlik's RowNo page says it returns 0 in the LOADs below the top one.
- **Peek() and Previous() read rows in load order,** so sort first with ORDER BY in a RESIDENT load. In a test, a column of days since the previous row of the same key, made with Peek() in a RESIDENT load of a table read from a file sorted by another field, came out empty on every row with no error, and the same load with ORDER BY on the key and the date gave the right gaps. Qlik's Peek page says Peek() with no row number reads the last row loaded. Previous() reads the previous input row that a WHERE did not discard, as Qlik's Previous page says, and returns NULL on the first row.
- **Under QUALIFY \*,** Peek() needed the qualified name of the output field, such as `Peek('Harvests.RunningKilos')`, while Previous() took the input field's name.

## 12. How to run a small test

For a test, use a scratch app that the user agrees to, and never their real app unless reloading it is the task. Build the data inline or with AUTOGENERATE and rules such as RecNo() and Mod(), never random values, so the result can be worked out in advance, and write that prediction down before the reload. Give each check its own tables and field names, so that no two checks concatenate or link. Use ErrorMode 0 when each error should be listed and the next check still run, and set it back after. Read results from the reload log and, for what users will see, from an evaluation after the reload. Report the result for the shape tested only, and say what it does not show.

## 13. Before you deliver a script

Read it line by line and check that each of these holds, then walk one row through each statement in the order they run.

- A load with exactly the field names of an earlier table is meant to add its rows to that table. Two or more names shared by two tables make a synthetic key only where you want one. And no shared name makes a loop, which Qlik calls a circular reference: a second path between two tables that already reach each other (`references/model-wiring.md`).
- No SQL form sits in a LOAD (section 5), and each function exists and does what the line assumes (section 6).
- Each GROUP BY has an aggregation, with every other field grouped, and no name made with AS is used in the LOAD that makes it (section 4).
- Each stack of preceding LOADs has one label, above its top LOAD, and nothing depends on a preceding LOAD sorting its rows, since it cannot use ORDER BY (section 1).
- Each NOT Exists() sees only the values it should, given every load of that field above it (section 3).
- Each variable holds the text the statement needs after expansion, and no `$(=...)` sits in a SET (section 2).
- Peek(), Previous() and row numbers run on sorted rows (section 11).
- Every regular statement ends with its own semicolon, and TRACE text, after expansion, holds none of the characters of section 10.
- Each file the script cannot run without comes in by a LOAD or a Must_Include, and a source that may arrive empty has its rows counted, with a stop on purpose when the count is 0 (section 7).
- Dates, keys and the first load into each field follow `references/values-and-dates.md`.

## Sources

These Qlik pages, under https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/ , each showed "Last updated: 2026-11-06" when read on November 9, 2026. A name given without a folder is in the folder of the name before it: Scripting/script-statements-keywords.htm, Scripting/ScriptRegularStatements/script-regular-statements.htm, Scripting/ScriptControlStatements/script-control-statements.htm, Scripting/load-data-from-previously-loaded-table.htm, Scripting/ScriptRegularStatements/Load.htm, SQL.htm, Set.htm, Let.htm, Trace.htm, Store.htm, drop-table.htm, Scripting/dollar-sign-expansions.htm, Scripting/dollar-sign-expansion-using-parameters.htm, Scripting/ScriptPrefixes/Merge.htm, First.htm, Join.htm, concatenate.htm, Scripting/InterRecordFunctions/Exists.htm, Peek.htm, Previous.htm, Scripting/CounterFunctions/RowNo.htm, Scripting/ConditionalFunctions/alt.htm, Scripting/ErrorVariables/ErrorMode.htm, ScriptError.htm, Scripting/SystemVariables/Include.htm, Scripting/ScriptControlStatements/Exit.htm, exit%20error.htm, exit%20script.htm, Scripting/TableFunctions/table-functions.htm, NoOfRows.htm, Scripting/FileFunctions/FileSize.htm, Scripting/SystemFunctions/system-functions.htm, Scripting/functions-in-scripts-chart-expressions.htm, Scripting/DateAndTimeFunctions/date-time-functions.htm, Scripting/AggregationFunctions/aggregation-functions.htm, Scripting/use-quotes-in-script.htm, Scripting/ConditionalFunctions/match.htm, coalesce.htm, Scripting/AggregationFunctions/only.htm, Scripting/StringAggregationFunctions/MaxString.htm, Refresh/refresh-work-with-tasks.htm, Scripting/Operators/NumericOperators.htm, and ChartFunctions/GeneralNumericFunctions/div.htm, the page that the old Div address under Scripting now redirects to. The check of section 6 for a Divide() or Division() function read 40 of Qlik's function list and function category pages on October 31, 2026, when the Script and chart functions page, the Div page and the Numeric operators page showed "Last updated: 10/30/2026".
