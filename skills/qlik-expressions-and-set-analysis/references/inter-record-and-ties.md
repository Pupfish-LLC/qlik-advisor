# Totals of differences that can cancel out, and small tests

Section 7 gives the mechanism, a made-up example and its source, and section 8 lists small tests. The example uses Block and Varietal from the made-up vineyard model of set-semantics.md section 1, with two made-up counts added for each block and varietal, BottlesFilled and BottlesLabeled. The names are made up: use the user's own.

Sections 1 to 4 of this file are now in rows-and-totals.md, and so are the parts of sections 7 and 8 that deal with totals rows. Sections 5 and 6, on ties in Rank() and FirstSortedValue() and on text in Min(), Max() and Only(), are now in ranking-and-winners.md, which the main file's part "Functions with a rule of their own" points to. The sections left here keep their numbers.

## 7. Totals of differences that can cancel out

A signed total of differences lets differences in opposite directions cancel. For a headline on amounts that should match, sum the absolute differences or count the items that differ, and list each difference. For a bottling check with BottlesFilled and BottlesLabeled per Block and Varietal:
```
Sum(Aggr(Fabs(Sum(BottlesFilled) - Sum(BottlesLabeled)), Block, Varietal))      bottles off, in either direction
Sum(Aggr(If(Sum(BottlesFilled) <> Sum(BottlesLabeled), 1, 0), Block, Varietal))   how many block and varietal pairs are off
```

**Source.** The absolute difference and the count of pairs that differ are arithmetic.

## 8. Small tests

- Ties: a planted tie and a unique control, side by side.
- Write the expected result down before looking, so the test can fail. With the Qlik MCP server or qlik-cli, evaluate read-only against the user's app. Without a tenant, give the user the table to build as the check, with the number each column should show.
