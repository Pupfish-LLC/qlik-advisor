# Which rows a chart function sees: the depth

Read this when a measure reads other rows or the totals row decides the answer: a measure with Above(), Below(), Top(), Bottom(), RowNo() or NoOfRows(), a running total, a change from the period before, a moving window or an as-of table, a chart that will not sort by a measure, a totals row that looks wrong, or the choice of a totals function. It follows the main file's part "Which rows a chart function sees", in the same order, and adds the forms that part leaves out, tables of what each function gave, and the limits of the tests behind them.

The examples use the main file's made-up cooperative. The table Harvests holds HiveID, HarvestedOn, MonthStart, Kilos and Grade, one row for each harvest of a hive, Hives holds HiveID and ApiaryID, and Apiaries holds ApiaryID and Region, with hives H1 and H2 at apiary A1, H3 and H4 at A2 and H5 and H6 at A3. A calendar table holds MonthStart, HarvestMonth, made by Month(), and HarvestYear for every month from June to November 2026, and nothing was harvested in September, so September is a value of the calendar's fields with no harvest linked to it. The test app behind the main file's example had this shape, with fifteen harvests: by month 40, 81, 75, 0, 43 and 15 kilos from June to November, 254 in all, and by hive H1 46, H2 33, H3 47, H4 45, H5 53 and H6 30. Its tables were saved and read through Qlik's engine with qlik-cli, not opened on a sheet. Some tests below ran on other small made-up apps, such as shop sales or library loans, and a test's figures belong to its own app. The names are made up, so use the user's own.

## 1. Which rows a chart has

A chart function reads rows, so it can only read the rows the chart has. The sets inside the measures' aggregations, the user's selection and whether the chart hides zero values decide those rows, and the dimensions' null values, a dimension limit's Others row and a part of a measure written outside every aggregation can add rows, as the parts below say.

### The sets in the measures

A chart's rows are the values of its dimension that at least one of its measures' aggregations can see: the values that the aggregation's set, or the user's selection for an aggregation with no set, leaves possible, whether or not any harvest links to them. With two dimensions, as tested, the rows are the combinations of those values that the data links, as the part "Two dimensions" below says. A value that every aggregation's set excludes is not a row, whether the chart shows zero values or hides them. In tests with zero values shown:

| Measures of a table by HiveID | Rows |
|---|---|
| `Sum({<ApiaryID = {'A2'}>} Kilos)` | H3 and H4 only |
| `Sum({<ApiaryID = {'A2'}>} Kilos)` and `RowNo()` | H3 and H4 only, numbered 1 and 2 |
| `Sum({<ApiaryID = {'A2'}>} Kilos)` and `Sum(Kilos)` | all six hives, with 0 for A2's kilos on H1, H2, H5 and H6 |

In a table by HarvestMonth with only `Sum({<Grade = {'A'}>} Kilos)`, September was not a row, although the calendar holds it, because no grade A harvest links to it. In the table by hive with the A2 set, a RowNo() column beside the measure with the set brought none of the missing hives back, and neither did a Below(), Top() or Bottom() column of that same measure, such as `Below(Sum({<ApiaryID = {'A2'}>} Kilos))`. These four functions read only the rows the table already has and add no row of their own, and the aggregation inside each of Below(), Top() and Bottom() had the same set as the measure, so it could not see the missing hives any more than the measure could. In earlier tests on made-up shop sales, in a table by item, Above() and RangeSum() over Above() beside a measure with a one-store set did not bring back the items that set left out either. In an evaluation by hive through qlik-cli, Dimensionality() beside the measure with the A2 set brought no missing hive back either. A test on another made-up app used a table by one dimension with zero values shown and a measure whose aggregation had a set. Beside that measure the test put a Column(1) column, a NoOfRows() column or a Rank() of the same measure, with the measure's set kept inside the Rank(). None of the three brought back a value that the set excluded, and NoOfRows() counted only the rows the table had. In that test, a Rank() whose own aggregation had no set brought every value back. The table gave a row to each value that the aggregation inside the Rank() could see, as it does for any other aggregation in its measures, and with no set and nothing selected, that aggregation could see every value. The rule, then, is that a measure holding an aggregation with no set, placed in the same table as a measure whose aggregation has a set, brings back every value of the dimension that the user's selection leaves possible, as long as the table shows zero values. So a set in a measure is also a way to show only some of a dimension's values, and another measure in the same table undoes that if it holds an aggregation with no set.

The rules above held for measures whose every field sits inside an aggregation. In evaluations by hive through qlik-cli, GetSelectedCount() terms were added to the measure `Sum({<ApiaryID = {'A2'}>} If(Grade = 'B', Kilos, 0))`. With the terms outside the Sum(), the measure gave every hive a row, and one more row with no hive. With the same terms moved inside an aggregation that had the A2 set, the measure gave rows only for A2's two hives, whether or not a text string was joined to it with &. So a field function written outside every aggregation can give every value a row, and one more row with no value, as GetSelectedCount() did in those evaluations by one dimension with nothing selected. Other field functions, a saved chart and a selection were not tried.

