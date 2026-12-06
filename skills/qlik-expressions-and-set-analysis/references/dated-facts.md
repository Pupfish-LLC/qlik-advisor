# Dated page findings

These facts can change with Qlik's releases. Each entry gives the moment it serves, the finding, the page with its address and section, the page's "Last updated" stamp and the date it was last checked. With a lookup tool, open the page and give what it says now. Without one, give the finding with its page and month, for example "Qlik's Qlik Answers limitations page, as of October 2026, says ... (not rechecked today)", and never say where else it was read. The names in the examples are made up: use the user's own.

## 1. Qlik Answers and master measures with a set identifier

**Moment.** Writing or fixing a master measure that people will use through Qlik Answers.

**Finding.** As of 2026-10-30, Qlik's Qlik Answers limitations page says that when Qlik Answers applies a filter to a master measure, it wraps the measure in an outer set expression. If the measure's own expression holds an inner set identifier (`$`, `1` or an alternate state name), that identifier overrides the outer set, so the filter is silently discarded and the measure returns unfiltered results with no error or warning. The page's advice, "where possible", is to leave set identifiers out of master measures meant for Qlik Answers and filter through the data model or through field-level filtering without an identifier. If a measure must keep an identifier for use elsewhere in the app, the page warns that Qlik Answers may return incorrect results with it in filtered questions.

In practice (set-rules.md section 12): `Sum({<Varietal={'Syrah'}>} Revenue)` keeps a Qlik Answers filter on Region working, while `Sum({$<Varietal={'Syrah'}>} Revenue)` ignores it. Apply this when the user names Qlik Answers. It is not a question to ask on its own.

**Page.** Qlik Answers limitations, section "Avoid set identifiers in master measure expressions": https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/QlikAnswers/qlik-answers-limitations.htm. Last updated 10/30/2026. Last verified 2026-10-30.

**Exact words.** "When Qlik Answers applies a filter to a master measure, it wraps the measure in an outer set expression." "If the master measure's expression contains an inner set identifier, the Qlik engine's set analysis precedence rules apply and the inner set identifier overrides the outer set entirely. The filter that Answers generated is silently discarded, and the measure returns unfiltered results with no error or warning." "As a best practice, where possible, avoid embedding set identifiers directly in the expressions of master measures intended for use with Qlik Answers."

Preparing the rest of an app for Qlik Answers is in qlik-answers-and-ai-features.

## 2. GetUserAttr() and the viewer's groups in a chart

**Moment.** A label, measure or show condition that depends on who is viewing.

**Finding.** As of 2026-10-30, Qlik's GetUserAttr page says of userGroups: "Returns a comma-separated list of groups in a string. By default, `GetUserAttr` returns IdP groups unless the `QlikCloudGroupMode` system variable is set in a load script statement." The page's other attributes, the group modes and how the function behaves in the load script are in qlik-cloud-administration, which holds the identity rules.

**A membership test, one way among several.** The same test and check sentence as the qlik-sheets-and-charts skill:

```
=Index(',' & Replace(GetUserAttr('userGroups'), ', ', ',') & ',', ',Head office,') > 0
```

Wrapping the list and the name in commas matches whole group names only, and Replace() drops the space that follows some commas. Predict that this is true for a member of the group and false for everyone else. To confirm, show `=GetUserAttr('userGroups')` in a text object for a test user and read the exact text.

Whether a group name can itself hold a comma, so that a comma does not always separate two groups, is not settled. A show condition hides an object, not its data: data that some people must not see needs section access (qlik-load-scripts-and-data-models).

**Page.** GetUserAttr script and chart function: https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Scripting/SystemFunctions/GetUserAttr.htm, section "User attributes that can be returned by the GetUserAttr() function", row userGroups. Last updated 10/30/2026. Last verified 2026-10-30.

## 3. Set analysis help for Qlik Sense on Windows, by release

**Moment.** A measure on Qlik Sense on Windows that relies on a chain of sets clearing an empty set, or on the `&` flag.

**Finding.** As of 2026-12-03, the help sites for Qlik Sense on Windows May 2025, November 2025, May 2026 and November 2026 carry the Empty set preserve flag page and the inner and outer set expressions page's sections "Chains of multiple outer and inner set expressions" and "Implicit selection set clearing". The May 2024 and November 2024 sites have neither: their Empty set preserve flag page returns "page not found" (HTTP 404) and their inner and outer page has no chain sections. So on Qlik Sense on Windows, ask the user which release they run before relying on the `&` flag or on the rules for chains of sets, because the help for releases before May 2025 documents neither. The other choice is to write the measure's set condition in the inner set expression, which needs neither the flag nor the chain rules. This finding rests on the help pages alone. Whether each release's engine behaves as its help site says was not tested on Qlik Sense on Windows.

**Pages.** Inner and outer set expressions and Empty set preserve flag, on each release's help site, for example https://help.qlik.com/en-US/sense/May2025/Subsystems/Hub/Content/Sense_Hub/ChartFunctions/SetAnalysis/empty-set-preserve-flag.htm (replace May2025 with the release). When this finding was last checked against them, on 2026-12-03, both pages on the May 2025 and November 2025 sites and the Inner and outer set expressions page on the November 2024 site showed "Last updated: 2026-10-27". Both pages on the May 2026 site showed "Last updated: 2026-11-13". Both pages on the November 2026 site showed "Last updated: 2026-11-30". The Inner and outer set expressions page on the May 2024 site showed "Last updated: 2026-08-31".
