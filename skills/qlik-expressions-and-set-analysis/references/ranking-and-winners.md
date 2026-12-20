# Functions with a rule of their own: the depth

Read this when a function's own rule decides the answer. That covers a ranking, a cut on a ranking such as a top five, and a top, bottom or latest value. It covers Min(), Max(), MinString(), MaxString() or Only() over text, dates, duals or several values. It also covers a fallback with Alt() or Coalesce(), a ratio whose divisor can be 0 and a less-than or greater-than comparison between two fields inside an aggregation. It follows the main file's part "Functions with a rule of their own", in the same order. It adds what each Rank() mode and fmt gave in the tests, what each form of a cut and of a FirstSortedValue() measure gave, and the ways to show, break or list a tie. It also says how far the tests behind these results went.

The examples use the main file's made-up cooperative, with eight hives this time. The table Harvests holds HarvestID, HiveID, HarvestedOn, HarvestMonth, Kilos, Grade and Flower, one row for each of twenty harvests from June 10 to August 26 of 2026, with HarvestedOn loaded by `Date(Date#(text, 'YYYY-MM-DD'), 'YYYY-MM-DD')` and HarvestMonth by Month() of the same date. Hives holds HiveID, ApiaryID, Frames, Supers and two box codes, one row for each hive, with H1 and H2 at apiary A1, H3 and H4 at A2, H5 and H6 at A3 and H7 and H8 at A4. HiveNotes holds HiveID, QueenMark and Target for H1 to H7 only, so H8 has neither, and the cell for H4's Target is blank. By hive, the kilos are H1 52, H2 47, H3 52, H4 40, H5 38, H6 40, H7 40 and H8 29, 338 in all, so H1 and H3 tie at the top and H4, H6 and H7 tie at ranks 4 to 6. The frames, from H1 to H8, are 12, 11, 10, 9, 8, 7, 6 and 6, so, ranked from the most frames, H7 and H8 tie at ranks 7 and 8, and the supers, in the same order, are 3, 2, 3, 2, 2, 0, 2 and 3. The largest single harvest is H2's 30 kilos on June 18. H3 and H1 both harvested on June 10, H3's record loaded first. H5's last two harvests fell on August 19, with 12 and 9 kilos, records 17 and 18, and H8's on August 26, with 10 kilos each, records 19 and 20. The script sets no NullInterpret. The test app had this shape. The tests did not open a sheet. Straight tables saved in the app were read through Qlik's engine with qlik-cli, with nothing selected, and expressions with no chart dimension were evaluated through the engine the way a KPI works them out. A fresh checker then made read-only tests on the same app, with nothing selected and under three selections, and the sections below say which results are its own. Earlier tests on other small made-up apps are named where they are used. The names are made up, so use the user's own.

## 1. Rank()

### What Qlik's Rank page gives

Qlik's Rank page gives the syntax `Rank([TOTAL] expr[, mode[, fmt]])` and the return type dual. Rank() compares each row's result with the results of the other rows in its column segment, the run of rows that share the values of every dimension but the last one in the sort order, as references/rows-and-totals.md section 2 says, and with one dimension, or with TOTAL, it ranks along the whole column. With no tie, the ranking is an integer from 1 to the number of rows in the segment, and the page's example gives rank 1 to the largest value. When several rows share a rank, mode sets the number and fmt sets the text:

- Mode 0, the default, compares the ranks that the tied rows would hold with the ranking's middle. When all of them lie before the middle, toward rank 1, every tied row gets the lowest rank in the tie. When all of them lie past the middle, every tied row gets the highest rank in the tie. When they span the middle, every tied row gets "the average of the top and bottom ranking in the entire column segment", in the Rank page's words, so the segment's first and last rank decide it, not the ranks the tie covers.
- Under mode 1 every tied row takes the tie's lowest rank, under mode 2 the average rank, under mode 3 the highest rank, and under mode 4 the first tied row takes the lowest rank and each following row one more.
- fmt 0, the default, shows the low value and the high value on every tied row, a range such as 4-6. fmt 1 shows the low value on every tied row. fmt 2 shows the low value on the first tied row and leaves the following rows blank.
- The order of the rows for mode 4 and for fmt 2 is the sort order of the chart's dimensions.

### What each mode and fmt gave on the tested ties

In the test table by HiveID, sorted as text ascending, with nothing selected, each Rank() column gave the values below. A cell such as `4-6 (4.5)` is a dual whose text is 4-6 and whose number is 4.5, and a cell with one value has that value as both its text and its number.