### The user's selection

The user's selection removes rows in the same way, and not only a selection in the dimension's own field. With hive H1 selected, a table by HarvestMonth kept only June, July and October, the months H1 harvested in, because the selection excludes the other months, even though the calendar holds them. A selection in the period itself, such as October alone, leaves one row. A measure whose set replaces the selected field keeps the values its own set leaves possible, even where the selection excludes them: with grade B selected, the share of grade A kilos by hive, `Sum({<Grade = {'A'}>} Kilos) / Sum(Kilos)`, kept H4, which has only grade A harvests, as a row of dashes, since the set in its upper half replaces the grade and leaves H4's grade A harvests possible.

### Hidden zero values

When a chart hides zero values, it drops a row only when every column in it is zero or NULL, and a column that uses a chart function counts like any other. In a table by HarvestMonth with zero values hidden:

| Measures | September |
|---|---|
| `Sum(Kilos)` alone | dropped |
| `Sum(Kilos)` and `RowNo()` | kept, numbered 4 |
| `Sum(Kilos)` and `Above(Sum(Kilos))` | kept, with 75, August's kilos, above it |
| `Sum(Kilos)` and `Dimensionality()` | kept, with 1 |
| the main file's example, with a running total and a change | kept, with 196 and -75 |

A hive whose records add up to 0 behaves the same way: with zero values hidden, `Sum(If(Grade = 'B', Kilos, 0))` dropped H4, whose harvests are all grade A, when it stood alone, and kept it beside RowNo(). A row whose only measures are NULL is dropped like a zero row: `If(Sum(Kilos) > 45, Sum(Kilos))` alone kept H1, H3 and H5 with zero values hidden, and showed all six hives, three of them with a dash, with zero values shown. A straight table set up in the sheet editor, whose Include zero values setting was off, stored the setting these tests used.

Earlier tests, on made-up shop sales and on an earlier harvest app, seemed to show that zero suppression ignores a chart function column, because a non-zero Above(), RangeSum() over Above() or RowNo() column did not keep a row. In each of them every ordinary measure had a set, such as one store's sales, and the rows that went were values that set excluded, so, it is inferred from the tests above, they would not have been rows with zero values shown either. The tests above, with no set and with a set, separate the two.

### A period with no data

The load scripts skill's part "What a field holds" says that the engine keeps one list for each field, holding each distinct value once, and it follows that a field that only the harvests hold, such as a month made by Month() in the harvest table, has no value for a month when nothing was harvested, so a table by it has no row for that month, which no test here read. A calendar table that holds every period gives such a month a row, with 0, as long as the chart shows zero values, or as long as a non-zero chart function column keeps it when zero values are hidden, and as long as no set and no selection excludes it.

### Two dimensions

In a table by ApiaryID and HarvestMonth, the rows are the pairs that have harvests: A1 has four months and A2 and A3 five each. September, which no apiary harvested in, became one more row with a dash for the apiary and 0 kilos when the apiary dimension included null values, and it went when null values were left out of the apiary dimension, or when zero values were hidden and no chart function column was non-zero on it. A straight table set up in the sheet editor stored no null setting on its dimension, and Qlik's engine schema says that when a dimension's null suppression is set to true, no null values are returned, so a dimension with no setting is inferred to return them. So such a table by apiary and month is predicted to show September's row with no apiary whenever zero values are shown, or a chart function column is not zero on it, which was not tested: to check, build the table and look for a row with a dash in the apiary column.

### Dimension limits

A dimension limited to a number of values, with the rest shown as Others, makes the Others row an ordinary last row for chart functions: in a test on shop sales, a running total ended on the Others row with the full total, RowNo() numbered it and Above() read the row before it. In that test a limit of 3 written through the engine counted the Others row among the 3, and what the sheet editor's Fixed number setting writes was not checked.

A limit that keeps the largest values ranks the values by a figure worked out for each value alone. That figure is the one the limit's measure gives the totals row, and each row then shows the figure the measure gives a row. For a plain measure the two are the same figure, but a measure that gives the totals row a figure of its own with Dimensionality(), as section 5 says, is ranked by a figure the rows do not show. So the limit keeps the values that the figure for the totals row picks. With `Sum(Kilos)` there, as in section 5's running total form, a top three kept the three values with the most kilos, and the running total then ran over those three. When the figure for the totals row ranked the values the other way, the limit kept the smallest values. When that figure, worked out for each value alone, was NULL or was the same for every value, as the change form's `Bottom(Sum(Kilos)) - Top(Sum(Kilos))` is, the limit kept the first values in the table's text order. The table was also sorted in that order, so whether the text order or the table's sort decides was not shown. Nothing on screen showed the user any of this, and the Others row, when shown, held the row figure of the values in it. Under such a limit with the rest suppressed, the totals row of a measure under the expression total was still worked out over all the data, the values left out included, while the Sum totals function added up the rows shown.

