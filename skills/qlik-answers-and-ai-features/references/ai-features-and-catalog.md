# Discovery Agent, the line chart forecast, Qlik Predict and the catalog: dated findings and pointers

The facts in this file change often. Sections 1 and 2 carry findings as Qlik's pages stated them on the date each finding gives. They are written out here because answers went wrong on exactly these points when the page was not read as far as the section that holds them. Section 3 holds pointers: each names an area and the page that settles it. When a lookup tool is there, open the page and read the section to its end. When the page and this file disagree, follow the page and tell the user what changed since the date the finding gives. Qlik Cloud help pages on help.qlik.com fetched on 2026-10-30 showed "Last updated: 10/29/2026" or "Last updated: 10/30/2026", the same dates whatever their subject, which likely marks a site rebuild rather than a change to the text, so the last-verified date is the one that counts.

Examples use a made-up tea house chain. Names, places and values in them are made up: use the user's own, never the example's.

All addresses start with `https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/`, written below as `.../`.

Before answering that one of these features cannot do something, read its page and What's new in Qlik Cloud, fetching What's new at its address ending in `.md` first, and its feed if that fails (section 3's last row). Check first whether a feature built into Qlik Cloud meets the need. That is where to start, not a rule to use it: when a feature that takes more to set up than the built-in one, or a tool outside Qlik, fits the need better, tell the user so and say why.

## 1. Discovery Agent

- **When.** Before advising on Discovery Agent, insight triggers or feeds, before saying a trigger will work for an app, and when a trigger shows nothing.
- **Requirements (as of 2026-10-30).** "The Qlik Cloud tenant needs to have cross-region inference turned on in order for Discovery Agent to be available." "Discovery Agent tenant-level permissions are turned off by default in the default permissions", so an administrator either turns them on there or assigns them through a custom role. Working with triggers and feeds also needs the right space permissions. Exploring insights in Qlik Answers also needs Answers capacity, Answers activated, and the app made available in Answers. Not supported in Qlik Cloud Government.
- **Section access.** "Insight triggers are not available for applications that use section access. Likewise, applications that use section access cannot generate insights in feeds." Also "The Discovery Agent does not support fine-grained access control": triggers and feeds follow space membership. Qlik Answers, by contrast, applies each asker's section access (`references/qlik-answers.md` A1). When a request joins the two, say the conflict first, then offer designs, such as an app without section access for each audience, or another way to send alerts.
- **What a trigger needs.** A time dimension that "Must contain valid dates or time stamps" (some missing points are allowed, but "insight calculation fails if too many data points are missing"). A measure that is a master measure or an aggregation of a field. "Master dimensions are not supported when defining insight triggers, neither for the time dimension nor breakdown dimensions."
- **Data minimums.** Data points needed at the trigger's aggregation period:

  | Insight type | Year, quarter, month or week | Day |
  |---|---|---|
  | Spike detection | 4 | 7 |
  | Record high or record low | 4 | 7 |
  | Above model or below model | 4 | 7 |
  | Change in trend | 20 | 20 |
  | Change in baseline | 20 | 20 |

  The page also lists maximums (50 points for year, quarter, month or week, 365 for day) without saying what happens above them: say so rather than guess. "current and future time periods are not considered when aggregated insights are calculated", so the current week, month or year never counts until it has ended.
- **When insights are calculated.** "Each time the data in an application changes, up to once per day". On the first data update after a trigger is created, insights are calculated "on data going back seven data points". Later updates calculate only the new points.
- **Guardrails.** 50 insight triggers per app (active and inactive), 3 breakdown dimensions per trigger, 50 values per breakdown dimension, 200 insight triggers per tenant. Discovery Agent "is available in English only". Feed insights "expire and are deleted after 90 days."
- **App events.** Publishing to a managed space, duplicating an app, and exporting it then importing it back all mean the insight triggers "must be created again". Moving an app between spaces preserves them.
- **Counting example** (plain words, for an app developer at a made-up tea house chain, with the user's own measure and dates in their place):
  > "Our quarterly trigger on Takeaway Orders has never shown a change in baseline."
  >
  > The app holds orders from January 2025 to mid-November 2026, and the current quarter does not count until it ends, so the trigger has 7 completed quarters. Spikes and record highs need 4, so they work. A change in baseline needs 20, so a quarterly trigger cannot show one for years. A monthly trigger on the same measure has 22 completed months, enough for every insight type and under the 50 the page lists for months.
- **Pages.**
  - Discovery Agent, sections "Requirements" and "Discovery Agent capacities and limitations". `.../DiscoveryAgent/discovery-agent.htm`.
  - Working with Discovery Agent insight triggers, sections "Time series", "Time periods", "When are insights generated?" and "Scenarios for moving, publishing, and duplication". `.../DiscoveryAgent/insight-triggers.htm`.
  - Administering Discovery Agent, sections "Activating Discovery Agent" and "Discovery Agent permissions". `.../DiscoveryAgent/discovery-agent-admin.htm`.
  - Last updated 10/30/2026 on each. Last verified 2026-10-30.

## 2. The line chart's time series forecast

- **When.** Before offering the forecast, choosing its method, or explaining why the Forecast option does not show.
- **Requirements (as of 2026-10-30).** The Forecast toggle appears in the measure's properties only with "A numerical or time dimension", "One measure and one dimension", and "The dimension axis must be continuous." It is not enabled for drilldown dimensions or for charts with more than one dimension, and with several measures only one can forecast. "Forecast only works when default sorting is in place." It "is not available if any of the dimensions or measures in the line chart use a show condition."
- **Minimums and size.** "OLS requires at least 2 datapoints. SSA requires at least 6 datapoints." Unlike the insight triggers page, the forecast page names no rule that leaves out the current period. Qlik advises against more than 5000 points for performance, with a calculation condition so the chart shows once selections reduce the data.
- **Methods.** OLS "is good for when the user wants to see the linear trend of their data", using all points with no allowance for noise or outliers, and it works with irregular time sampling. SSA identifies "noise and seasonality as well as trend", is "the best option to forecast trends with cyclical or oscillatory behavior", draws a confidence band, and returns an error when the data is too irregularly sampled.
- **Other limits.** Forecast values do not appear in View data or in an Excel download. The forecast does not show in the mobile app offline, nor in Qlik Sense on Windows after an export and import.
- **Against Qlik Predict.** Predict's time series experiments add other drivers (historical features and known future values) and separate predictions for each group, such as each tea house (section 3).
- **Against a predictive question in Qlik Answers.** Since November 2026 a user can ask Qlik Answers to forecast a value with its range, classify records, flag anomalies or group records into segments from an app's data, and the answer notes that the model it trained is temporary (as of 2026-12-03). That suits a quick answer in a chat. The line chart forecast suits a trend shown on a sheet.
- **Pages.** Time series forecasting with the line chart, sections "Requirements and properties behavior", "OLS and SSA methods" and "Time series forecast limitations". `.../Visualizations/LineChart/timeseries-forecast.htm`. Last updated 10/30/2026. Last verified 2026-10-30.

## 3. Pointers: areas to read on the page

Each names an area and the page that settles it. Read the page for the finding. Last updated 10/30/2026 on each, last verified 2026-10-30, unless the row says otherwise.

- **What each feature is for** (as of 2026-10-30, from the pages below). Discovery Agent: an app developer defines insight triggers on a measure over time, and users get trend and anomaly insights in a feed. Qlik Predict: automated machine learning that trains on historical catalog data to predict a target column, with classification, regression and time series experiments. The line chart forecast: extends one measure's trend inside the chart. Qlik Trust Score: a quality score for a dataset or a data product, built from several dimensions. Data products: packages of related catalog datasets that can carry a semantic model for apps to consume.
- **Creating, editing or removing an insight trigger, and its options.** Creating insight triggers, `.../DiscoveryAgent/insight-triggers-create.htm`. Managing insight triggers, `.../DiscoveryAgent/insight-triggers-manage.htm`.
- **Cross-region inference: which features need it, and how a tenant administrator turns it on or off.** Enabling cross-region inference. `.../Admin/cross-region-data-processing.htm`.
- **Qlik Predict: experiment types, what a training dataset and its target need, and how predictions reach apps.** Machine learning with Qlik Predict, `.../AutoML/home-automl.htm`. Defining machine learning questions, `.../AutoML/machine-learning-framework.htm`.
- **Before recommending Qlik Predict for a dataset: its rows against its feature columns.** As of 2026-10-31 the page says "Overfitting tends to happen when there are too many features relative to the number of data points available.", "It is generally better to use a smaller number of features in the model." and "A larger volume of data tends to produce more reliable models." So weigh how many rows the training data holds against how many feature columns it would use, and say plainly when there are too few rows for them, since such a model "might not be good at generalizing to data outside of what was used in the training". Then give the ways the page points to: fewer features (it suggests excluding a column that mostly holds one value, holds highly unique values or is mostly null, and one that carries the same information as another), or more rows, new or historical. Getting your dataset ready for training, sections "Is more data better?", "Remove unreliable features" and "Address correlated features". `.../AutoML/dataset-preparation.htm`. Last updated 10/30/2026, last verified 2026-10-31.
- **Qlik Predict time series forecasting with groups and outside features, against the line chart forecast.** Working with multivariate time series forecasting. `.../AutoML/machine-learning-framework-time-series.htm`.
- **Machine learning started from Qlik Answers.** Working with machine learning in Qlik Answers. `.../QlikAnswers/predict-agent.htm`.
- **Predictive questions asked in a Qlik Answers chat.** Qlik's page Answering questions with Qlik Answers settles these in its section "Answering questions using advanced analytics", at `.../QlikAnswers/answering-questions-qlik-answers.htm`. It showed "Last updated: 2026-12-02" when this row was last checked against it, on 2026-12-03.
- **Qlik Trust Score: its dimensions, what feeds each, which can be turned off, and what it needs before it shows.** Qlik Trust Score. `.../DataIntegration/DataProducts/Qlik-Trust-score.htm`.
- **Validation rules: how they are written, applied to datasets and turned off.** Working with validation rules. `.../DataIntegration/DataProducts/Working-with-validation-rules.htm`.
- **Data quality work through Qlik Answers.** Managing data quality with Qlik Answers. `.../QlikAnswers/data-quality-agent.htm`.
- **Data products: what they hold, which subscriptions include them, and how apps consume them.** Working with data products. `.../DataIntegration/DataProducts/Data-products.htm`.
- **Semantic models in data products, and how an app uses one.** Semantic models in data products. `.../DataIntegration/DataProducts/semantic-models-in-data-products.htm`.
- **Data products through Qlik Answers.** Managing data products with Qlik Answers. `.../QlikAnswers/data-product-agent.htm`.
- **Business glossaries: terms, categories, term states and who may verify a term.** Working with business glossaries. `.../Catalog/BusinessGlossary/Working-business-glossaries.htm`.
- **Links to master items and to dataset fields.** Linking terms to master items, `.../Catalog/BusinessGlossary/business-glossaries-master-items.htm`. Linking dataset fields to business glossary terms, `.../Catalog/BusinessGlossary/linking-dataset-fields-glossary-terms.htm`.
- **Business glossaries through Qlik Answers.** Managing business glossaries with Qlik Answers. `.../QlikAnswers/glossary-agent.htm`.
- **Before a change others depend on: lineage looks upstream, impact analysis downstream.** As of 2026-10-30 the page says "Impact analysis shows a downstream view of a data element's dependencies", while lineage traces a field or dataset back to its source. Working with lineage and impact analysis in Analytics. `.../Catalog/work-with-lineage-impact-analysis.htm`.
- **Which editions and subscriptions include each feature.** The feature's own page, several of which open with a subscription note, and the feature's administration page where one exists (Administering Discovery Agent, Deploying and administering Qlik Answers).
- **Recent changes to any of these.** What's new in Qlik Cloud. `.../Introduction/saas-change-log.htm`. A fetch of that address shows none of its entries. The same address ending in `.md` holds every entry with its date, about one megabyte of text with the newest entries near the top, so fetch that copy first and search it for the feature's name. Its feed, the `.htm` address with `.rss` added, also works, with every entry and its date in about 2.7 megabytes. The page shows no "Last updated" date. This row was last checked on 2026-12-09.