| HiveID | `Sum(Kilos)` | `Rank(Sum(Kilos))` | `Rank(Sum(Kilos), 1)` | `Rank(Sum(Kilos), 2)` | `Rank(Sum(Kilos), 3)` | `Rank(Sum(Kilos), 4)` | `Rank(Sum(Kilos), 1, 1)` | `Rank(Sum(Kilos), 1, 2)` | `Rank(Sum(Kilos), 4, 1)` |
|---|---|---|---|---|---|---|---|---|---|
| H1 | 52 | 1-2 (1) | 1-2 (1) | 1-2 (1.5) | 1-2 (2) | 1-2 (1) | 1 | 1 | 1 |
| H2 | 47 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| H3 | 52 | 1-2 (1) | 1-2 (1) | 1-2 (1.5) | 1-2 (2) | 1-2 (2) | 1 | no text (1) | 1 (2) |
| H4 | 40 | 4-6 (4.5) | 4-6 (4) | 4-6 (5) | 4-6 (6) | 4-6 (4) | 4 | 4 | 4 |
| H5 | 38 | 7 | 7 | 7 | 7 | 7 | 7 | 7 | 7 |
| H6 | 40 | 4-6 (4.5) | 4-6 (4) | 4-6 (5) | 4-6 (6) | 4-6 (5) | 4 | no text (4) | 4 (5) |
| H7 | 40 | 4-6 (4.5) | 4-6 (4) | 4-6 (5) | 4-6 (6) | 4-6 (6) | 4 | no text (4) | 4 (6) |
| H8 | 29 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | 8 |

So under the default mode the tie at the top, wholly on the side of rank 1, held 1, its lowest rank, and the tie across the middle of the eight ranks, which is 4.5, held 4.5, which is (1 + 8) / 2. The average of the tie's own ranks, 5, is what mode 2 gives. The range was written with no spaces. Under every mode the text kept the tie's range, and fmt alone changed it: fmt 1 showed the tie's low value, and fmt 2 left the text of the later tied rows blank while each kept its number. `Num(Rank(Sum(Kilos)))` showed the numbers, with 4.5 on H4, H6 and H7. None of the five modes gave a dense ranking, where the rank after a tie follows on with no gap, such as 1, 1, 2: every mode gave H2, the hive after the tie at the top, the rank 3, as the table shows. `Num(Rank(Sum(Kilos), 4))` showed each row's own position, 1, 3, 2, 4, 7, 5, 6 and 8 from H1 to H8, so Num() shows what mode 4's range text hides.

Three more tests showed a tie past the middle, a ranking from the smallest value, and the table sorted the other way. In the same test table, H7 and H8 tie at ranks 7 and 8 by their frames, wholly past the middle. `Rank(Sum(Frames))` showed the text 7-8 on both and held the number 8, the highest rank in the tie, and `Rank(Sum(Frames), 1)` held 7. `Rank(-Sum(Kilos))` ranked the smallest value first. It gave H8 the rank 1 and H5 the rank 2. It gave H4, H6 and H7 the text 3-5 with the number 4.5. It gave H2 the rank 6, and it gave H1 and H3 the text 7-8 with the number 8. With HiveID sorted as text descending, `Rank(Sum(Kilos), 4)` gave H3 1 and H1 2, and H7 4, H6 5 and H4 6, so the dimension's sort broke each tie, as the Rank page says.

### Seven rows: a tie that only reaches the middle

With an odd number of rows, the middle is a rank of its own, such as rank 4 of seven, and the fresh checker's tests found that a tie that only reaches that rank counts as lying on one side of the middle, not as spanning it. Under a selection of the seven hives whose kilos add up to more than 30, made by the search `=Sum(Kilos)>30` on HiveID, which left out H8, the test table by HiveID gave these results:

- `Rank(Sum(Kilos))` showed 1-2 on H1 and H3, holding 1, and 3 on H2. It showed 4-6 on H4, H6 and H7, holding 6, the highest rank in the tie, and 7 on H5. The tie at ranks 4 to 6 starts at the middle rank and took its highest rank, not (1 + 7) / 2, which is 4.
- `Rank(-Sum(Kilos))` showed 1 on H5. It showed 2-4 on H4, H6 and H7, holding 2, the lowest rank in the tie. It showed 5 on H2, and 6-7 on H1 and H3, holding 7. The tie at ranks 2 to 4 ends at the middle rank and took its lowest rank.
- The same numbers came from an Aggr() over HiveID under the same selection, so the cut `Sum(Aggr(If(Rank(Sum(Kilos)) <= 4, 1, 0), HiveID))` counted three hives.

Under a selection of grade B, seven hives had grade B harvests, with these grade B kilos: H5 26, H7 20, H2 17, H1 16, H3 16, H6 12 and H8 9. Under that selection, the fresh checker listed each hive's rank under the default mode with `Concat(Aggr(HiveID & '=' & Num(Rank(Sum(Kilos))), HiveID), ',')`, read with no dimension. H1 and H3, tied at ranks 4 and 5, each held the number 5, their highest rank, since their tie starts at the middle rank of seven. Under a selection of every hive but H2, made by the search `=Sum(Kilos)<>47` on HiveID, H4, H6 and H7 tie at ranks 3 to 5, with ranks on both sides of rank 4. Under the default mode, `Rank(Sum(Kilos))` gave each of them the number 4, which is (1 + 7) / 2, in the test table and in an Aggr() over HiveID, and `Rank(-Sum(Kilos))` gave them 4 again. So a tie whose ranks all lie at or before the middle rank takes its lowest rank, a tie whose ranks all lie at or past it takes its highest rank, and only a tie with ranks on both sides takes the average of the segment's first and last rank. The Rank page does not say what happens at a middle rank.