These forms kept both the limit and a figure of its own in the totals row:

- Let the limit rank a plain measure, such as `Sum(Kilos)`, and put the Dimensionality() form in another measure. Through the engine the limit ranked by the first measure unless another was named for it. Which measure the sheet editor's limit ranks by, and whether its panel lets a user choose one, was not checked, so put the plain measure first.
- Tell the totals row apart by a test that a single value fails, as `If(Count(DISTINCT HiveID) > 1, <the figure for the totals row>, <the figure for each row>)` does in a table by HiveID. That is inferred to hold only while no row holds more than one hive, as an Others row does, and while the totals row covers more than one hive, which a selection of one hive undoes.
- Leave the Dimensionality() form out, keep a plain measure such as `Sum(Kilos)`, and set its totals function to Sum, so that the totals row adds up the rows shown. Max and None were not tested under a limit.
- Make the cut in a calculated dimension, as `=Aggr(If(Rank(Sum(Kilos)) <= 3, HiveID), HiveID)` with the dimension's null values left out, and keep the Dimensionality() form as the measure. The totals row then holds the figure for the totals row worked out over the values kept, not over all.

These results held in tables with one dimension, made through the engine and sorted by the dimension's text, with nothing selected. The limit kept the largest values, set either as an exact value or as a fixed number of values, and under a fixed number the rest were suppressed or shown as Others. These were not tested: a bar chart, a pivot table, a limit that keeps the smallest values, a relative limit, a chart sorted by the measure that the limit ranks by, and a chart with a second dimension.

### What this means for a window

So a window of 12 rows is not always 12 periods. Before writing or checking a window, a running total or a change from the period before, list the rows the chart will have under the selections users make, and check whether every period is a row.

## 2. Column segments, and the order the functions read in

Qlik's Above page says a column segment is a run of rows that share the values of the dimensions in the current sort order, and that chart functions are worked out within the segment, leaving out the last dimension. With one dimension, or with TOTAL inside the function, the whole table is one segment. The Above page's example "Above scenario based on sort order" adds that the last dimension is the one sorted last, so a segment is the run of rows that share the values of every dimension sorted before it. The sort order is set in the properties panel under Sorting and is not always the order of the columns.

- Above() reads the row above in the segment, and the Above page says it gives NULL on the segment's first row, as there is no row above it. Above() with an offset of 2 reads two rows up, and with an offset of 0 it reads the current row.
- Below() reads the row below, and gives NULL on the segment's last row, as the Below page says.
- Top() and Bottom() read the segment's first and last rows, as the Top and Bottom pages say.
- RowNo() numbers the rows of the segment from 1, and NoOfRows() gives how many rows the segment has, as the RowNo and NoOfRows pages say.
- Column() reads another measure's column on the same row, with the dimension columns not counted, as the Column page says.

In a test table by ApiaryID and HarvestMonth, in that sort order and with zero values hidden, `Above(Sum(Kilos))` gave NULL on each apiary's first month and, on every other row, the kilos of the same apiary's row before it, its last earlier month with a harvest, so each October showed August's kilos, while `Above(TOTAL Sum(Kilos))` ran across the apiaries, so A2's June showed the kilos of A1's October, the row before it. `Top(Sum(Kilos))` gave the kilos of each apiary's first month on each of that apiary's rows, `Top(TOTAL Sum(Kilos))` gave the kilos of the table's first row on every row, and `Bottom(Sum(Kilos))` gave the kilos of each apiary's last month on each of its rows. RowNo() restarted at 1 for each apiary and RowNo(TOTAL) ran from 1 to 15, and NoOfRows() gave 4 on A1's rows and 5 on A2's and A3's. The fifteenth row, last, was September's row with no apiary, which its chart function columns kept, with NoOfRows() 1 and RowNo(TOTAL) 15 there. Below() was not in this table. With the sort order set to HarvestMonth first and ApiaryID second, the rows ran by month and, within a month, by apiary, and Above() and RowNo() restarted on each month, so Above() read the apiary before within the same month, as the Above page's sort order example shows for its own data.

So when a chart has two or more dimensions, read its sort order before you write a chart function, and use TOTAL when the function must run across the whole table.

## 3. The sort rule

The Above, Below, Top, Bottom and RowNo pages each say that sorting a chart on y-values, or a table by a measure column, is not allowed when the function is used in any of the chart's expressions, that these sort options are turned off, and that the chart goes back to the sorted input of the function. The page that lists the inter-record functions says the same, and adds that the limit does not apply to the script function of the same name, where there is one.

Tests on straight tables saved through Qlik's engine, each with a measure sort put first in the sort order, gave these results:

| A measure in the chart | Sort by a measure |
|---|---|
| Above(), Below(), Top(), Bottom() or RowNo(), alone or inside RangeSum() | skipped, and the rows fell back to the dimension's own sort |
| Column() or NoOfRows() | applied |
| Rank() | applied, with ranks 1 to 6 down the sorted rows |
| Dimensionality() | applied |
| a chart function inside an Aggr() that sets its own sort | applied |

