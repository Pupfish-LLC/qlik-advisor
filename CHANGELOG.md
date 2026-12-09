# Changelog

Every release of Qlik Advisor by Pupfish is listed here, newest first, in plain words for Qlik people. Each entry says what you can now do, what works better and what was fixed, so you can tell whether an update matters to your work.

Version numbers: the first number changes when the plugin changes how it works in a way you would notice, the second when a skill gains or loses something, and the third for corrections.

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
