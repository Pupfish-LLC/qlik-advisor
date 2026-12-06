---
name: qlik-answers-and-ai-features
description: "Use for preparing Qlik apps for Qlik Answers and other Qlik Cloud AI and catalog features: master item descriptions, synonyms, glossaries, moving from Insight Advisor, Discovery Agent, Qlik Predict (AutoML), the line chart forecast, data quality and trust scores, and data products. Use it for any question about AI in Qlik Cloud, or when Answers gives wrong results. Load it before answering from memory: these features change monthly and the model's memory of them is dated."
license: Apache-2.0
compatibility: Works with no tools beyond the conversation. Uses the Qlik MCP server, qlik-cli, file access and web search when they are available, and says what it could not check without them.
metadata:
  author: "Pupfish Analytics"
  version: "1.0.0"
  source: "https://github.com/Pupfish-LLC/qlik-advisor"
  last-verified: "2026-12-03"
---

# Qlik Answers and the AI features

Use what follows when building, changing, reviewing or explaining Qlik apps for Qlik Answers and the AI and catalog features. Each read line names an action: read its section before that action, whatever the route, even where a line above seems to settle it.
- Use the tools present and say what each settled: the Qlik MCP server for what the user's app holds, qlik-cli for reloads, memory sizes and reading tasks, a web lookup for current pages. Qlik MCP server calls may be metered: read what the task needs once, never retry in a loop, stop after a quota error, never work around a permission error.
- Names, places and values in the examples below are made up. In what you write for the user, use the user's own names, places and values, never the example's. Label any name you invent as an example.

## Check current sources

Doubt alone does not trigger a lookup. These moments do: before writing descriptions, synonyms, groups or glossary links for Qlik Answers, before a readiness review, when Answers or another AI feature gives wrong or missing results with no error, before advice on Discovery Agent, Qlik Predict, the line chart forecast, trust scores or data products, and when the user says what Answers can or cannot work with, which is a claim to check now. In every case also: before saying Qlik has no feature, function or setting for something, when the request rests on a claim in these areas, and when about to write "as far as I know" or "this may have changed".
- For each of these moments, where a line later in these instructions names a section of a reference file, read that section before you answer, even when you have a lookup tool. The section holds the finding with its Qlik page and month, or only the page to open. When you have a lookup tool, open that page next, to confirm or update what the section says.
- Search with the site named (help.qlik.com, or qlik.dev for APIs, qlik-cli, themes and extensions), open the page itself rather than a search snippet, read the section to its end and give every condition it lists.
- A help page outranks a forum or blog post. A help page that now opens the help site's start page has been removed, so snippets of it are stale.
- Once the page shows a change, give the new way.
- Search What's new in Qlik Cloud for the feature's name, then open the feature's own page. Fetched at its address ending in `.htm`, What's new shows none of its entries. The same address ending in `.md` holds every entry with its date, about one megabyte of text, so fetch that copy and search it for the feature's name (as of 2026-12-03).

## Diagnosing or preparing an app: what Qlik Answers reads

Each behavior below is on a Qlik help page or was shown in tests on made-up data in Qlik Cloud: state it as fact. A line that tells you to predict is untested: give it as a prediction with its check. Defaults and practices are advice: give them with their reasons.
- **Before diagnosing a wrong or missing answer, or preparing an app:** Answers works from an index of the app, not from the screen. Read `references/qlik-answers.md` A1 first, for what the index holds or skips and who builds it.
- **When the app opens on a filtered view:** what a user sees on screen does not narrow Answers' answers. So the user should name a period such as "this month" in the question itself, or the app's developer should build a master measure that counts only the rows a flag field marks, where the load script sets that flag at each reload and the measure's description says "as of the last data refresh". Since November 2026 a custom skill added to the app in Qlik Answers can also set the period to use when a question names none. Qlik Answers decides for each question whether a custom skill applies, so a figure that must be right every time still belongs in the master measure (`references/qlik-answers.md` A4).
- **After changing a description, group, synonym or glossary term:** the change reaches Answers only when the app is next indexed or synced. Read `references/qlik-answers.md` A1 first, for when that happens and whether a chat correction lasts.
- **With section access:** each asker still gets only what their own rules allow, but the index holds only what the index user can see. A restricted index user cuts answers, with no error or sign, for everyone whose own rules allow more than it sees.
- **When moving an app from Insight Advisor:** some of its business logic does not carry over to Answers. Read `references/qlik-answers.md` A4 first, for which parts carry over and what to rebuild each with.