A bar chart's data, saved the same way with `Above(Sum(Kilos))` beside `Sum(Kilos)`, skipped its sort by kilos too, and the same bar chart without Above() sorted. The Column, NoOfRows and Dimensionality pages carry the same sentence as the Above page, and the Rank page carries none. Whether the sheet editor greys out the sort options for Column(), NoOfRows() and Dimensionality() was not tested, so tell users what the engine did and that the panel may show it otherwise.

So a RowNo() column cannot serve as a rank in a table sorted by a measure: the table keeps its dimension's order, and RowNo() counts the rows in that order. In the test table by hive with a sort by kilos put first, RowNo() gave 1 to 6 in HiveID's order, while `Rank(Sum(Kilos))` in the same kind of table gave 1 to 6 down the rows sorted by kilos. To check what a chart does with its sort, put a measure sort first on a copy of the chart and read the row order, then take the chart function out of the copy and read the order again.

The measure modifiers in the properties panel are written with Above(), as Qlik's Modifiers page shows: accumulation `RangeSum(Above {$M,0,Steps})`, difference `$M - Above($M)` and moving average `RangeAvg(Above ($M,0,Steps))`. An accumulation expression for one dimension, rebuilt as Qlik's open-source modifiers library builds it, skipped a measure sort in a test, while an accumulation entry saved only in the measure's modifier properties was ignored by the engine, which worked out only the measure's expression. That the sheet editor writes that same expression is inferred from the Modifiers page and the library. The difference and moving average modifiers are predicted to skip a measure sort too, since they use Above(), which was not tested: to check, add one to a copy of the chart, put a measure sort first, and read the row order.

## 4. Getting the order you want

When a chart uses Above(), Below(), Top(), Bottom() or RowNo(), the order its rows show in is the order of its dimensions, and the function reads in that order. These are the ways to get the order wanted, each with when it fits.

1. **Sort the dimension itself,** numerically, alphabetically, by load order, or by an expression such as `=Sum(Kilos)` in the dimension's sort settings. In a test, HarvestMonth sorted by the expression `Sum(Kilos)` descending showed July, August, October, June, November and September, and the running total `RangeSum(Above(Sum(Kilos), 0, RowNo()))` climbed in that order, 81, 156, 199, 239, 254 and 254. An earlier test on shop sales showed the same, also with a measure sort put first, which the chart skipped. This is the default, and it fits when one fixed order serves every user. Check the order on screen.
2. **A sort key from the script.** Load the dimension in the order wanted and sort it by load order, or load it as a dual whose number gives the order. It fits when the order is a business rule rather than a figure. This was not tested here, so check the order on screen.
3. **The chart function inside an Aggr() with a sort of its own.** The Aggr page says that when sort criteria are included, the values the Aggr() makes for its dimension are sorted, which matters when the order affects the result of the expression around it, and its example says that the Aggr()'s dimensions must be used in the chart. The chart function then reads the rows of the Aggr() and not the rows of the chart, so users can sort the chart by any measure, and each row keeps the value it has in the Aggr()'s own order. In tests, in a table by HarvestMonth sorted by `Sum(Kilos)` with the largest first, `Sum(Aggr(RangeSum(Above(Sum(Kilos), 0, RowNo())), (HarvestMonth, (NUMERIC, ASCENDING))))` showed on each row the running total that month has in month order, so July, the first row, showed 121 and September, the last row, showed 196. The Aggr() form of a change from the month before, `Sum(Aggr(Sum(Kilos) - Above(Sum(Kilos)), (HarvestMonth, (NUMERIC, ASCENDING))))`, showed 0 on June, its first month, where the chart function form shows a dash, and an earlier test on shop sales showed the same 0 on its first month. A second test, in a table by HiveID, used a figure that rises and then falls from one hive to the next: `Sum(Aggr(RangeSum(Above(Sum(Kilos), 0, 2)), (HiveID, (TEXT, ASCENDING))))`, the table's measure, which gives the kilos of each hive plus the kilos of the hive before it in HiveID's text order. With the table sorted by that measure, largest first, the rows were H5 98, H4 92, H6 83, H3 80, H2 79 and H1 46, each hive with the value it has in hive order. Sorted by the same measure with the smallest first, the table showed the same rows with the same values in the exact reverse order. An earlier test on shop sales showed the Aggr()'s own sort and the table's sort working apart, so the running column followed its own text order while the rows followed the table's sort. The sort inside the Aggr() can also be an expression, which the Aggr page does not list among its sort types: in that shop sales test, an Aggr() whose dimension was sorted by the expression of the sales, descending, gave a running total that climbed from the largest item down, and the table's own sort by sales applied. In this file's names, `Sum(Aggr(RangeSum(Above(Sum(Kilos), 0, RowNo())), (HiveID, (=Sum(Kilos), DESCENDING))))` is a running total from the largest hive down, and divided by `Sum(TOTAL Kilos)` it is a running share. A test on made-up library loans sorted a table by such a running share itself, ascending and descending, and each row kept its value, with the share climbing to 1 from the largest value. In a table by year and month, the Aggr page's own example, `Sum(Aggr(RangeSum(Above(Sum(Kilos), 0, 12)), (HarvestYear, (NUMERIC, ASCENDING)), (HarvestMonth, (NUMERIC, ASCENDING))))` in this file's names, says that both dimensions must be used in the chart, and its result table starts the total again in January of the second year, as the column segments of section 2 would have it. So that form gives each year's total so far, not a rolling 12 months across years, and it was not tested here. It fits when users must sort the chart by a measure themselves. Its totals row needs care, as section 6 says.
4. **A total built in the script.** It fits when the figure must not change with selections at all. This was not tested here.
5. **For developers who build objects through the engine's API,** the measure's accumulation property, `qAccumulate`, ran a total in the sorted order without blocking the sort in a test. It is set in an object's properties and is not offered in the sheet editor (inferred).