### Segments, the totals row and NULL

In a table by ApiaryID and HiveID, `Rank(Sum(Kilos))` under the default mode ranked the two hives of each apiary, 1 and 2, and `Rank(TOTAL Sum(Kilos))` ranked all eight hives as the table by hive did, with the same texts and numbers. No two hives of one apiary tie, so ties within a segment were not tested there, and the other modes and fmts were tested by one dimension only. In the totals row of every tested table, read with no totals function chosen, each Rank() column gave NULL, shown as a dash, so an If() that compares the rank there takes its else branch. A straight table's totals function can change what the totals row shows, as references/rows-and-totals.md section 6 says, and that was not tested with Rank(). In a straight table by HiveID, `Rank(Sum(Kilos) / Sum(Supers))`, under the default mode, gave NULL on H6, whose supers add up to 0, and ranked the seven other hives among themselves: H2 1, H4 and H7 the text 2-3 with the number 2, H5 4, H1 and H3 the text 5-6 with the number 6, and H8 7. Rank() did not stop the table from being sorted by a measure, in references/rows-and-totals.md section 3's test. A chart sorted numerically by a Rank() column, ascending or descending, ordered its rows by the rank's number, with the tied rows together, as Qlik's Dual page says a dual's number is used for sorting. Set to sort that column as text instead, a chart of twelve rows gave the same order, with ranks 10 to 12 after 9 rather than before 2, and why was not shown.

## 2. A cut on a rank

A comparison reads Rank()'s number, so a cut such as a top four keeps the rows whose number is 4 or less, whatever their text shows. In the test app with nothing selected, a cut that keeps the hives whose rank by Sum(Kilos) is 4 or less kept these hives under each mode:

| Mode | The tied hives' number | Hives kept | Tested as |
|---|---|---|---|
| 0, the default | 4.5 | 3: H1, H2 and H3 | a measure, a Sum() over an Aggr(), a Concat() over an Aggr() and a calculated dimension |
| 1 | 4 | 6: H1, H2, H3, H4, H6 and H7 | a measure, a Sum() over an Aggr() and a calculated dimension |
| 3 | 6 | 3: H1, H2 and H3 | a measure and a Sum() over an Aggr() |
| 4 | 4, 5 and 6 | 4: H1, H2, H3 and H4 | a measure, a Sum() over an Aggr() and a Concat() over an Aggr() |

The cut was written in four forms, each with `Rank(Sum(Kilos))` under the default mode, or with a mode as its second argument, such as `Rank(Sum(Kilos), 1)`:

- The first form was a measure in a straight table by HiveID, `If(Rank(Sum(Kilos)) <= 4, 'in', 'out')`.
- The second was a count with no dimension, `Sum(Aggr(If(Rank(Sum(Kilos)) <= 4, 1, 0), HiveID))`, where the Aggr() ranks the hives in a table of its own, as references/evaluation-order.md section 5 says of Aggr(), and Sum() adds up the hives that pass.
- The third was a list, `Concat(Aggr(If(Rank(Sum(Kilos)) <= 4, HiveID), HiveID), ',')`, which gave `H1,H2,H3` under the default mode and `H1,H2,H3,H4` under mode 4.
- The fourth was a calculated dimension, `=Aggr(If(Rank(Sum(Kilos)) <= 4, HiveID), HiveID)` with the dimension's null values left out, in a table with `Sum(Kilos)`, which gave three rows and 151 kilos under the default mode, and six rows and 271 kilos under mode 1. The hives that fail the cut get NULL from the If(), and with null values shown the same table had a fourth row with no hive, holding the other five hives' 187 kilos.

So before you write a cut, say how a tie at the cut counts. Under mode 1 a tie at the cut passes whole, so a top four can show more than four rows. Under mode 3 it drops out whole. Under mode 4 exactly four pass, and the order that breaks the tie decides which. Under mode 4, in the table by HiveID sorted as text ascending, the chart's sort broke the tie, so H4 passed as the first of the three tied hives in that sort. In the Aggr() forms, the Aggr()'s own order broke it, whatever the chart's sort. With no sort criteria on its dimension, that is the order in which the dimension's values were first loaded into the field, not their text order, the order of their first harvest records or how many records each has, as references/evaluation-order.md section 5 says of a chart function inside an Aggr(). Sort criteria on the Aggr()'s dimension set the order: (TEXT, ASCENDING), (TEXT, DESCENDING) and (LOAD_ORDER, DESCENDING) each broke the tie in their own order, while (LOAD_ORDER, ASCENDING), and (NUMERIC, ASCENDING) on a field that holds only text, broke it as no sort criteria did. (FREQUENCY, DESCENDING) put the value with the most records first, and the order among values with the same number of records was not shown. So give the Aggr()'s dimension sort criteria of its own when the order matters. These orders were seen in an Aggr() with one dimension, where three values tied on the ranked measure. The order under (FREQUENCY, DESCENDING) held with every value tied on the ranked measure.