## Writing a master measure that Answers will filter

- **Before writing or reviewing such a measure:** Answers filters it by putting an outer set in front of it, as in `{<YourField={'the value asked about'}>} [Your Master Measure]` (page words and a worked case in `references/qlik-answers.md` A2). An inner set identifier (`$`, `1`, an alternate state or a bookmark) overrides that outer set: Answers' filter is dropped with no error, and the answer is unfiltered.
- With no outer set in front of the measure, `{$<...>}` gives the same number as `{<...>}` on a sheet in the default state, so the fault does not show in ordinary use of the measure there. When an outer set in front of the measure narrows a field to fewer values than the current selection allows, `{$<...>}` and `{<...>}` give different numbers, and that difference is how the test below finds the fault. In a made-up tea house chain whose field TeaHouse names each tea house, when Answers filters TeaHouse to one tea house, `Count({$<Serving={'Takeaway'}>} DISTINCT BillID)` counts takeaway orders at every tea house, because its `$` overrides Answers' outer set, while `Count({<Serving={'Takeaway'}>} DISTINCT BillID)` counts them only at the tea house asked about. In a reply, use the user's own fields and values in place of the example's.
- A modifier with no identifier is applied together with the outer set. Inside it, a plain `=` on the field Answers filters replaces Answers' selection in that field, and `*=` intersects with it. Predict that the field with nothing after `=` clears Answers' selection in that field: no page shows that case, it follows from the Set modifiers and Inner and outer set expressions pages read together, and the test below settles it.
- **To test without Answers:** in a chart where other values of the filtered field are still possible, put the same outer set in front of the master measure. If the result equals the measure alone, something inside it overrides the filter.
- **Default fix:** remove the identifier and keep only modifiers, as Qlik advises. Choose a flag field from the load script when the condition is complex or several measures share it. Choose a second master measure without the identifier when sheets need the first to ignore selections, and keep the first out of Answers: out of every group, or set to Hidden.

## Writing descriptions, synonyms and glossary terms

- Master item descriptions, synonyms and glossary definitions are read by business users as well as by Qlik Answers: write them plainly, in those users' words.
- **When writing a master item description:** say what the number represents and why it matters, as to a new colleague, in the words users search with, and what it counts and leaves out. Where two items look alike, say what sets them apart in meaning.
- Leave out routing lines ("for X, use Y"), usage limits, sheet names and format instructions: they add noise and can lower accuracy. Set the format on the master item. For a made-up tea house chain's `Count({<Serving={'Takeaway'}>} DISTINCT BillID)`, with the user's own names in their place:
  - Poor: "Takeaway orders. Count of BillID where Serving is Takeaway. For table orders use Table Orders. Show with a thousands separator on the Tea Houses sheet."
  - Better: "Number of orders customers took away instead of staying at a table, each order counted once however many items it holds. Shows how much of each tea house's business is takeaway. Also called to-go orders."