## 5. What each chart function gives in the totals row

The totals row is worked out apart from the other rows, and it has no row above or below it. The pages' example tables show its values for one dimension, and tests showed the rest.

### A table by one dimension

In a test table by HarvestMonth, with zero values shown and the six months above:

| Measure | The rows | The totals row |
|---|---|---|
| `Sum(Kilos)` | 40, 81, 75, 0, 43, 15 | 254 |
| `Above(Sum(Kilos))` | a dash, then 40, 81, 75, 0, 43 | a dash |
| `Above(Sum(Kilos), 0)` | the same as `Sum(Kilos)` | a dash |
| `Below(Sum(Kilos))` | 81, 75, 0, 43, 15, then a dash | a dash |
| `RangeSum(Above(Sum(Kilos), 0, RowNo()))` | 40, 121, 196, 196, 239, 254 | 0 |
| `RangeSum(Above(Sum(Kilos), 0, 3))` | 40, 121, 196, 156, 118, 58 | 0 |
| `RangeAvg(Above(Sum(Kilos), 0, 3))` | 40, 60.5, 65.33, 52, 39.33, 19.33 | a dash |
| `RangeSum(Above(Sum(Kilos), 1, 3))` | 0, 40, 121, 196, 156, 118 | 0 |
| `Top(Sum(Kilos))` | 40 on every row | 40, the first row |
| `Bottom(Sum(Kilos))` | 15 on every row | 15, the last row |
| `RowNo()` and `RowNo(TOTAL)` | 1 to 6 | 0 |
| `NoOfRows()` | 6 on every row | 6 |
| `Dimensionality()` | 1 on every row | 0 |

So in the totals row Above() finds nothing, even at offset 0, and a range function around Above() gets no numbers there. That held for each count tested, the third argument that says how many rows Above() reads: RowNo() and 3 in the table above, and 1 in `RangeSum(Above(Sum(Kilos), 0, 1))`, which showed 0 there too. In the totals row, RangeSum() around Above() gives 0, since the RangeSum page says it treats every value that is not a number as 0, and RangeAvg() around Above() gives NULL, since the RangeAvg page says it returns NULL when it finds no number. Qlik's Above page shows the same in its example tables, with a dash for `Above(Sum(Sales))` and `Sum(Sales) - Above(Sum(Sales))` and 0 for a RangeSum() over Above(), and the Top and Bottom pages show their first and last rows' values there.

### A table by two dimensions

In the test table by ApiaryID and HarvestMonth, with zero values hidden, the totals row belonged to no column segment. `Above(Sum(Kilos))`, `Above(TOTAL Sum(Kilos))`, `Top(Sum(Kilos))`, `Bottom(Sum(Kilos))`, `RowNo()` and `NoOfRows()` all gave a dash there, while `Top(TOTAL Sum(Kilos))` gave the value of the table's first row and `RowNo(TOTAL)` gave 0. Dimensionality() gave 2 on the rows and 0 in the totals row. So in a table by two dimensions, Top() read the table's first row in the totals row only with TOTAL inside it, and RowNo() gave 0 there only with TOTAL, while Above() gave NULL there either way. Bottom() and NoOfRows() with TOTAL are predicted to read the table there as Top() did, which was not tested: to check, add them to a table with totals and read its totals row. Tables by three or more dimensions were not tested, and the Above page's three-dimension tables show a dash for Above() there.

### A chart with no dimension

A chart with no dimension works each measure out on one ordinary row. In a test of a KPI's data read through the engine, with no dimension, `Above(Sum(Kilos), 0)`, `RangeSum(Above(Sum(Kilos), 0, RowNo()))`, `RangeSum(Above(Sum(Kilos), 0, 3))`, `RangeAvg(Above(Sum(Kilos), 0, 3))`, `Top(Sum(Kilos))` and `Bottom(Sum(Kilos))` all gave 254, RowNo() and NoOfRows() gave 1, `Above(Sum(Kilos))` gave NULL and Dimensionality() gave 0. qlik-cli's evaluation with no dimension gave the same for the seven of these expressions it held, and 254 for `Sum(Kilos)`. The same data also carried a totals row, which gave 0 for the running totals and a dash for RowNo(), NoOfRows(), Top() and Bottom(), as the totals row of the table by two dimensions did. A KPI on a sheet is inferred to show the ordinary row, and a table with only measures and its totals row on was not tested. So a running total can show the whole total in a KPI and 0 in a table's totals row, and the two are right for different reasons.