Under the default mode, a tie with ranks on both sides of the middle takes the middle's rank, whichever ranks the tie covers, so a top four showed three rows here, since the middle, 4.5, lay just past the cut. Under the default mode with seven rows, a tie that starts at the middle rank takes its highest rank, as section 1 says, so under the selection that left out H8, where H4, H6 and H7 tie at ranks 4 to 6, the same top four kept three hives. When the middle lies inside the cut, a tie with ranks on both sides of it passes whole, even its rows that reach past the cut: under the selection that left out H2, the tie at ranks 3 to 5 held 4 under the default mode, and the top four kept five hives, in the test table and in the count over an Aggr(). Among eight rows, a tie at ranks 4 to 7 would hold 4.5 under the default mode by the same rule, so a top six would keep seven rows, which was not tested. To list the rows tied at a rank, compare the rank under mode 1 with it: `Concat(Aggr(If(Rank(Sum(Kilos), 1) = 1, HiveID), HiveID), ', ')` listed `H1, H3`, and the same Aggr() counted with Count() gave 2. A dimension limit in a chart's properties, which keeps a number of values by their measure, was not tested here.

## 3. FirstSortedValue()

### What Qlik's FirstSortedValue page gives

Qlik's FirstSortedValue page gives the syntax `FirstSortedValue([{SetExpression}] [DISTINCT] [TOTAL [<fld {,fld}>]] value, sort_weight [,rank])` and the return type dual. It finds the lowest value of sort_weight and returns the value of the value expression that goes with it, and a minus sign before sort_weight returns the value at the highest weight instead. A rank n larger than 1 gives the nth value in the sort. When the weight at the rank asked for belongs to more than one resulting value, it returns NULL. DISTINCT disregards duplicates that result from evaluating the arguments, and TOTAL works over every value the selection leaves possible rather than the row's, as for any aggregation. The page's own example returns NULL for a rank 3 whose weight, a unit price of 15, two customers share, and its scenario finds the top product in each category by the largest single sales record. Qlik's page for the FirstSortedValue script function gives the case of the same value: two identical values at a customer's largest order produce a null result, and DISTINCT lets a value be returned.

### The weight is worked out on each record

The weight is worked out on each record that the aggregation sees, so a value's total plays no part unless the weight is an Aggr() of it. With no dimension in the test app:

| Measure | Gave | Why |
|---|---|---|
| `FirstSortedValue(HiveID, -Kilos)` | H2 | the largest single harvest, 30 kilos |
| `FirstSortedValue(HiveID, -Kilos, 2)` | H6 | the second largest, 28 kilos |
| `FirstSortedValue(HiveID, -Aggr(Sum(Kilos), HiveID))` | NULL | H1 and H3 share the largest total, 52 |
| the same with rank 2 | NULL | the second row of the sort still holds 52 |
| the same with rank 3 | H2 | the third row holds 47 |
| `FirstSortedValue(HiveID, Aggr(Sum(Kilos), HiveID))` | H8 | the smallest total, 29 |
| `FirstSortedValue(HiveID, HarvestedOn)` | NULL | H3 and H1 share the first day |
| `FirstSortedValue(HiveID, Grade)` | NULL | its weight, Grade, is a text on every record |

So without DISTINCT the rank counts the rows of the sort, a tie's rows included, and NULL comes back for every rank that falls inside a tie. The fresh checker's `FirstSortedValue(HarvestID, -Kilos, 13)` gave 4, the record on the thirteenth row of the sort by kilos, where repeated weights each take a row. Under DISTINCT the rank counted distinct weights instead, in five of the checker's tests: `FirstSortedValue(DISTINCT HiveID, -Aggr(Sum(Kilos), HiveID), 2)` gave H2, the hive at 47, and with rank 3 it gave H4, one of the hives at 40, while `FirstSortedValue(DISTINCT HarvestID, -Kilos, 13)` gave 8, a record at 9 kilos, the thirteenth distinct weight. Max() and Min() with a rank count distinct values, as section 5 says.

A key field as the value can tie with itself. In the checker's tests, `FirstSortedValue(HiveID, -Frames)` gave NULL, although only H1 has the most frames, 12, and `FirstSortedValue(HiveID, Target)` gave NULL, although only H7 has the lowest target, 35. Frames sits in Hives, with one row for each hive, and Target in HiveNotes, with at most one row for each hive, while HiveID also links Harvests, which holds several rows for each hive. The explanation that fits is that the aggregation saw each hive's pair of ID and weight once on each of its harvest rows, a tie of the same value, as the part on ties below describes. `FirstSortedValue(DISTINCT HiveID, -Frames)` gave H1, and `FirstSortedValue(DISTINCT HiveID, Target)` and `FirstSortedValue(HiveID, Aggr(Only(Target), HiveID))` gave H7. In the same tests, `FirstSortedValue(ApiaryID, -Frames)` gave A1, the apiary of H1, and not NULL. ApiaryID sits in Apiaries and Hives and not in Harvests, so by the same explanation no harvest row repeats it, H1's pair does not tie with itself, and the result is A1. DISTINCT also hid a real tie of two hives: for the fewest frames, 6, which H7 and H8 share, `FirstSortedValue(HiveID, Frames)` gave NULL, `FirstSortedValue(DISTINCT HiveID, Frames)` gave H7 with no sign of the tie, and `FirstSortedValue(HiveID, Aggr(Only(Frames), HiveID))` kept the tie as NULL. So when the value is a key that links a table with several rows for each item, put the weight in an Aggr() over the item, which drops the repeated rows and still shows a real tie, and check the result against the item you expect.

