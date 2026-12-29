# Changelog

Every release of Qlik Advisor by Pupfish is listed here, newest first, in plain words for Qlik people. Each entry says what was fixed, what is new and what works better, so you can tell whether an update matters to your work. Every change is checked against Qlik's documentation or tested in Qlik Cloud before release.

Version numbers: the first number changes when the plugin changes how it works in a way you would notice, the second when a skill gains or loses something, and the third for corrections.

## 1.3.1, 2026-12-29

Four corrections to load script and set analysis advice.

**Fixed**

- JOIN and CONCATENATE with no table name: they use the table created or joined into last, not always the one created last.
- Section access: a reduction field whose name differs from the data's, even only in letter case, limits nobody and gives no error.
- DISTINCT on the lower LOAD of a preceding load is also ignored when that LOAD reads a file.
- Text compared with a number, in a script or an expression search: a word passes `>` and `>=`, and an empty text passes `<` and `<=`.

## 1.3.0, 2026-12-19

Better answers on chart expressions and on how charts sort and draw, plus three corrections.

**Fixed**

- TOTAL with a field list inside another aggregation: the advice now matches what Qlik does (it returns NULL) and gives working alternatives.
- Telling whether a QVD load was optimized: read the data load editor's message, not the load time.
- An object's own setting and the app theme: the object's setting wins.

**New**

- Comparing two text fields with `<`, `>`, `<=` or `>=` inside an aggregation, which silently returns false.
- Top-N dimension limits combined with a custom totals row.
- ValueList() and ValueLoop() dimensions and their totals.
- Set analysis on a field with no link to the data.
- The order of segments in stacked and grouped bar charts, and how to give each bar its own order.
- Sorting fields that mix numbers and text, and sort expressions that return NULL.
- When to check Qlik's current documentation before answering.

**Improved**

- Now confirmed by testing: variables named like fields, alternate states, Rank() and other chart functions beside set analysis, how Aggr() breaks ties, MinString() and MaxString(), and NullInterpret.
- Shorter reference files, with notes on how tests were run taken out.

## 1.2.1, 2026-12-17

More tested answers in the load scripts and data models skill, with one correction.

**Fixed**

- Exists() with two fields, where the load renames the first: the QVD read stays optimized, where 1.2.0 said it would not.

**Improved**

- Now confirmed by testing:
  - Mapping: ApplyMap() with no default value, and mapping keys that look alike as numbers, such as 012 and 12.
  - Keys: NoConcatenate copies and the synthetic keys they make, keys built with `&` across apps and reloads, and synthetic keys built on other keys.
  - Formats: a field's first number format, the memory used by formatted numbers, and Text() after a QVD file.
  - Script behavior: a Join under a preceding LOAD, errors in Window(), DISTINCT after a join, IntervalMatch with a key field, section access checks during a reload, and ReloadTime().
- Shorter reference files, with repeated passages and notes on how tests were run taken out.

## 1.2.0, 2026-12-16

The load scripts and data models skill covers four new topics, fixes advice that could lead to a wrong script, and gives the same advice wherever two passages disagreed.

**Fixed**

- Exit Error: the whole statement has to stay on one line.
- Prefixes such as CrossTable, Join and DISTINCT on the lower LOAD of a preceding load are ignored with no error.
- File paths in an app in a shared space have to name the space.
- IntervalMatch repeats rows when an interval appears twice.
- Reading Qlik's What's new page, also in the administration and sheets and charts skills.

**New**

- Comparisons with NULL in a LOAD, and case-sensitive text comparisons.
- How Qlik names a new table when its label is already in use.
- The script's Window() function, including WRank() and ties.
- The regular expression functions in a script.

**Improved**

- Consistent advice on stopping a reload when a source arrives empty, testing changes in a scratch app, section access, when a calendar table is worth it, time-of-day and age calculations, and counting synthetic keys.
- Four passages moved, unchanged, from the skill's main file to its reference files.

## 1.0.1, 2026-12-09

Small corrections, plus one missing date function.

**Fixed**

- The view an app opens on: the advice no longer leads with a default bookmark.
- Keeping a period to one sheet: now suggests an alternate state.
- A RESIDENT load from a table that was concatenated into another, whose own name never exists.
- When `//` starts a comment in TRACE text.
- Checking whether a master measure ignores the filter Qlik Answers applies.
- A set modifier such as `{<Region=>}` in a master measure used by Qlik Answers.
- Two administration notes that said more than was tested.
- Reading Qlik's What's new page.
- ChatGPT: set identifiers such as `$1` no longer show a backslash.

**New**

- Quarter(), including fiscal years that start in another month.

## 1.0.0, 2026-12-06

The first public release.

- **Load scripts and data models:** QVD files and incremental loads, joins and mapping, calendars, dates and time zones, reload errors, synthetic keys, section access, large apps, and moving scripts to Qlik Cloud.
- **Chart expressions and set analysis:** set modifiers and identifiers, Aggr(), TOTAL, Above() and the other functions that look at other rows, and measures that return 0, give wrong totals or ignore selections.
- **Sheets and charts, Qlik Cloud administration, and Qlik Answers** and the other AI features in Qlik Cloud, including Qlik Answers custom skills and the Qlik MCP server's tools for changing sheets.
- Tested on Qlik Cloud as of December 2026, with Claude Haiku 5.5, Sonnet 5.5 and Opus 5.5, and on the hard problems also with Claude Fable 5.2.