### A figure of its own for the totals row

The Dimensionality page says that outside pivot tables the function returns the number of dimensions on every row except the total, where it is 0. So `If(Dimensionality() = 0, <the figure for the totals row>, <the figure for each row>)` gives that cell a figure of its own. In the test table by month:

- `If(Dimensionality() = 0, Sum(Kilos), RangeSum(Above(Sum(Kilos), 0, RowNo())))` showed the running total on the rows and 254 in the totals row.
- `If(Dimensionality() = 0, Bottom(Sum(Kilos)) - Top(Sum(Kilos)), Sum(Kilos) - Above(Sum(Kilos)))` showed the change from the month before on the rows and -25, November less June, in the totals row.

In a table by one dimension, when a dimension limit that keeps the largest values ranks by a measure in the Dimensionality() form, it ranks each value by the measure's figure for the totals row, worked out for that value alone, and not by the figure the value's row shows. So the values the limit keeps need not be those with the largest figures on the rows, as section 1 says.

In a pivot table the page says Dimensionality() counts the dimension columns whose cells in that row hold values rather than partial sums or collapsed aggregates, so it also tells subtotal rows apart, and its page's example uses it for that. The straight table can show subtotals for a dimension too, as the "Customizing data representation in a straight table" page says. Neither was tested here.

### Choosing that figure

For a measure that reads other rows, the default is to agree with the user what the cell should mean, since the figure the engine gives there, 0 or a dash or the first row's value, is rarely what anyone wants, and then to give it that figure with the Dimensionality() form. Another way is a totals function other than Auto, section 6, which works from the rows shown: Max gives the largest row's value, which is the running total's last value only while the total never falls, and None shows a dash on purpose. Before you say what any special cell shows, a totals row, a segment's first or last row, or a KPI with the same measure, work out what each function reads there from these rules, not from how a similar measure or chart behaves.

## 6. The totals function

Qlik's "Customizing data representation in a straight table" page says that a straight table's totals row can use, for each numeric measure, an aggregation set under the measure's Totals function, which overrides the calculation the measure uses, and lists Auto, Avg, Count, Max, Min, Sum and None, where None shows the total as a dash. The setting is in the properties panel under Data, on the measure. The engine's schema on qlik.dev says that the setting it calls Expr works the total out from the measure's expression, and that an empty setting has the same effect as Expr. A measure that the sheet editor made, with the setting left as it came, had Expr stored in its properties, as a test read them. That the panel's Auto is the option that stores Expr is inferred from that and from the schema.

In a test straight table by HiveID, of the type the sheet editor makes, the share of grade A kilos, `Sum({<Grade = {'A'}>} Kilos) / Sum(Kilos)`, gave 0.80, 0.55, 0.47, 1, 0.34 and 0.67 on the six hives, and in the totals row:

| Totals function | Totals row | What it is |
|---|---|---|
| Expr, and the empty setting | 0.63 | the share worked out over all the data, 160 of 254 kilos |
| Sum | 3.82 | the six shares added up, a number with no meaning |
| Avg | 0.64 | the average of the six shares, the rows that have a value |
| Max | 1 | the largest share |
| Min | 0.34 | the smallest share |
| Count | 6 | the number of rows that have a value, here all six |
| None | a dash | |

With grade B selected, H4's share showed a dash in each of the test table's columns, one for each totals function, since `Sum(Kilos)`, the share's lower half, had no grade B kilos to add up for H4. The totals row gave 5 under Count and the average of the other five hives' shares under Avg, so both leave out the rows with no value.

The expression total and the Sum total differ whenever the measure worked out over all the data is not the sum of its values on the rows, as in these tested shapes:

- For a share or a ratio, the expression total is the ratio of the totals, and the Sum total adds up ratios. An earlier test on made-up library loans showed the same for a ratio by media type.
- For a measure that hides rows with If(), such as `If(Sum(Kilos) > 45, Sum(Kilos))`, which left H2, H4 and H6 empty, the expression total tested the condition once on all 254 kilos and gave 254, the empty hives' kilos included, while its Sum total gave 146, the rows on screen, with zero values hidden or shown. An earlier test on library loans showed the same for an If() that kept counts of 5 or more.
- For an Aggr() form, the expression total works the Aggr() out on all the data, and so `Sum(Aggr(RangeSum(Above(Sum(Kilos), 0, RowNo())), (HarvestMonth, (NUMERIC, ASCENDING))))` gave 1046 in the totals row, every month's running total added up, and the rolling sum of two hives in section 4 gave 478 the same way. Under Max the running total's totals row gave 254, and under None a dash. The Aggr() form of the change from the month before, `Sum(Aggr(Sum(Kilos) - Above(Sum(Kilos)), (HarvestMonth, (NUMERIC, ASCENDING))))`, gave -25 in the totals row under the expression total. That is its five changes added to the 0 it shows on June, the first month, which has no month before it, and such a sum is always the last month's kilos less the first month's, since each month between them is added once and taken away once.
- For a measure that reads other rows, section 5 gives what it shows under the expression total, and a totals function other than Auto works from the rows shown instead.
- A ValueList() or ValueLoop() dimension is a calculated dimension whose values come from the function's arguments, not from a field. Beside such a dimension, a plain aggregation such as `Sum(Kilos)` shows the same figure on every row. Its expression total counts each record once for every row, so beside `ValueList('A', 'B')` its totals row shows twice the figure each row shows. A measure that matches each record to one value of the dimension gives the right total. For example, `Sum(If(Grade = ValueList('A', 'B'), Kilos))` gives each grade's kilos on its row and all the kilos of both grades in the totals row. A measure whose figure depends only on the row's value of the dimension, such as one picked per row with Pick() and Match() on ValueList(), gave NULL in the totals row, and a nested If() on the row's value took the branch it takes for NULL there. The Sum totals function added up the rows. The measures on such rows follow the user's selections like any measure. So for a figure that must stay the same whatever grade the user selects, either each row's aggregation names its grade in a set, as `Pick(Match(ValueList('A', 'B'), 'A', 'B'), Sum({<Grade = {'A'}>} Kilos), Sum({<Grade = {'B'}>} Kilos))` does, or the set clears the field, as `Sum({<Grade =>} If(Grade = ValueList('A', 'B'), Kilos))` does. Both forms still follow selections in other fields. These results held in straight tables whose only dimension was the ValueList() or ValueLoop() one, and where a measure compared ValueList() with a field, that field held texts.

The default for a measure meant as one figure for the selection is Auto, the expression total. When the totals row must show the rows on screen added up, choose Sum as the measure's totals function, or write the measure as `Sum(Aggr(<measure>, <the chart's dimensions>))`. In the library loans test, a measure written as `Sum(Aggr(<measure>, <dimension>))` and evaluated with no dimension, the way the expression total works it out, gave the sum of the values that the rows of a table by that dimension showed, both when the inner measure was a ratio and when it was an If(). So its totals row is inferred to show the rows added up, under Auto and under Sum, which was not tested in a table. For a measure that reads other rows, such as a running total, that sum is rarely the figure wanted, as the 1046 above shows. In your reply, say whether the table's totals row shows the expression total or the rows added up. This check is for a measure made only of aggregation functions, not for a measure that reads other rows with Above() or a function like it. Read the measure's totals row with the totals function set to Auto and again with it set to Sum, add up the rows by hand, and put the measure in a KPI, which works it out with no dimension. For a plain sum by a dimension that puts each record on exactly one row, all four figures agree, so the check shows nothing. For a measure whose rows do not add up to its figure for the whole selection, such as a ratio, the totals row under Auto shows the expression total when it matches the KPI, and it shows the rows added up when it matches the sum made by hand. The inference above about the Sum(Aggr()) measure rests on a step that was not tested in a table either, that a totals row set to Auto shows the expression total, and the same check tests that step.

## 7. Running totals, windows and rolling periods

### Forms

- `RangeSum(Above(Sum(Kilos), 0, RowNo()))` is a running total: it reads the current row and every row above it in the segment. The accumulation modifier gives the same idea from the properties panel.
- A moving average over three rows: `RangeAvg(Above(Sum(Kilos), 0, 3))`. On the first rows it averages only the rows there are, so in the test table June showed 40 and July 60.5, the average of two months.
- A rolling sum over three rows: `RangeSum(Above(Sum(Kilos), 0, 3))`. The RangeSum page says it treats values that are not numbers as 0, so the first rows of a segment add fewer periods, June 40 and July 121 in the test table.
- The change from the row before: `Sum(Kilos) - Above(Sum(Kilos))`, and as a share of the row before, `(Sum(Kilos) - Above(Sum(Kilos))) / Above(Sum(Kilos))`, which the Above page shows for its own data. The first row of each segment gives NULL.
- For a running total that users can sort by a measure, use the Aggr() form of section 4.
- For what any of these shows in the totals row, see section 5.

### A window counts rows, not periods

Each form above counts the rows the chart has, so it counts periods only while every period is a row, as section 1 says. In the test table by month with hive H1 selected, only June, July and October were rows, so the three-row window on October covered five months and gave 46, and the change on October, -16, was from July. In the same table by month, with nothing selected and zero values shown, September, a month with no harvest that the calendar holds, stayed a row with 0, and the three-row window on October covered August, September and October and gave 118.

### An as-of table

A table built in the script links each as-of period to every period its window covers, so a chart by the as-of period adds up the window with a plain `Sum(Kilos)`. No chart function is involved, so users can sort the chart by a measure, and the window counts calendar periods whatever rows the chart has. One way, for a window of three months, which ran as written in a test:

```
MonthList:
LOAD DISTINCT MonthStart RESIDENT Calendar;