A weight that is a text on every record gave NULL here, in one evaluation with no dimension. It gave each item NULL in an earlier test on other made-up data too, although on two of its three items one text came first in text order and stood on only one record, so a sort by text would have had one winner there. So use a number as the weight. A weight with no number on some rows left those rows out of the sort. `FirstSortedValue(HiveID, -Aggr(Sum(Kilos) / Sum(Supers), HiveID))` gave H2, whose 23.5 kilos per super are the highest, and the same without the minus sign gave H8, whose 29 / 3 are the lowest. H6 has 0 supers, so its row of the Aggr() holds NULL from the division by 0, and both sorts left that row out. In the checker's tests, `FirstSortedValue(DISTINCT HiveID, Target)` left out H8, a hive with no row in HiveNotes and so with a NULL target. In the same tests, `FirstSortedValue(QueenMark, Target)` gave White, H7's mark at the lowest target, and left out H4's empty text.

### Ties

In a straight table by HiveID, `FirstSortedValue(Kilos, -HarvestedOn)` is each hive's latest harvest. It gave H1 18, H2 17, H3 16, H4 25, H6 28 and H7 20, and NULL on H5, whose last two harvests share August 19 with 12 and 9 kilos, and on H8, whose last two share August 26 with 10 kilos each. So two records with the same value at the same weight are a tie too. The totals row gave NULL, since H8's two records share the latest day of all.

DISTINCT drops a record that repeats another's value and weight, so with DISTINCT, H8 gave 10, and the totals row 10. A tie of different values is not a duplicate, and under DISTINCT it gave one of the tied values, with no sign of the tie, in three of the writer's tests on this app:

- H5's latest harvest gave 12, record 17's, not 9, record 18's.
- `FirstSortedValue(DISTINCT HiveID, HarvestedOn)` gave H3, record 1's, not H1, record 2's, although H1 was loaded first into the field HiveID, from the Hives table.
- `FirstSortedValue(DISTINCT HiveID, -Aggr(Sum(Kilos), HiveID))` gave H3, not H1.

In each, the value returned belongs to the record loaded first. The fresh checker found the same in seven more tests on this app, each with a measure of another form. Among them, `FirstSortedValue(DISTINCT HiveID, Kilos)` gave H8, from record 8, over H5, from record 18, for the lowest single harvest, 9 kilos, although H8 comes after H5 in text order and in the field's load order. In another, `FirstSortedValue(DISTINCT Kilos, HarvestedOn)` gave 14. Records 1 and 2 tie on the first day, and record 1 holds 14 kilos while record 2 holds 18. So the value of the record loaded first won, and not the larger of the two values. One of these tests had a set expression in the measure, one ran under a selection of grade B, and four gave FirstSortedValue() its rank argument. In one earlier test on other made-up data, a FirstSortedValue() measure with DISTINCT also returned one of two tied values. That value came from the record loaded first there, and it was also the first of the two in text order. That the record loaded first decides which of the tied values DISTINCT returns is the explanation that fits these eleven tests, the ten on this app and the earlier one on other data. It is not a rule that any of Qlik's pages gives. The FirstSortedValue page's sentence that a shared weight returns NULL does not hold under DISTINCT. So use DISTINCT only when the tie to expect is one between records that hold the same value, and only when it would do no harm if DISTINCT hid a tie between different values.

### The latest value of each item, and logs

A log with several readings for an item, such as harvests by day, is often added up wrongly when each reading is counted rather than each item's latest. `FirstSortedValue(Kilos, -HarvestedOn)` inside an Aggr() over the item takes each item's latest reading first. Its NULL on a tie then drops out of the aggregation around it, with no sign: `Avg(Aggr(FirstSortedValue(Kilos, -HarvestedOn), HiveID))` gave 20.67, the average of the six hives whose latest harvest is not tied, (18 + 17 + 16 + 25 + 28 + 20) / 6, and `Count()` of the same Aggr() gave 6 of the eight hives. So when the data may hold repeated times, count the items beside the result, or break the tie as section 4 says.

## 4. Showing, breaking or listing a tie

Agree with the user what a tie should show, and then pick one of these:

- Show it plainly with a label. In a straight table by HiveID with a totals row, `If(Count(Kilos) > 0 and IsNull(FirstSortedValue(Kilos, -HarvestedOn)), 'Tied', FirstSortedValue(Kilos, -HarvestedOn))` showed Tied on H5 and H8 and in the totals row, and on each other hive the kilos of its latest harvest. The Count() is there so that an item with no records at all does not show Tied, since FirstSortedValue() also gave NULL over no records, in the fresh checker's test of a month with no harvest.
- Break it with a second key that cannot tie, added to the weight and scaled so that it never outweighs a real difference. A date's smallest real difference is one day, so `FirstSortedValue(Kilos, -(HarvestedOn + HarvestID / 1000000))` lets the higher HarvestID win a tie on the day while HarvestID stays below 1,000,000, and it gave H5 9 and H8 10, from records 18 and 20. For a weight such as kilos to one decimal place, the smallest real difference is 0.1, so the added key has to stay below that, as an ID divided by 1,000,000 does while the ID stays below 100,000. That is arithmetic, and only the form above was tested. A timestamp with seconds, where the data holds one, is a weight that ties far less often than a date, and by the tie rule above two readings in the same second still give NULL.
- List every value at the top: `Concat(Aggr(If(Rank(Sum(Kilos), 1) = 1, HiveID), HiveID), ', ')` listed `H1, H3`, as section 2 says.
- Use DISTINCT only for a tie of the same value, as section 3 says.

## 5. Min(), Max(), MinString(), MaxString() and Only()

### Min() and Max()

Qlik's Min and Max pages give each the return type numeric, say that Min() returns the lowest non-null value, and give a rank, where 2 asks for the second lowest or the second highest value. Tests on the test app gave:

- Over the text field Grade, `Max(Grade)` gave NULL, as an earlier test on other made-up data found for Min() and Max() over text.
- Over HarvestMonth, made by Month(), `Max(HarvestMonth)` gave 8 and `Min(HarvestMonth)` 6, shown as plain numbers, not as Aug and Jun. In a straight table by HiveID, Max(HarvestMonth) gave 7 or 8 on each hive.
- Over HarvestedOn, with its date format, `Max(HarvestedOn)` showed 2026-08-26, holding the day number 46260.
- With a rank, Max() and Min() counted distinct values. Over the hives' totals, 52, 52, 47, 40, 40, 40, 38 and 29, `Max(Aggr(Sum(Kilos), HiveID), 2)` gave 47 and rank 3 gave 40. Over the harvests' kilos, `Max(Kilos, 5)` gave 20, `Max(Kilos, 6)` gave 18, where the sixth record in the sort holds 20 again, and `Min(Kilos, 2)` gave 10, where the second record holds 9 again.

So Min() and Max() give a number. The explanation that fits both results is that the field's own number format, when it has one, shows that number: HarvestedOn has a date format, so its Max() showed a date, and HarvestMonth has none, so its Max() showed a plain 8. Load scripts' part "What a field holds" says that a field gets such a format from its first load, as Date() gives it when it is the outermost function of that load's expression, and that a field made by Month() has none. To show a month's name from its number, Max() can be wrapped in a function that makes a date and names its month, as `Month(MakeDate(2026, Max(HarvestMonth)))` gave Aug, holding 8, in a test. MaxString() takes the value whole, its text included, as the part below says.

### MinString() and MaxString()

Qlik's MinString and MaxString pages say they return the first and the last text value in alphabetical sort order, and the MaxString page says that an expression with no values that have a string representation returns NULL. The tests found an order by the text only for values with no number, and even there it was not the order a dictionary uses:

| Field | What its values hold | Loaded in the order | MinString() | MaxString() |
|---|---|---|---|---|
| HarvestMonth | duals made by Month() | Jun, Jul, Aug | Jun (6) | Aug (8) |
| Stage | duals made by Dual() | Charlie with 2, Alpha with 3, Bravo with 1 | Bravo (1) | Alpha (3) |
| Kilos | numbers read from inline text | as harvested | 9 | 30 |
| KilosCalc, `Kilos * 1` | numbers worked out in the script | as harvested | 9 | 30 |
| Grade | text only | A first | A | B |
| Flower | text only | Clover, Heather, acacia | Clover | acacia |
| Plant | text only | Heather, acacia, Clover, Borage | Borage | acacia |

So on a dual the two functions took the values with the lowest and the highest number, with their text, neither the alphabetical order, Alpha first and Charlie last, nor the load order. On numbers they gave the lowest and the highest number. On text only they took the order with every capitalized value before any lowercase one, so acacia, typed in lowercase, came last, and that is also the order `Concat(DISTINCT Plant, ',')` gave, `Borage,Clover,Heather,acacia`. An earlier test on made-up shop sales found the same case order. A chart's dimension sorted as text put such values in an order that ignores case in that earlier test, so a list a user sees sorted and MinString() over the same field can disagree. In one of the fresh checker's tests, on Target, which holds numbers and H4's empty text, MinString() gave 35, the lowest number, and MaxString() the empty text. Over a field that mixes words with numbers, with no dual among them, MinString() gave the lowest number and MaxString() the last word, with lowercase after capitals, so the numbers came first, ordered by their number rather than their text, and the words after them.