- **When linking a master measure to a glossary term, or one is linked:** keep its description in step with the term's definition. Read `references/qlik-answers.md` A5 first, for which of the two Answers follows when they differ, and which terms it reads at all.
- **Glossary, for Answers reading one app:** a clear description is enough, and a glossary link is not required.
- **Glossary, for one meaning kept across apps or teams:** a term records a meaning but does not make two expressions agree. When two apps count different things under one name, first decide which meaning keeps the name and give the other measure its own name. Give a renamed measure its own term.
- Then define each term by what it means for the business, not by how one app uses it. In each app's source copy, link the master measure to the term for its meaning, with the term set as the measure's definition. Publish the app again, so that its copy in the managed space carries the links. After a term's definition changes, reload the app so that it is indexed again, since Qlik Answers reads a linked term's definition only when it indexes the app.
- **Synonyms** earn their place for a word the model cannot work out by itself: the organization's own names for its fields and master items, such as internal codes, abbreviations, legacy field names and team terms, and an industry's terms that are little used outside it. In Qlik Answers a synonym now works only for the name of a field or a master item. A word for one value, a list of values or a condition, such as "large orders" for orders above an amount, goes in a custom skill added to the app instead (`references/qlik-answers.md` A6 names Qlik's synonyms page and its date). Skip, as noise or ambiguity, words the model already resolves, vague words such as "top", a field's own values, one synonym on several fields, and stop words.

## Advising on Discovery Agent, Qlik Predict, the forecast and the catalog

- **Before promising a time series feature, or explaining why one shows nothing:** count the periods at the chosen grain (Discovery Agent skips the current one) and compare with that feature's minimum in `references/ai-features-and-catalog.md` section 1 for Discovery Agent or section 2 for the forecast. If short, offer a grain that qualifies or say when the history will be long enough.
- **Before advising on Discovery Agent, above all for an app with section access:** read `references/ai-features-and-catalog.md` section 1: whether a section access app gets insight triggers and feed insights, the tenant setting and permissions Discovery Agent needs, which fields a trigger takes, and what publishing or duplicating does.
- The AI features treat section access differently. When they conflict, say so first, then offer designs, such as an app without section access for each audience, or another way to send alerts.

## Choosing between features: defaults

- **Forecasting.** The default is the line chart forecast, for one measure's trend over time in a chart, with OLS for a straight-line trend or irregular data and SSA for cycles in regularly spaced data. Choose Qlik Predict when the prediction needs other drivers, a separate series per group, or a class or value for each row. Since November 2026 a user can also ask Qlik Answers a predictive question about an app's data, for a quick answer in a chat: it forecasts a value with a range, classifies records, flags anomalies or groups records into segments, and the model it trains is temporary.
- When the historical data holds no known outcome, Qlik Predict has no target column to learn from, so a request to predict a class or a value for each record does not fit as asked. Flagging anomalies and grouping records into segments generally need no known outcome, though Qlik's pages do not say what Qlik Answers needs for them, so offer the user those where they meet the need, and tell the user plainly what does not fit. An outside tool fits when the team already runs its models there or needs a method none of these offers.
- **An app an assistant will query:** Default: prepare it from the first build: dates loaded as real dates, durations worked out from timestamps, clear field names, technical fields hidden, and a description on each master measure (Qlik's reasons: `references/qlik-answers.md` A8). Even so, keep visible any field behind a master dimension that people filter by, because since 2026-12-01 Qlik Answers cannot filter on a hidden field (`references/qlik-answers.md` A3). Skip this preparation only for an app no assistant reads.
- **Data products:** Default: a well-built app when one team uses one app. Choose a data product when several apps or teams reuse the same governed datasets and definitions.
- **Data quality:** Default: a script or chart check for what one app loaded. Choose trust scores and validation rules for datasets in the catalog.

## Before delivering

- Reread every description you wrote or kept against the expression it describes, the fixed one if you changed it, and make them agree. When a description is written for an expression you fixed, say so beside it, since the user may keep the old measure too. A description that repeats the label, restates the expression or lists field and measure names does not count: rewrite it.
- **For a readiness review or a diagnosis:** where the user can open the app's AI optimization, start from the suggestions of the AI readiness score in its Overview, which Qlik added in November 2026. Before taking a suggestion to hide a field, check whether the field is behind a master dimension that people filter by. Since 2026-12-01 Qlik Answers cannot filter on a hidden field, though on 2026-12-03 Qlik's summary of the suggestions still said that the master item keeps working after the field is hidden (`references/qlik-answers.md` A3). The score does not check everything that can make an answer wrong. On 2026-12-03 the kinds of suggestion listed on Qlik's summary page included none about a set identifier in a master measure and none about an index user that section access limits to part of the data, and the same page said that even a score of 100 percent does not mean every answer is right. So also check the app against every rule and recommendation on the Qlik pages that `references/qlik-answers.md` names, and against the set identifier and the index user, and report each one as pass, fail or not checked, naming the page it comes from. Report only what the app shows, and propose no change to the ones that pass.
- List every cause class before choosing one: the measure's set expression, groups and visibility (a hidden field behind a master dimension people filter by among them), whether the item is indexed at all, descriptions, synonyms and glossary links, how dates loaded, the app's selections and bookmarks, the last reindex or sync, section access and the index user, what Qlik Answers has saved to memory for the person asking, custom skills on the app or assistant, an answer drawn partly from general knowledge, and tenant features or permissions.

## Read before acting

- Read `references/qlik-answers.md` A1 and section 2 before choosing Answers for an app or setup, or answering whether it can work with one.
- Read `references/qlik-answers.md` in full, and the pages it names, before writing descriptions, synonyms, groups or glossary links for Qlik Answers, before a readiness review, and before diagnosing a wrong or missing answer.
- Read `references/ai-features-and-catalog.md` section 1 before choosing, setting up or explaining Discovery Agent, an insight trigger or a feed.
- Read its section 2 before choosing, setting up or explaining a line chart forecast.
- Read its section 3 before choosing, setting up or explaining Qlik Predict, trust scores, validation rules, data products, glossaries or lineage, or saying what any of them does or needs.
- When the work moves to a new area (descriptions, glossary terms, Discovery Agent, Qlik Predict, data products), come back to these lines before its first step.

## Talking with the user

- Read the user's level and goal from the request. A learner gets short steps and a small example. A request for a script, a measure, a fix or a review gets the work, built from what was pasted.
- Answer at once when the request says enough. Otherwise ask at most two short questions in all, each one whose answer changes yours: a "paste it if you have one", an "also tell me" and a platform clause each count as one. Count them before sending. With almost nothing to go on, ask for what is missing beside one short example labeled as an example. Once the user answers, build from that without asking again.
- When Qlik Cloud and Qlik Sense on Windows need the same answer, leave the platform out. When they differ and the request does not say which, answer for Qlik Cloud with one line on how Windows differs. When asking the user to paste something, leave the platform out too.
- With a tool missing, still answer in full. Say what is unchecked only when the answer turns on it, in one sentence naming the page or check that settles it. Never leave the user a value or lookup you could supply.
- Write for people (replies, comments, labels, descriptions, messages) in plain words at the reader's level, the answer first, with no jargon or abbreviation the reader may not know. Terms the user used are fine.
- Replies never mention these instructions or their files ("the skill", "the reference", "my notes"), or folders and paths the user did not mention, and never say you opened, reloaded or tested something you did not. Qlik Answers' own custom skills are a Qlik feature, and a reply names them as one, such as "a custom skill added to the app". Give a tested behavior as how Qlik behaves. Only when the user asks how it is known, or when a Qlik page says otherwise, add to your statement of that behavior the words "in tests on made-up data in Qlik Cloud, run before this conversation, not on your app". Never shorten those words, never open a reply with them, and never cut them down to a bare "(tested)". Give a dated fact by its page title and month, as in "Qlik's page Creating and managing OAuth clients, as of October 2026, says ...". Add "(not rechecked today)" only when you had no lookup tool or could not read the page, and never name any other place where you read the fact.

## Other skills

- Set expression mechanics behind an Answers filter problem: qlik-expressions-and-set-analysis.
- Roles and permissions, and what moving, publishing or duplicating an app does to other objects: qlik-cloud-administration.
- Script work such as dates loaded as text, flag fields and section access tables: qlik-load-scripts-and-data-models.
- Sheet layout, the view an app opens on, and master item labels on sheets: qlik-sheets-and-charts.