// Link each month to itself and to the two months after it.
// A chart by AsOfMonth then adds up the three months up to each month with a plain Sum(Kilos).
AsOfCalendar:
LOAD
    MonthStart,
    Date(AddMonths(MonthStart, IterNo() - 1), 'YYYY-MM') AS AsOfMonth
RESIDENT MonthList
WHILE IterNo() <= 3;

DROP TABLE MonthList;
```

In the test, the chart by AsOfMonth gave 40, 121, 196, 156, 118 and 58 from June to November, the same as `RangeSum(Above(Sum(Kilos), 0, 3))` in the table by month with zero values shown and nothing selected, and its totals row gave 254, each harvest counted once. Two more as-of months, December and January, ran past the data with 58 and 15, so leave them out with a set on AsOfMonth, or with a WHERE on the load, which was not tested. Users select the as-of month, not the calendar's months: with AsOfMonth 2026-10 selected, the chart showed 118, and a table by HarvestMonth showed August, September and October, the months in that window. With HarvestMonth Oct selected instead, the window shrank to October, and AsOfMonth showed 43 for October, November and December. With hive H1 selected, the as-of month 2026-10 gave 9, H1's kilos from August to October, while the three-row window on October in the table by month gave 46, since the selection left only June, July and October as rows: there the as-of table kept a true window and the chart function did not. For a window of twelve months, write 12 in place of 3.

### When each fits

The default is a chart function in a chart sorted by its period. The Aggr() form of section 4 fits when users sort the chart by a measure. The as-of table fits when the window must count true periods while users select values in other fields, such as one hive, or the as-of period itself, or when it must serve several charts, at the cost of a change to the data model. A set with a date range gives one window for the whole chart, not a window for each row, as evaluation-order.md section 4 says.

### A small check

Before relying on a window or a running total, put the plain measure beside it in a straight table by the period, show zero values, and read the first rows of each segment, a period with no data, and the table under a selection of one period and of one value in another field. Write down first what each cell should show, and read the totals row beside a KPI with the same measure.

## Sources

This file's sources are Qlik's pages under help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/, fetched with curl on 2026-11-24. Each page showed "Last updated: 2026-11-23", a date the help site sets for every page. Each page is named here with its path, which follows that address: Above (ChartFunctions/InterRecordFunctions/above.htm), Below (ChartFunctions/InterRecordFunctions/below.htm), Top (ChartFunctions/InterRecordFunctions/top.htm), Bottom (ChartFunctions/InterRecordFunctions/bottom.htm), RowNo (ChartFunctions/InterRecordFunctions/rowno.htm), NoOfRows (ChartFunctions/InterRecordFunctions/noofrows.htm), Column (ChartFunctions/InterRecordFunctions/column.htm), Dimensionality (ChartFunctions/InterRecordFunctions/dimensionality.htm), Inter-record functions (ChartFunctions/InterRecordFunctions/inter-record-functions-charts.htm), RangeSum (ChartFunctions/RangeFunctions/rangesum.htm), RangeAvg (ChartFunctions/RangeFunctions/rangeavg.htm), Aggr - chart function (ChartFunctions/aggr.htm), Rank - chart function (ChartFunctions/RelationalFunctions/rank.htm), Modifiers (Measures/modifiers.htm), Customizing data representation in a straight table (Visualizations/StraightTable/sn-straight-table-represent-data.htm) and Sorting in a straight table (Visualizations/StraightTable/sn-straight-table-sorting.htm). The engine's schema is on qlik.dev, fetched the same day from qlik.dev/specs/json-rpc/qix.json, where NxInlineMeasureDef's qAggrFunc says that the empty default has the same effect as Expr. The tests were run on made-up data in a test space in Qlik Cloud, with tables saved and read through Qlik's engine with qlik-cli, not opened on a sheet. One app held the cooperative's harvests, calendar and as-of table, tested with nothing selected and with one hive, one month or one as-of month selected. The earlier tests on shop sales, on library loans and on an earlier harvest app were run before this file was written. One straight table made in the sheet editor showed which settings it stored. The lines on a dimension limit under a measure that gives the totals row a figure of its own, and the lines on ValueList() and ValueLoop() dimensions, rest on later tests on other made-up data. The lines on ValueList() and ValueLoop() rest also on Qlik's pages Synthetic dimension functions (ChartFunctions/SyntheticDimensionFunctions/synthetic-dimension-functions.htm), ValueList - chart function (ChartFunctions/SyntheticDimensionFunctions/valuelist.htm) and ValueLoop - chart function (ChartFunctions/SyntheticDimensionFunctions/valueloop.htm), fetched on 2026-12-17 (UTC) and showing "Last updated: 2026-12-17".