### Only()

Qlik's Only page says that Only() returns a value when there is one and only one possible result, and NULL when there are several, and gives the return type dual. In a straight table by HiveID, Only(ApiaryID) gave each hive's apiary, from Hives, which holds one row for each hive, and NULL in the totals row, where four apiaries are possible. Only(Grade) gave A on H4, whose two harvest rows are both grade A, and NULL on every hive with both grades. Only(HarvestMonth) gave Jul, holding 7, on H7, which harvested only in July, and NULL on the others, so Only() kept the dual's text.

### Over no records

With `{<HarvestMonth = {'Sep'}>}`, a month the field does not hold, so that no record is left, `Sum(...)` gave 0, while `Avg(...)`, `Max(...)` and `Only(...)` gave NULL. So an Alt() around a Sum() catches nothing there, while one around an Avg() or a Max() does.

## 6. Alt(), Coalesce() and EmptyIsNull()

Qlik's alt page says that, of the parameters given to Alt(), it returns the first whose value has "a valid number representation", in the alt page's words, and its last parameter when none of the others has one. The page gives Alt()'s return type as integer, while its own example says Alt() returns a dual over a date read by Date#(), and the tests returned each value whole: a dual with its text, such as `Alt(MaxString(HarvestMonth), 0)`, which gave Aug holding 8 in the fresh checker's test, and a text, such as the fallback none. The page's examples are `alt(Sales,0) + alt(Margin,0)`, which adds two fields with a missing value counted as 0, and Alt() over several Date#() readings of one text, which returns the first reading that gives a date. Qlik's coalesce page says that Coalesce() returns the first of its parameters that is not NULL, and gives the return type dual. Qlik's EmptyIsNull page says that EmptyIsNull() returns NULL for an empty string and its parameter otherwise. In a straight table by HiveID in the test app, each value with its fallback gave:

| Hive | The value | `Alt(value, fallback)` | `Coalesce(value, fallback)` |
|---|---|---|---|
| H1 | Only(Target), 50 | 50 | 50 |
| H4 | Only(Target), an empty text from the blank cell | 0 | the empty text |
| H8 | Only(Target), NULL, since no row of HiveNotes names H8 | 0 | 0 |
| H1 | Only(QueenMark), the text Blue | none | Blue |
| H8 | Only(QueenMark), NULL | none | none |
| H1 | Only(BoxNumber), read from the inline text 011, so the number 11 with the text 011 | 011, holding 11 | not tested |
| H1 | Only(BoxCode), Text() of the same 011, a text only | 0 | not tested |

The fallback was 0 for Target and the box codes and 'none' for QueenMark. `Coalesce(EmptyIsNull(Only(Target)), 0)` gave 0 on H4 and H8. With no dimension, `Alt(1/0, 0)` and `Coalesce(1/0, 0)` both gave 0. In the fresh checker's tests, the quoted literal `Alt('011', 0)` gave 011 holding 11, and `Coalesce('', 0)` gave the empty text.

So Alt() catches a NULL and any value with no number, a word that is present included, and it returns a value that has a number as it is, its text kept. That makes Alt() the fallback for a value that should be a number, such as a missing figure, and it is no fallback for a missing name, since it replaces every name. A code such as 011 that the engine read from a file or an inline table holds the number 11 with the text 011, as load scripts' part "What a field holds" says of text that is read as a number, while Text() makes a text only, so the same Alt() keeps the first and replaces the second. That part also says when a field's format shows such a value instead of its own text, and when a later QVD load drops the text, so check how the field was loaded before relying on its text. Coalesce() catches only NULL, so it is the fallback for a value of any kind, and an empty text passes through it unless EmptyIsNull() turns it into NULL first.

A blank cell in an inline table loaded as an empty text, not as NULL, in this test, whose script sets no NullInterpret, as load scripts' part "What a field holds" says of a blank cell in a text file, while a value with no row at all came through the model as NULL. Qlik's coalesce page loads its example after `Set NullInterpret = '';`, so that blank cells load as NULL, and Coalesce() then catches them with no EmptyIsNull(). In a later test, after `SET NullInterpret = '';` a blank cell in an inline table and an empty cell in a CSV file each loaded as NULL, and Coalesce() gave its fallback there. NullInterpret turns into NULL only the symbol it names: after `SET NullInterpret = 'n/a';` a cell holding n/a loaded as NULL, while a blank cell loaded as an empty text, and after `SET NullInterpret = ;` blank cells loaded as empty texts again.

## 7. Division by zero

Division by zero gives NULL, with no error, and a table shows NULL as a dash. Tests on the test app gave:

- In a straight table by HiveID, `Sum(Kilos) / Sum(Supers)` gave a dash on H6, whose supers add up to 0, and the others their kilos per super, such as 23.5 on H2. The totals row, with no totals function chosen, gave 338 / 17, about 19.88, since such a totals row works the measure out over all the data, as the main file's part "Which rows a chart function sees" says. `Alt(Sum(Kilos) / Sum(Supers), 0)` gave 0 on H6.
- With no dimension, `IsNull(1/0)`, `IsNull(0/0)` and `IsNull(Div(7, 0))` each gave -1, so each is NULL.
- `IsNull(Divide(4, 2))` gave a dash, as the control `IsNull(1 +)`, which has a syntax error, did, while `IsNull(1/0)` in the same call gave -1. So the engine could not work Divide() out at all.

Qlik's general numeric functions page lists Div(), which returns the integer part of a division, Mod() and Fmod(), which return what is left over, and no function that divides, so there is no Divide() and no Division(). Qlik's Div page gives Div(7, 2) as 3. So write a division with `/`. A ratio whose divisor can be 0 shows a dash on that row unless something catches it, and the choice between the dash, 0 and a label is the user's: a 0 reads as a real result, such as a hive that harvested nothing, while a dash says there is no figure. A Rank() over such a ratio leaves the row unranked, as section 1 says.

## 8. Comparing two fields inside an aggregation

Inside Sum(), Count(), Avg(), Min() or Max() in a chart, a less-than or greater-than comparison between two field values, with `<`, `>`, `<=` or `>=`, gave false on every row where either side was a text, with no error. It did so even with the same text on both sides, for a field compared with itself, for two fields that hold only text, with Text() on both sides and for expressions built from the fields, such as `Grade & ''`. So, for a harvest's Grade against its PriorGrade, `Sum(If(Grade <= PriorGrade, 1, 0))` counts no harvest at all while the grades are texts such as A and B. The same comparison gave the right answer outside an aggregation in a chart measure, in the script, inside Only(), Concat() or MinString(), and inside an Aggr() over the field that tells each row of the data apart, as in `Sum(Aggr(If(Grade <= PriorGrade, 1, 0), HarvestID))`. It gave the right answer too with a written value on one side, as in `Sum(If(Grade <= 'B', 1, 0))`, and when both sides were numbers. Inside Sum(), the `precedes` operator gave the right order of two texts, as in `Sum(If(Grade precedes PriorGrade, 1, 0))`, and `follows` was not tried.

So inside such an aggregation, put the comparison of two fields' texts in an Aggr() over the field that tells each row apart, or use `precedes`. These results held for values made in the script, as written texts and with Text(), worked out through Qlik's engine by one dimension and with none. That the same holds for texts read from a file or a database, and in a chart on a sheet, is inferred.

## 9. A small check

Before relying on a ranking, a top value or a fallback, put it in a straight table beside the plain measure, by the dimension it ranks or picks from, with nothing selected, and plant what decides the rule: a tie at the top and a tie across the middle for Rank(), with an odd and an even number of rows, a tie on the sort weight for FirstSortedValue(), a text, an empty text and a missing row for Alt() and Coalesce(), and a 0 divisor for a ratio. Write down first what each cell should show, its number and its text, and read the totals row too.

## Sources

This file's sources are Qlik's pages under help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/, fetched with curl on 2026-11-24. Each page showed "Last updated: 2026-11-23", a date the help site sets for every page. Each page is named here with its path, which follows that address: Rank - chart function (ChartFunctions/RelationalFunctions/rank.htm), FirstSortedValue - chart function (ChartFunctions/BasicAggregationFunctions/firstsortedvalue.htm), FirstSortedValue - script function (Scripting/AggregationFunctions/firstsorted.htm), Min - chart function (ChartFunctions/BasicAggregationFunctions/min.htm), Max - chart function (ChartFunctions/BasicAggregationFunctions/max.htm), Only - chart function (ChartFunctions/BasicAggregationFunctions/only.htm), MinString - chart function (ChartFunctions/StringAggregationFunctions/minstring.htm), MaxString - chart function (ChartFunctions/StringAggregationFunctions/maxstring.htm), alt (Scripting/ConditionalFunctions/alt.htm), coalesce (Scripting/ConditionalFunctions/coalesce.htm), EmptyIsNull (Scripting/NULLFunctions/EmptyIsNull.htm), Div (ChartFunctions/GeneralNumericFunctions/div.htm), General numeric functions (ChartFunctions/GeneralNumericFunctions/general-numeric-functions-charts.htm) and Dual (Scripting/FormattingFunctions/Dual.htm). The tests were run on made-up data in a test space in Qlik Cloud, with tables saved and read through Qlik's engine with qlik-cli, and with expressions with no chart dimension evaluated through the engine the way a KPI works them out, not opened on a sheet. One app held the eight hives and two small tables linked to nothing, for the order of MinString() and MaxString(). The writer's tests ran with nothing selected, and a fresh checker's read-only tests on the same app ran with nothing selected and under three selections. The earlier tests on other made-up data, on shop sales and on division by zero were run before this file was written. Section 8, and the lines on sorting by a Rank() column, on the order an Aggr() breaks a tie in, on a field that mixes words with numbers and on NullInterpret, rest on later tests on other made-up data.
