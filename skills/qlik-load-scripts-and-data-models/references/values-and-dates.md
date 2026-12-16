# Values and dates

Read this when you need to predict what a mix of loads into one field will show, when a date will not read or a key will not link, when you are choosing how to build a key from a date, a time or a code, when you fill values that can be NULL or blank, or when you use a month, week, quarter, age or time zone function. It holds the main mixes tested, each with its display and its memory.

Everything here was tested in Qlik Cloud on made-up data, through the reloads service, under a script header with DateFormat M/D/YYYY and the default ErrorMode, unless a line says otherwise. A result is a fact for the shape tested. For a shape no line names, predict from the nearest one, say why, and give the small test that would settle it (`references/script-statements.md` section 12 says how). Displays were read after the reload with a chart expression, not with a TRACE.

## 1. What the engine stores for a value

The engine makes one symbol table per field, with one row for each distinct value, and the data tables hold only bit-stuffed pointers into it. The symbol table is the list of a field's distinct values. A pointer has only as many bits as that table needs: four values take two bits, 100,000 take 17, and a million about twenty. So repeating a value costs only its pointer, and a one-field table of 100,000 distinct values took 212,505 bytes for its pointers, about 17 bits a row.

A name used in two tables is one field, which is why Exists() reads a field's values from every table, and why a field dropped from one of two tables keeps its memory until no table holds it.

Each entry holds a number, a text or both. The text is what users see in the finished app, and `&`, text searches and text keys use it. The number is what arithmetic and numeric sorts use. Numeric comparisons use it too (inferred). In one field, data items with the same number are one value and share the first text loaded: Qlik's data types page gives 1.0, 1 and 1.000 read in that order, which are one value showing 1.0. Two values with the same text and different numbers stay two values that look alike, and Count(DISTINCT) counts two. Concat(DISTINCT) merges equal texts, so it can list fewer entries than the field has values. During the reload a value can still hold a text the finished app will not show, which section 2 explains.

What an entry costs, read with `byte_size` from the app's metadata:

| Value | Bytes |
|---|---|
| A plain number with no stored text, in a field with gaps or out of order | 8 |
| A plain number in a field that also stores texts | 9 |
| Whole numbers loaded in an unbroken ascending run, repeats in order included, with or without a format | 0 for the field. The likely reason, not shown, is that the engine works out each value from its place, which Qlik's design blog says of AutoNumber() values |
| The same run in descending order, or with one value missing | 8 per value: one gap costs the whole run |
| A text | its length plus 6 |
| A number with its text, the number whole | 4 plus the text's length plus 6, so 20 for a date with a 10-character text |
| A number with its text, the number with a fraction | 8 plus the text's length plus 6 |
| A Hash128() value | 28 |
| An AutoNumber() result, or text converted by the AutoNumber statement | 0 |

In a field that has a format, Date(), Num() and Timestamp() add no bytes to a value beyond what the same number takes without them. In such a field, numbers that did not form an unbroken run took 8 bytes a value whether or not one of those functions was written around them, because the value stores no text and is shown through the field's format. On a number, Date() with a format code changes only the text it gives the value, never the number. That was tested on whole days with the codes 'MMM', 'MMM D, YYYY' and 'YYYY-MM', and for a number with a fraction it rests on Qlik's Date page. So Num(Date(d, 'MM')) is still the date's full serial number, not the month number. In a field with a format, Date() adds no bytes only while the field holds no text-only values, and the same is predicted for Num() and Timestamp(). In fields that also held text-only values, which came from Text() or from later text that the field's format could not read, each Date() value took 20 bytes for a date with a 10-character text, while a plain number took 9. Six text-only rows among 1,000 dates were enough to make each Date() value take those 20 bytes. In a field with no format of its own, a Date() value stores its own text like any other value (section 2).

Values that arrive as text and are read as numbers keep that text when they are the field's first values. That was tested for Date#(), Num#(), Timestamp#(), digits read from a CSV file, an inline table and a literal. They also keep it when they arrive later, into a field with no format of its own. That was tested after a first load from a text file, where values from a later text file and from a later Date#() kept their text, and after a Date#() first load, where Date#() values brought in from another table by a RESIDENT or a QVD load kept theirs. After the other first loads that section 2 lists as leaving a field with no format of its own, among them Num#(), Timestamp#(), duals, string operations such as Left(), and some forms of If(), Alt() and ApplyMap(), it is a prediction. After several of those, a later load of Date() values into the same field was run, and each value stored its own text, which fits the prediction. A seven-digit number read from text, with no Date(), Num(), Timestamp() or Floor() around the reading, took 17 bytes a value even when the numbers came in an unbroken ascending run, which costs nothing for plain numbers (section 1), and it still took 17 bytes after the field was stored to a QVD file and loaded back unchanged. Wrapping the reading in Date(), Num(), Timestamp() or Floor() in the same load drops the text: 100,000 dates read from text took 2,000,000 bytes, and 800,000 once wrapped, 60 percent less. Plain Num() with no format code drops it too: digits from a CSV file took 8 bytes a value under it, with no text. So wrap the reading in one of those functions unless the original text matters, and leave it unwrapped, which keeps the text, only when it does.

