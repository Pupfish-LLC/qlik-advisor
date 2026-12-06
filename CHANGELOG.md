# Changelog

Every release of Qlik Advisor by Pupfish is listed here, newest first, in plain words for Qlik people. Each entry says what you can now do, what works better and what was fixed, so you can tell whether an update matters to your work.

Version numbers: the first number changes when the plugin changes how it works in a way you would notice, the second when a skill gains or loses something, and the third for corrections.

## 1.0.0, 2026-12-06

The first public release.

- **New:** Load scripts and data models, covering QVD files and incremental loads, joins and mapping, calendars, dates and time zones, reload errors, synthetic keys, section access, large apps, and moving scripts to Qlik Cloud.
- **New:** Chart expressions and set analysis, covering set modifiers and identifiers, Aggr(), TOTAL, Above() and the other functions that look at other rows, and measures that return 0, give wrong totals or ignore selections.
- **New:** Sheets and charts, Qlik Cloud administration, and Qlik Answers and the other AI features in Qlik Cloud, including Qlik Answers custom skills and the Qlik MCP server's tools for changing sheets.
- **New:** Every Qlik behavior it relies on was checked against Qlik's documentation or tested in Qlik Cloud. Where something couldn't be confirmed yet, it says so.
- **Checked against:** Qlik Cloud as of December 2026, on Claude Haiku 5.5, Sonnet 5.5 and Opus 5.5, and on the hard tasks also on Claude Fable 5.2.
