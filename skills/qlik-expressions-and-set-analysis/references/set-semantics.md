# Set semantics: rules, examples and tests

Each rule gives the mechanism, a made-up example, its source and the small test that settles a variant when a tenant or the user's app is at hand. Sources are Qlik Cloud help pages (help.qlik.com, fetched 2026-10-30 unless a section says otherwise) or tests on made-up data in Qlik Cloud. A tested rule is stated for the shape tested. A line that tells you to predict is untested: give it as a prediction with its check, never as fact. Dated page findings (Qlik Answers, GetUserAttr() groups, the Windows help sites by release) are in dated-facts.md.

## Contents

1. The made-up model used below
10. Choosing a period's end, and a period still under way
17. Settling a doubt with a test
18. Changing a measure others use

The other sections have moved and their numbers are not reused: sections 2 to 7, 11, 13 and 15 are in set-rules.md, sections 8, 9, 14 and 16 are in evaluation-order.md, and section 12 and the rest of section 10, on values, searches, dates and duals in a set and a period written in a set, are in set-values.md.

## 1. The made-up model used below

A small vineyard that sells cases of wine. One way to model it among several. The names are made up: use the user's own.

```
CaseSales:     DispatchID, BuyerID, DispatchDate, Block, Varietal, Outlet, Farming, Cases, Revenue
Buyers:        BuyerID, AccountNo, Region
Calendar:      DispatchDate, DispatchYear, DispatchQuarter, DispatchMonth, DispatchWeek, DispatchMonthStart
Targets:       Block, TargetMonth, TargetCases   (linked to CaseSales through a link table on Block and month)
Readings:      ReadingID, Block, ReadAt, ReadDay, Brix
TastingDates:  TastingDate                       (a list users pick from, linked to nothing)
```

Each CaseSales row is one dispatch of cases to a buyer. DispatchDate is loaded with the format 'YYYY-MM-DD', while the app's DateFormat is 'M/D/YYYY'. Farming is loaded as `Dual('Organic', 1)` or `Dual('Conventional', 0)`. Blocks are North Slope, Creek Bench and East Terrace. Varietals are Syrah, Riesling and Pinot Noir. Outlets are Cellar Door, Online and Restaurant. Regions are Lakeside and Uplands. Some buyers have never bought.

## 10. Choosing a period's end, and a period still under way

How a period is written in a set, with its start, its end and its shift to an earlier period, is in set-values.md section 8. This section keeps the choices.

**The end, chosen on purpose.**
- `Max(DispatchDate)` follows the user's selection, `Max({1} DispatchDate)` is the latest date in the data, `Today(0)` in a chart is the date of the latest reload, and `Today()` is the day the formula runs. When the data can hold placeholder or mistyped future dates, an end on the data's latest date moves with them, so end on the reload day. When the data runs behind the calendar, end on the data and leave the bad dates out.
- For weeks a year back, subtract 364 days (52 weeks), so each weekday meets the same weekday.
- Say which end the measure uses, and ask only when the request leaves it open and the answer changes with it.

**Comparing a period still under way.** Compare it with the same span of the earlier period, not the whole earlier period, and say so in the label. Offer the rest of the earlier period as a separate figure when people plan from it. A report read only after the period ends can compare whole periods. One way, untested as written, so check it with section 17's table before delivering:

```
Revenue this month so far:
Sum({<DispatchDate={">=$(=Date(MonthStart(Max(DispatchDate)), 'YYYY-MM-DD'))<=$(=Date(Max(DispatchDate), 'YYYY-MM-DD'))"},
     DispatchYear=, DispatchQuarter=, DispatchMonth=, DispatchWeek=, DispatchMonthStart=>} Revenue)

Revenue last month, same days:
Sum({<DispatchDate={">=$(=Date(AddMonths(MonthStart(Max(DispatchDate)), -1), 'YYYY-MM-DD'))<=$(=Date(AddMonths(Max(DispatchDate), -1), 'YYYY-MM-DD'))"},
     DispatchYear=, DispatchQuarter=, DispatchMonth=, DispatchWeek=, DispatchMonthStart=>} Revenue)
```

Here `Max(DispatchDate)` follows the selection: a user who selects March gets March so far against February's same days. Say so in the reply, and swap in `Today(0)` if a mistyped future sale could sit in the data. When a fix adds a cleared field to one period measure, look for every other period measure built the same way.

**Source.** Today page: in a chart object, timer_mode 0 "Returns a date ... for the latest data reload", 1 "Returns a date ... of the function call", "The default `timer_mode` value is 1", and the function is "evaluated as per UTC time". 364 = 52 x 7.

**Test.** One straight table column per form, under the selection users will make.

## 17. Settling a doubt with a test

When the answer depends on a shape these rules do not cover, a small test settles it faster than reasoning.
- Write down the expected number for each form first, so the test can fail.
- Build a straight table with the chart's dimension, the plain aggregation and one column per candidate form. Check it under no selection, one value and several values of each field the measure touches. A tie, an empty set or a format mismatch shows up as NULL or 0, not as an error.
- With the Qlik MCP server, evaluate the forms read-only against the user's app. With qlik-cli, `qlik app eval` does the same. A test reload belongs in a scratch app the user agrees to, never in their real app.
- Without a tenant, give the user that table to build as the check, with the number each column should show.

## 18. Changing a measure others use

When a measure that others own, or that sheets in use depend on, looks wrong:
- Reproduce the reported symptom on that exact measure, under the selection the report names, before calling anything fixed.
- Default: add the corrected measure beside it and leave the old one until its owner agrees. Compare the two in a straight table (the dimension, the plain aggregation, the old and the new measure) under no selection, one value and several values of each field the measure touches.
- When the fix changes a construction (a set shape, a variable), list every other measure, variable and object that uses it, and fix each one.
- When a change alters what a figure means (counted by a different date, say), record each meaning's figure first with a set written out in full, so a moved number reads as a change of meaning, not a fault.
- Edit in place when the app is new and nobody uses it yet, or when the owner asks for it.

A note to the owner, in plain words: "I added a second measure, Average revenue per buyer (corrected), next to yours and left yours unchanged. The two differ only in the table by block: yours put each buyer who buys from two blocks under one block only. A copy of the sheet shows both side by side if you want to look before we switch."