A QVD file holds a text for each formatted value, so a formatted date takes more room in the file than a bare number (16 bytes a symbol against 5). Loaded back into a new field with no change, the field took 8 bytes a value in memory again and showed as before.

## 2. What the first load does to a field

A later QVD load can still change a field that has no format of its own. When the file's field had a format and the load had no WHERE and no added field, the field took the file's format, and every earlier value in it that had a number lost its own text, in another table under the same field name too, while words kept theirs. Inline codes 007 and 012 then showed as 7 and 12, a Dual()'s name was gone, and dates read from YYYY-MM-DD text showed in the file's DD/MM/YYYY. A WHERE, even a one-field Exists(), an added field, or a RESIDENT load did not do it, and why it happens is not known.

A field has at most one number format. A QVD file's header holds it for each field as a type and a format string: DATE, TIMESTAMP, MONEY, INTERVAL, REAL or INTEGER with a format string for a field that has a format, ASCII for a field of Text() values, and UNKNOWN for a field with no format of its own. To read it, store the table and load the file back with `(XmlSimple, Table is [QvdTableHeader/Fields/QvdFieldHeader])`, which gives each field's `NumberFormat/Type` and `NumberFormat/Fmt`. That the engine holds the same format in memory is inferred, but in every test the header matched what the app showed, the takeovers below included, and Qlik's number interpretation page speaks of "the original number format of the field".

The first load into a field decides what every later value may keep, whether the later loads add rows to its table or load the same field name in another table, with the exceptions below. What each kind of first load gives the field:

- A first load gives the field **a format** when its values come from a format function as the outermost function: Date(), Timestamp(), MakeDate(), MonthStart(), or Num() with a format code. As a first load, Date() with no format code gives the field the app's DateFormat. As first loads, Money() and Interval() gave the header types MONEY and INTERVAL, and a later load of Date() values into each field showed in the money format in the Money() field and in the interval format in the Interval() field.
- A first load gives the field **a plain number format**, REAL, when its values are computed by arithmetic, such as a constant plus RecNo() or a date read from a CSV file plus 0, or come from Num() with no format code or from Date() plus 0. As a first load, arithmetic on two fields read from a CSV file made later values show plain in the same way, but its header was not read, so it is inferred that such a load gives REAL. As first loads, Floor() and Year() gave INTEGER, also a plain number format, and after Year() a later Date() showed as a plain number. After a Floor() first load, later digits from a text file became numbers, and no later Date() was run into that field, so how one would show there is not known.
- A first load leaves the field with **no format of its own**, UNKNOWN, when its values are read from text (Date#(), Num#(), Timestamp#(), a text file's numbers, dates or words, an inline table, a literal), are duals (Dual(), Month(), MonthName()), or come from string operations such as `x & ''` or Left().
- A first load of Text() gives the field **text only**, ASCII.

Two thousand values, 1,000 from each load, whole numbers three apart. Bytes are for the field, and "shows" is what a later value looks like.

| First load | Later load | Bytes | Later value shows | Header type |
|---|---|---|---|---|
| Date(x, 'YYYY-MM-DD') | Date(y, 'DD/MM/YYYY') | 16,000 | YYYY-MM-DD, the first load's | DATE |
| Date(x, 'YYYY-MM-DD') | Date#(DD/MM/YYYY text) | 16,000 | YYYY-MM-DD: its read text is not shown | DATE |
| Date(x, 'YYYY-MM-DD') | Dual(DD/MM/YYYY text, y) | 16,000 | YYYY-MM-DD: its text is not shown | DATE |
| Date(x, 'YYYY-MM-DD') | Text() | 36,000 | its own text | DATE |
| Num(x, '#,##0.00') | Date(y, 'YYYY-MM-DD') | 16,000 | 50,003.00, the first load's | REAL, `#,##0.00` |
| Computed | Date(y, 'DD/MM/YYYY') | 16,000 | a plain number | REAL |
| Computed | Date#(DD/MM/YYYY text) | 16,000 | a plain number: its read text is not shown | REAL |
| Computed | Dual(DD/MM/YYYY text, y) | 16,000 | a plain number: its text is not shown | REAL |
| Date#(text) | Date(y, 'DD/MM/YYYY') | 40,000 | DD/MM/YYYY, stored as its own text | UNKNOWN |
| Date#(text) | Computed | 29,000 | a plain number | UNKNOWN |
| Dual(text, x) | Date(y, 'DD/MM/YYYY') | 40,000 | DD/MM/YYYY, stored as its own text | UNKNOWN |
| Text() | Date(y, 'DD/MM/YYYY') | 36,000 | a plain number | ASCII |

The same rule held in older tests. After a Timestamp() first load, plain numbers and later Date() values showed as timestamps, and after a `#,##0.00` Num() first load a percent value showed as 0.50 with no percent sign. After a first load read from a literal, an inline table or a CSV file, later Num() and Date() values showed their own formats, so the field shows mixed formats. After a first load computed in the load, by a constant plus RecNo() or by arithmetic on two fields from a CSV file, later values showed plain. A CSV column of numbers that were computed before they were stored counts as read from text. The rule also held across two tables that load the same field name with no concatenation, and words read from a text file, an inline table or a literal acted as any value read from text, so a later Date() showed its own format.

A database column with a defined type, loaded through ODBC, arrives with its format, by Qlik's number interpretation page, so it should act like a format function's first load and store no text. There is no database in the test space, so that is a prediction, and that other database connectors do the same is part of it. ODBC data of a general format is interpreted like a text file, by the same page, so it should act like a first load read from text and leave the field with no format of its own, which is also a prediction. Other formats and sources are untested, so predict from the nearest row, and to confirm, load the variant into a scratch field and read `Concat(DISTINCT F, '|', F)` after the reload, or its header as above.

**The form of the first load's expression counts, not only the values it returns.** Each first load in the table below ran on one thousand values, called x, that were made up as whole numbers three apart. The tests wrote a condition that holds on every row as `RecNo() > 0`, and a literal true in its place was not tried:

| First load | Bytes | Header | What happened |
|---|---|---|---|
| `If(RecNo() > 0, Date(x, 'YYYY-MM-DD'))`, no else | 8,000 | DATE | the format kept |
| `If(RecNo() > 0, Date(x, 'YYYY-MM-DD'), Date(x, 'YYYY-MM-DD'))` | 8,000 | DATE | the format kept |
| `If(RecNo() > 0, Num(x, '#,##0.00'))` | 8,000 | REAL, `#,##0.00` | the format kept |
| `Date(If(<first row>, Null(), x), 'YYYY-MM-DD')`, then a later DD/MM/YYYY load | 15,992 for 1,999 values | DATE | the format kept, and the later values showed in it |
| `If(RecNo() > 0, Date(x, 'YYYY-MM-DD'), 0)`, the 0 never taken | 20,000 | UNKNOWN | no format |
| `If(<first row>, Null(), Date(x, 'YYYY-MM-DD'))` | 19,980 for 999 values | UNKNOWN | no format |
| `Alt(Date(x, 'YYYY-MM-DD'), 0)` | 20,000 | UNKNOWN | no format |
| ApplyMap() returning a Date() | 20,000 | UNKNOWN | no format |
| `If(<first row>, Date(x, 'YYYY-MM-DD'), Date(x, 'DD/MM/YYYY'))` | 20,000 | UNKNOWN | each row showed its own format |
| `If(<first row>, x, Date(x, 'YYYY-MM-DD'))` | 19,989 | UNKNOWN | the first row plain, the others YYYY-MM-DD |
| `If(<first row>, Date(x, 'YYYY-MM-DD'), x)` | 9,011 | UNKNOWN | the first row YYYY-MM-DD, the others plain |
| `If(RecNo() > 0, x, 0)`, a computed number with a 0 in the else, then a later DD/MM/YYYY load | 8,000 for the first load alone, 29,000 for 2,000 values with the later load | UNKNOWN | the later load's values showed in DD/MM/YYYY, their own format |
| `If(<first row>, Null(), x)`, a computed number, then a later DD/MM/YYYY load | 15,992 for 1,999 values | REAL | the plain number format kept, and the later values showed in it |

So put the format function outermost, as `Date(If(...))`. Why a Null() branch changes a Date() and not a computed number is not shown. Date() around Alt() or ApplyMap() was not run, so give `Date(Alt(...))` as a prediction, and check the field's header after the reload.

**A later text file or inline row is read only through the field's format.** After a first load that gave the field a format, later text written in that format became numbers. Text written any other way stayed text only, with no number and no error. Each such text cost its length plus 6, and once the field held them, its formatted dates took 20 bytes each (section 1):

| First load | Later load | Bytes, 2,000 values | NumericCount, TextCount | The later values |
|---|---|---|---|---|
| Date(x, 'YYYY-MM-DD') | text file YYYY-MM-DD | 16,000 | 2000, 0 | numbers, no text |
| Date(x, 'DD/MM/YYYY') | text file DD/MM/YYYY | 16,000 | 2000, 0 | numbers, no text |
| Computed, or Floor() | text file digits | 16,000 | 2000, 0 | numbers, no text |
| Num(x, '#,##0.00') | text file 50,003.00, or digits | 16,000 | 2000, 0 | numbers, no text |
| Date(x, 'YYYY-MM-DD') | text file digits | 31,000 | 1000, 1000 | text only |
| Date(x, 'DD/MM/YYYY') | text file YYYY-MM-DD | 36,000 | 1000, 1000 | text only |
| Computed | text file YYYY-MM-DD | 25,000 | 1000, 1000 | text only |
| Date(x, 'YYYY-MM-DD') | text file M/D/YYYY, the app's DateFormat | 34,962 | 1000, 1000 | text only, showing 11/24/2036 |
| Date(x, 'YYYY-MM-DD') | six inline M/D/YYYY rows | 20,093 for 1,006 values | 1000, 6 | text only |
| Date(x, 'YYYY-MM-DD') | Left() of DD/MM/YYYY text | 36,000 | 1000, 1000 | text only |

In one field across two tables, with the same days in both, an ISO Date() first and a text file's M/D/YYYY second gave 2,000 values, and nothing linked (34,957 bytes). The other order gave 1,000 values, one per day (18,957). Date#() with the text's own pattern on the second side, `Date#(UsText, 'M/D/YYYY')`, gave 1,000 values at 8,000 bytes, which is the fix. Into a field first loaded with an ISO Date(), a later string literal became a number whether it was written in the field's YYYY-MM-DD or in the app's DateFormat, M/D/YYYY, and so did a numeric literal, Num#() of digits, and Date#() of M/D/YYYY text read with its own pattern. In a field with no format of its own, later text files kept their own text and became numbers: YYYY-MM-DD then M/D/YYYY took 38,962 bytes and showed both forms.

**A later QVD load can take over a field with no format of its own.** When the file's field had a format and the load had no WHERE and no added field, the field took the file's format, and every earlier value that had a number lost its own text in the finished app, in another table too:

| First load | Later QVD load, no WHERE | Bytes | Header after | The first load's values show |
|---|---|---|---|---|
| Date#(YYYY-MM-DD text) | Date(y, 'DD/MM/YYYY') | 16,000 | DATE DD/MM/YYYY | 12/12/2025, not 2025-12-12 |
| Date#(YYYY-MM-DD text) | computed | 16,000 | REAL | 46003 |
| Dual(name, x) | Date(y, 'DD/MM/YYYY') | 16,000 | DATE DD/MM/YYYY | 12/12/2025, the name gone |
| Dual(name, x) | computed | 16,000 | REAL | 46003, the name gone |
| text file digits | Date(y, 'DD/MM/YYYY') | 16,000 | DATE DD/MM/YYYY | 12/12/2025 |
| Month() | computed | 8,096 | REAL | 12, the month name gone |
| Date#(DD/MM/YYYY text) | Date(x, 'YYYY-MM-DD'), the same numbers | 8,000 for 1,000 values | DATE YYYY-MM-DD | 2025-12-12, not the first text |
| Date#(YYYY-MM-DD text), one table | Date(y, 'DD/MM/YYYY'), another table, same field name | 16,000 | DATE DD/MM/YYYY | 12/12/2025 |
| inline 007, 012, 2025, one table | plain 7, 12, 2025, another table | 24 | REAL | 7, 12, 2025: the zeros are gone |
| Date#(YYYY-MM-DD text) and a second field | two renamed fields, concatenated | 16,000 | DATE DD/MM/YYYY | 12/12/2025 |

It did not happen with a WHERE (40,000 bytes), a one-field Exists() (40,000), NOT Exists() (29,000), an added field (40,000) or a RESIDENT load (40,000 and 29,000). It did not happen when the first values came from Text(), and a QVD of a field that itself had no format changed nothing. Words from a text file stayed words, while the numbers took the file's format. Why any of this happens is not shown.

**What the script sees during the reload.** A value keeps the text it arrived with until the reload ends, even where the finished app shows it through the field's format. So in a later load of the same reload, `&` on the field's values, as in `x & ''`, writes each value's arrival text, in a RESIDENT load and in a QVD load, and Text() on the field's values writes that text too in a RESIDENT load. Text() in a later QVD load was not run, so it is a prediction that Text() writes the same there. The table gives what the script wrote beside what the app shows:

| Field | The app shows a later value as | The script writes |
|---|---|---|
| Date(x, 'YYYY-MM-DD') first, later Date(y, 'DD/MM/YYYY') | 2036-11-24 | 24/11/2036 |
| computed first, later Date(y, 'DD/MM/YYYY') | 50003 | 24/11/2036 |
| Date(x, 'YYYY-MM-DD') first, later Date#(DD/MM/YYYY text) | 2036-11-24 | 24/11/2036 |
| a format first, later Dual() | 2036-11-24 or 50003 | 24/11/2036 |
| Num(x, '#,##0.00') first, later Date(y, 'YYYY-MM-DD') | 50,003.00 | 2036-11-24 |
| Date#() first, then a plain QVD load that took it over | its first value as 12/12/2025 | 2025-12-12 |
| Dual(name, x) first, then a plain QVD load that took it over | its first value as 12/12/2025 | the name |

A chart's `&` on such a field wrote what the app shows. When the script loads the text that `&` writes into a field, the engine reads that text again as a date or a number where it can, as it does with text from a file. In one test, a field built with `&` from such a field held 395 numbers and 605 texts for its later values, and the text 07/02/2045, written day first for February 7, 2045, was read month first, under the app's DateFormat M/D/YYYY, as July 2, 2045. A STORE writes the arrival text into the file too. That the arrival text is gone from memory once the reload ends is inferred from the byte sizes after it. A TRACE of Peek() during the reload fits this: in a test it printed date text for a value the finished app showed as a bare number. For key texts built with `&` in eight other cases, what the TRACE printed during the reload did agree with what an evaluation in the app showed after it. So check what users will see in the app after the reload, and build keys from the number, which carries no text.

**A RESIDENT or QVD load that is the first load into a field name brings the field over as it was in its source.** The new field kept its source's format and size in each shape tried: renamed, filtered to only the values that the source's later loads had brought, sorted in the opposite order, and followed by a generated load into the same field. So after a trip through a QVD, a field whose first load came from a literal still let later values keep their own formats, and a field whose first load was computed still made later values show as plain numbers. Loaded into a field that already holds values, such a load is one more later load. A RESIDENT load into a field first loaded with Date#(), which had no format of its own, brought the source's arrival texts: a value that the source field showed as 53000 showed as 07/02/2045 in this field (49,000 bytes). The same values loaded from a QVD file with no WHERE took the field over instead (24,000 bytes), and the field's first value then showed as 40003, not as its own text 2009-07-09.

**A field mixing text-only values with numbers** holds two kinds of value that can look alike. It comes from Text() values and numbers in one field, in either order, and from later text that the field's format could not read. In the mixes tested it took from 1.1 to 2.5 times the memory of the same values as plain numbers. With plain numbers it took 1.1 times for six texts among 1,006 values, and 1.56 times for 1,000 texts among 2,000. With formatted dates it took 1.9 to 2.5 times, however few the texts, because each date then took 20 bytes (section 1). It went wrong in several ways with no error:

- A search typed as a number found nothing, real dates included, in either load order. That does not show the mix causes it: a control field of dates read with Date#() found its true count, but in another test a pure field of Date() values also found nothing for a bare number. Why is not shown.
- With the dates loaded first, a search typed in the date format found the dates only. With text first, a search typed in the app's date format found nothing.
- With text loaded first, a text search for a day's text matched only the text row, since the date showed as a number. With dates loaded first it matched both rows.
- An If() comparison and the expression search `{"=F>=n"}` found the true dates in both orders. Every numeric comparison and range search tried left the text values out.
- In a numeric sort the text values sat together as a block, never among the dates.

The fix that holds in every mix is to give the field a value with a number in every load, formatted alike: Date#() where the date arrives as text, then the same Date() format. Formatting only the first load fails when that load brings text, since Date() of a text-only value is NULL, and when a later text source is in another form, since the field's format will not read it. Numeric searches on pure date fields differ by how the field was made, so state no rule for one until it is tested in that field's shape. The field's tags do not explain any of this: fields built by arithmetic, Floor() or Num() of a date carried the same date tags as a field of Date() values.

So format the field in the load that creates it, and in every load that adds to it give each value a number in the same format, as the fix above does. Then check the field's values in the app after the reload.

## 3. When dates arrive as text

For data with no type information, such as a text file or database data with a general format, Qlik tries each reading in order until one matches: a number in the default format, a date in the default format, a timestamp, a time, then a date in yyyy-MM-dd, a timestamp in YYYY-MM-DD hh:mm[:ss[.fff]], a time in hh:mm[:ss[.fff]], money, numbers with either separator, and finally a text string, which never fails. That order is from Qlik's number interpretation page, and it holds for a first load and for a field with no format of its own. Into a field that already has a format, a later text file or inline row is read only through that format (section 2).

- Text in YYYY-MM-DD from an inline table or a string literal was read as a date under every DateFormat tested, and from a text file under DateFormat M/D/YYYY, the one header tried there.
- A day-first date with dots, such as 14.06.2026, from an inline table or a CSV file stayed text until DateFormat matched it. With the date left as text, Year() and other date functions gave NULL.
- Day-first dates with slashes are worse. Under DateFormat M/D/YYYY, 1,000 DD/MM/YYYY dates from a text file gave a silent mix: 395 were read as numbers, such as 03/12/2036 as March 12, and 605 stayed text. Only a day up to 12 can pass as a month, and that share of the days matches the 395. About 35 of them have the day equal to the month, so they read as the right date, and the rest as wrong dates (the reason and the 35 are worked out, not shown).
- A value held as text only, as Text() makes, has no number. Num(), Floor() and Date() each gave NULL, in ISO form too and under a matching DateFormat too. That a database column typed as text acts the same is a prediction, so check IsNum() on the field after the load.
- Date#() with a pattern matching the text's order and separators reads it every time. So does a pattern with single-letter day and month codes when there are no leading zeros. A `SET DateFormat` that matches, set before the load, also reads dates from an inline table or a CSV file, but not a value already held as text only.
- `Date(<text>, '<format>')` gives NULL, because Date() formats a number and does not read text. Use `Date(Date#(HarvestText, 'DD.MM.YYYY'))`.
- A pattern with the day and month swapped, as in `Date(Date#(HarvestText, 'MM.DD.YYYY'))` on day-first text, swapped them where the day could pass as a month and gave NULL elsewhere, with no error. A pattern that writes the month with lowercase `mm` gives a wrong date with no error, since `M` is the month and `m` the minutes.
- In a chart expression, `& ''`, Trim() or Upper() around a text-only value let the engine read it again: ISO text always, and other forms only when DateFormat matches. Text() forces its result to be text even where a numeric reading is possible, while a string made by a string operation is read again. Since this reads other forms only by luck of the DateFormat, it is no fix.

## 4. Keys from dates

`&` writes each value's text. On a date field that means the text Date#() read, the DateFormat text for a Date() value with no format code, the format's own text for one with a code, or plain digits for a bare number. So a key built from a date that shows two ways never links, while row counts stay right: across two date formats none of 30 rows associated, and across a date and a timestamp none. In plain words for a user: the two keys look alike but write the date differently, so they never match, and building both from the date's number makes them link whatever format each date shows in. In the script the text is each value's arrival text, which in a field whose loads disagreed is not what the app shows (section 2), so a key built there from the date itself can differ from what users see.

| Key part | Writes | Links |
|---|---|---|
| `Floor(d)` or `Num(Floor(d))` | plain digits, the same under every ThousandSep and DecimalSep tried | all 30 across two date formats, a date against a timestamp, and two timestamps built two ways |
| `Date(d, 'YYYY-MM-DD')` on both sides | the same text | all 30, the timestamp side included. Longer, about 5 more bytes per distinct key, and it breaks if either side's format changes |
| `Num(d)` with no Floor() | the fraction with the app's DecimalSep, at most 9 decimals | a date to a timestamp only at midnight (3 of 30), and only between apps that share a DecimalSep. Two timestamps under about 0.1 ms apart would get one key (inferred) |
| `Timestamp(d, 'YYYY-MM-DD hh:mm:ss')` on both sides | the same text, with no dependence on DecimalSep | all 30 on two timestamps built by arithmetic |
| `Num(d, '0')` | rounds, so a time after noon writes the next day | never use it to drop a time |
| The date field itself | its display text, or its arrival text in the script | nothing, across formats |

Num() is optional before Floor(), and with no format code it wrote no thousands separator under each of the three ThousandSep settings tried: a comma, a period and a space. Floor() drops the time of day, so leave it out when the key must tell times apart, and use the Timestamp() form above instead. In a key built from several parts, the separator between them, such as '|' in `HiveID & '|' & Floor(InspectedOn)`, keeps the parts apart: without it, ID 101 on day 12 and ID 1011 on day 2 both write 10112 (worked out, not run).

A key that is the date alone can stay a number with no text at all, `Floor(InspectedOn) AS InspectedDay`, at 8 bytes a value, or nothing on a consecutive run.

Text keys cost their length plus 6 bytes per distinct key: 15 bytes for a 9-character key from the day number against 20 for a 14-character key with a written date, over 100,000 distinct keys.

## 5. Keys from codes

As numbers, '007' and '7' are one value showing the first text loaded: codes read inline as 007, 7, 12 and 012 gave two values, showing 007 and 12. With Text() they stayed four. A text value never matches a number value (tested with literals, Num#(), Text() and inline values).

`Right('000' & Code, 3)` is stored as a number with its text, unless the field already holds text values. That was tested with Text() codes loaded first, and that other text values already in the field do the same is inferred. With text codes loaded first, later Right() results were stored as text and linked to them. With the Right() codes first, they stayed numbers and did not link to later Text() codes. Text() values stay text in either order, so put Text() on every side of a link built from codes. With Text() on both sides, the link was tested only with codes from an inline table loaded first and the Right() codes second. That it links the same in the other order is a prediction from the Text() values staying text, not a test. Where '007' and '7' really are one code, give every side its number with Num#() instead (inferred).

Codes left as they were read can also lose their text to a later QVD load. Inline codes 007, 012 and 2025 in one table, then a QVD of the plain numbers 7, 12 and 2025 loaded with no WHERE into the same field name in another table, showed as 7, 12 and 2025 across the whole field (section 2). A field first loaded with Text() kept its texts through the same kind of load.

IsNum(), NumericCount() and TextCount() tell a value that has a number from a text-only one, and in a test they agreed on every row. None of them shows whether a number also carries a stored text. Two fields of 2,000 values, every one with a number and none text-only, had the same counts, yet the field whose numbers also stored a text took 40,000 bytes, and the field of plain numbers took 16,000. In the tests, stored text showed in the field's memory, read as `byte_size` from the app's metadata (section 1).

## 6. NULL

NULL has no entry in a field's list of values, so a row holding it has no value to link or select, except under NullAsValue. A key that is NULL as a whole links to nothing.

`&` treats NULL as nothing, so `HiveID & '|' & Floor(InspectedOn)` on a row with no date still gives a key: the hive ID and the separator. A composite key with a missing part therefore still forms. In a test, rows missing the same part linked to each other, and to the other table's rows with that key, just as a stand-in value does. A text-only date gives such a NULL part: the key was the ID and the separator alone for every row of that ID. So check a key's parts for NULL first and decide whether those rows should link.

When missing keys were left NULL under NullAsValue, which turns NULL into a value, or were filled with a stand-in such as 'None given', they all became one value, so every row whose key was missing in one table linked to every row whose key was missing in the other. In the test, two rows with no key in one table each linked to both rows with no key in the other. A row in each table whose key held a value with no partner in the other still linked to nothing, so those two rows stayed apart. A LEFT JOIN of the two tables on the stand-in key multiplied rows, and the 4 rows of the first table became 6. A join under NullAsValue was not run, so predict the same there. True NULL keys linked nothing. So fill missing keys only when the rows with no key in one table should link to the rows with no key in the other.

NullAsValue converted a NULL set by an expression and a field missing from a concatenated load, but not a field an unmatched LEFT JOIN left empty. To fill those gaps, use a resident load after the join with `If(IsNull(Field), 'None given', Field)`, or ApplyMap() with a default instead of the join.

Text files cannot hold NULL, by Qlik's NULL page, so under the default settings a blank CSV cell is an empty text: IsNull() is false, Len() is 0, and Count() counts it. Fill a blank cell in the LOAD that reads the file with `Coalesce(EmptyIsNull(Field), 'None given')`: EmptyIsNull() turns the empty text into NULL, which Coalesce() then replaces, while `Coalesce(Field, 'None given')` alone returns the empty text, since it is not NULL.

**Comparisons with NULL.** In a LOAD, a WHERE, LET or a chart measure outside an aggregation, a comparison with NULL gives these results, where true is -1 and false is 0. An operator gives the same result with NULL on either side of it, and Match() does not:

| Comparison | Result |
|---|---|
| A value `=` NULL | 0, false |
| A value `<>` NULL | -1, true |
| A value `<`, `>`, `<=` or `>=` NULL | NULL |
| `Not(` a value `=` NULL `)` | -1, true |
| NULL against NULL, with any of these operators or with Not() | NULL |
| `Match(` a value `,` NULL `)` | 0 |
| `Match(` NULL `,` a value `)`, and MixMatch() or WildMatch() with NULL on either side | NULL |

Qlik's NULL value handling page says that `<`, `<=`, `>=` and `>` against NULL return false, and the engine returned NULL. A WHERE keeps a row only when its condition is neither 0 nor NULL, so the two act alike there and in If(), and IsNull() tells them apart. So `WHERE Treatment <> 'Oxalic'` keeps the rows that have no treatment, while `WHERE Treatment < 'M'` drops them. Inside `Sum(If())` in a chart, a not-equal with NULL on one side counts the row as true, and a condition that is NULL goes to the else branch.

An empty text is a value, not NULL: `IsNull('')` is 0 and `Len('')` is 0, any other text compares greater than it, and compared with NULL it acts as any other value does. `WHERE Len(Treatment) = 0` keeps both the rows with NULL and the rows with an empty text, and `WHERE IsNull(Treatment)` keeps only the rows with NULL.

`=` and `<>` between two texts are case sensitive, in a LOAD, a WHERE, LET and a chart, so `'Oxalic' = 'OXALIC'` is false. `<` and `>` compare two texts at the first letter where they differ, and there a capital letter counts as less than the same letter written small, for the plain letters tested. Match() is case sensitive, while MixMatch() and WildMatch() ignore case. A trailing space counts too: `'Oxalic' = 'Oxalic '` is false, and Match(), MixMatch() and WildMatch() find no match.

## 7. Date and time functions

ReloadTime() returns when the last reload finished, in universal time. In a chart after a reload it gave the time that reload finished, with nothing added to the script for it. In the script it gave the time the reload before this one finished. So to record when this reload started, use LET at the top of the script to store Now() in a variable. Now() gives that time to the whole second. What ReloadTime() gives in the script when the reload before this one failed was not tested. `references/values-and-dates.md` section 7 holds the time zone forms.

**Months and periods.** Month() returns a dual, a month name from the MonthNames variable over a number from 1 to 12, so it sorts by calendar and has twelve values. Date(d, 'MMM') looks the same and keeps a value per day: 365 values over a year against 12. To group by a period, change the number, not only the format. MonthName(d) shows the month and year over a number for the first moment of the month, and `Date(MonthStart(d), 'YYYY-MM')` does the same in a format you choose. For a quarter use Quarter(d) or `Ceil(Month(d) / 3)` for the number, `'Q' & Ceil(Month(d) / 3)` for a label, or QuarterName(d) for a dual such as Oct-Dec 2026. Quarter() takes the month a fiscal year starts as a second argument, from 2 to 12 by its Qlik page, so `Quarter(d, 3)` makes March to May quarter 1 and December to February quarter 4. The counts of 12 and 365 values were tested, and so were the numbers of MonthName() and MonthStart(): for a date in mid-January, each gave the number of January 1. The label `'Q' & Ceil(Month(d) / 3)` ran in a test calendar and gave Q1 to Q4. Over every day of one year, Quarter(d) gave a plain number from 1 to 4 and matched `Ceil(Month(d) / 3)` on every day, `Quarter(d, 3)` counted quarters as above, and QuarterName(d) gave four values from Jan-Mar to Oct-Dec, each over the number of its quarter's first day.

**Weeks.** ISO weeks are `Week(d, 0, 0, 4)` and `WeekYear(d, 0, 0, 4)`. The arguments are the first week day (0 is Monday), broken weeks (0 is unbroken) and the reference day (4 means January 4 is always in week 1). Without them both functions use the FirstWeekDay, BrokenWeeks and ReferenceDay variables, which follow the regional settings the app was created with. WeekYear() can differ from Year() at the turn of the year. Week() and WeekYear() were not run in a test, so all of this comes from their Qlik pages.

**Whole years.** Use `Age(EndDate, StartDate)`. `Floor((EndDate - StartDate) / 365.25)` came out a year short of Age() on 6,205 of the 14,610 anniversaries tested, for starts from 2020 to 2023 and gaps of 1 to 10 years, and agreed with Age() on the day before and the day after each one, so its errors fall on anniversaries, not on the days next to them.

**The last reload.** ReloadTime() is when the last data load finished, in universal time, and it works in a chart with no script change. Read in the script, at its start or end, it is the previous reload's finish, and so is Now(0) at the start. Now(), the same as Now(1), is the time of the call, cut to the whole second, and it moves on as the script runs, so for this reload's start call it at the top and keep it in a variable. A failed reload in between was not tested. One way to show the last reload on a sheet is `=Timestamp(ConvertToLocalTime(ReloadTime(), 'Paris'), 'DD-MM-YYYY hh:mm')`, with the user's own city in place of Paris (expression not evaluated). A common practice is to keep stored times in universal time, convert only what is shown, and label the shown time with its zone.

**ConvertToLocalTime()** takes a place exactly as its page's table lists it, and then adjusts for daylight saving unless its third argument is true or is not a valid value, which the page says counts as true. It also takes 'GMT' or 'UTC', or a standard offset of either, from 'UTC-12:00' to 'UTC+14:00' and from 'GMT-12:00' to 'GMT+14:00', which make no daylight saving adjustment. The page allows only standard time offsets, so an arbitrary one such as 'GMT-04:27' is not valid. The daylight saving adjustment for a place was tested, and of the other forms only 'UTC' was run, so the third argument, 'GMT' and the offsets come from the function's page. The match is exact, case and a trailing space included. A name it rejects, a Windows zone name too, comes back as text with a question mark added, with no error. Time zone database names converted when each underscore was written as a space, so `Asia/Ho Chi Minh` worked and `Asia/Ho_Chi_Minh` did not. Names in lower case, and a region joined to another region's city, failed. When a name arrives from elsewhere, predict that it needs `Replace(x, '_', ' ')` and check one converted value.

## Limits

Each batch ran on one engine in one session, through the reloads service, with data made in the script. The display checks used small row counts, the first-load checks 1,000 values a load, and the memory checks 1,000 or 100,000 values. No sheet chart was read with its own number format, and no search was typed in a sheet.

## Sources

This file rests on these Qlik pages, under https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/ : Scripting/data-types.htm, Scripting/number-interpretation.htm, Scripting/null-value-handling.htm, Scripting/InterpretationFunctions/Text.htm (the Text() page, which the old Scripting/FormattingFunctions/Text.htm address now leads to), Scripting/FormattingFunctions/Num.htm, Scripting/FormattingFunctions/Date.htm, Scripting/InterRecordFunctions/Exists.htm, Scripting/DateAndTimeFunctions/month.htm, monthname.htm, monthstart.htm, quartername.htm, week.htm, weekyear.htm, age.htm, converttolocaltime.htm, now.htm, Scripting/SystemFunctions/system-functions.htm, Introduction/conventions-number-time-formats.htm. Every one showed "Last updated: 2026-11-06" when read on November 7, 2026, and the lines here that rest on one of these pages were checked against that reading. Scripting/DateAndTimeFunctions/quarter.htm, the Quarter() page, was read later, on December 8, 2026, when it showed "Last updated: 2026-12-08". It also rests on Qlik Support's article "How Is Data Stored In Qlik Sense And QlikView?" (May 2022) and the Qlik Design Blog post "Symbol Tables and Bit-Stuffed Pointers" (2012), which were not read again.
