# Scripts others rely on

Read this before you comment a script that someone else will maintain, hand a script over, change a script or a file that other people or apps rely on, take rows out of what users see, move a block of script into a file that several apps share, set a script up to run unchanged in more than one kind of space, or write to an app's owner, a colleague or another team about a script. Section 1 is about comments, section 2 about a handover, section 3 about which copy of a script to change, section 4 about changing what others rely on, section 5 about shared script files and a setup for each kind of space, and section 6 about writing to the people around a script.

Each part of this file is recommended practice, with its reason and with when another choice fits, and where the owner or the team already has a way of doing something, theirs comes first. Where this file says what Qlik does, that statement was tested in Qlik Cloud on made-up data or comes from the Qlik page that the statement names, and it holds for the case that was tested.

## 1. Comments for the next maintainer

A comment in a script is written for people, most of all for whoever maintains the script next. That person often knows less about Qlik than the script's author and reads it without the conversations that shaped it, so a comment helps them most when it says, in words they know, what a block is for and why it is written the way it is. The reason matters most where a change would break something that the code does not show, such as an order of two loads that has to stay, a value that comes from a business rule, or a field that another app reads. A comment that only repeats its line gives them nothing they could not read in the line itself.

The comments in the main file's examples, apart from the one in its last part, explain the engine to you, and they are not this kind of comment. In a user's script, write what the next maintainer needs, with no script terms they might not know: "Keeps only the latest inspection of each hive" rather than a description of the list that NOT Exists() reads.

Follow the owner's way of commenting where there is one, such as a block of comments at the head of the script, a dated line for each change or a ticket number, even when another way seems better, since the next maintainer will look for it. Teams differ here, and each way has its reason. One team keeps comments as lasting statements of fact, with no names and no record of the choices turned down, so that a comment stays true for as long as its code does. Another gives each change a dated line that says what changed and why, so that the history sits beside the code. A third keeps the reasons and takes out names and history before a handover, as section 2 describes. With no convention to follow, write a short comment above each block, and leave out banner blocks, people's names and change history, which go out of date and mislead someone who reads the script later.

The two lines below set the same variable, the first with a comment that states a lasting fact and the second in the form for an owner who dates each change:

```
SET vMinRestDays = 14;   // Hives rest at least 14 days between two treatments, under the cooperative's rules.
SET vMinRestDays = 14;   // 2026-11-04: the rest period was raised from 10 days to 14 to match the new treatment rules.
```

In a comment or a note that will outlive the current version of a script, point to a place by its section in the data load editor rather than by a line number, since line numbers move with every change. A review of one version still names the file and the line of each finding, as `references/checking-and-reviews.md` section 7 says. An app that goes out with known problems can list them in a comment at the start of the script, each with the version expected to fix it, so that whoever opens the script finds them first.

## 2. A handover

When a script passes to someone else to maintain, such as the owner's own developer, prepare it in a new version, such as 3.1 saved from 3.0, and change only its comments in that version. In the comments of the new version, take out people's names, the change history, designs that were dropped and mentions of the tools used to write the script, and keep, in plain words, every reason that still holds. Leave the code as it is, even where it could be tidier, so that the next step can show that nothing but the comments changed. Then compare the two versions line by line, and show that only comments and the version label differ. That comparison lets the new maintainer trust that the logic is the logic that ran before the handover. A script that you go on maintaining yourself does not need this pass.

Before a handover or a move to production, two more questions are worth asking. First, ask the owner whether the real data holds the patterns that pass on a small sample and break at volume, which `references/checking-and-reviews.md` section 8 lists. Second, when you list what the script assumes, list as assumptions only the choices that nobody asked for and that change what users see. For each derived field and each rule, ask whether the request, a written rule or the grain of its table calls for it, or whether it invents a meaning or only guards against a value that might be bad. A rule taken from a published standard, such as the owner's written rules for treatments, is not an assumption. A choice that nobody asked for and that changes a figure on a sheet, such as a missing weighing time read as the time of the reload, goes on the list. Do not add a guard to the script only because a value might be bad, since the script then collects guards that nobody asked for. A review of security or of compliance looks wider than this list: `references/checking-and-reviews.md` section 7 says that a review of security reports anything that could let someone see rows that are not theirs, and it says what each finding of a review needs.

## 3. Which copy of a script to change

A script often lives in more than one place, such as in the app, in a file under version control and in a copy on someone's disk. When several people edit it, copies drifting apart is how things go wrong, so name one copy as the one that counts, and when you change it, bring every other copy into line in the same step and tell the team which copies you changed. Teams choose that copy differently, and each choice suits its setting. One team keeps the script in a file under version control and pastes it into the app. Another treats the live app as current, with a file as its starting point. A third keeps the script in Qlik Cloud as the only baseline, checks every copy against it, and keeps the version label in step with the file name. Choose the arrangement that the team can keep up. When you are asked to change a rule in a script, find out from the project's notes, or ask, which copy counts, and change that one.

A fault found in one copy is often in others, so look for the same construction in every copy and in every app built from the same template, as `references/checking-and-reviews.md` section 2 says.

## 4. Changing what others rely on

The main file's "Choices, and when to set each aside" says how to change work that others already rely on: build the new version beside the old one, keep the old one until nothing uses it, and prove the change against it. These recommended practices go with it.

**Fix in the layer you own.** When another developer's working measures break because the data changed under them, such as a new LOAD placed before the others, which is now the first to load values into a field, or a source that now sends its dates in another format, change the load so that their measures work as written, and leave the measures as they are. The main file's "What a field holds" shows why the first load into a field is where such a fix belongs. This does not fit when the measures are themselves wrong, or when the owner asks for the new form.

**Rows leave what users see only by a rule the owner agreed.** A starting view, such as the last complete month, is a flag that the sheets use to open on that month, not a WHERE that removes rows, since a WHERE removes them for every user, the owner included. Which rows each user may see is a rule for section access, which the main file's "What you cannot work out from the parts above: Qlik Cloud and section access" describes, and not a reason to delete rows. Cut rows in the script only by a rule the owner agreed to, written in the script with its reason, or when nobody, the owner included, should ever see them. When you are asked to open a sheet on the last complete month and drop the days after it, keep every row and add a flag:

```
// Every harvest stays. The flag marks the last complete month, for the sheets to open on.
If(MonthStart(HarvestedOn) = MonthStart(Today(), -1), 1, 0) AS [Last complete month]
```

In a test reload on November 24, 2026, this flag marked the 31 days of October 2026, and every row stayed. Today() in a script gives the day of the current reload by default, and Qlik's Today page says it is evaluated in universal time (UTC). In the test space, Now() in a script was in universal time too, and Today() was the whole-day part of Now(). So the flag is worked out at each reload, by the universal date. It moves to the new month only once the app reloads in that month, and a reload late on the last day of a month or early on the first, in a time zone whose date then differs from the universal date, marks the month by the universal date, which was not run. How the sheets open on the flag is for the qlik-sheets-and-charts skill, since there are several ways and the right one depends on how the app is used. Tell the owner in plain words what was kept and how the sheets open.

**A value that cannot be right is loaded as recorded and flagged.** Load it as the source gave it, flag it in a field that users can select, add a comment in the script, and tell the owner in one plain line that the source let it through. The data then shows the problem where people can see it and ask about it, which a removed or corrected value would hide. This fits an app where a wrong value is itself information, such as a weight that shows a scale needs checking. Remove, cap or replace such a value only by a rule the owner agrees to, written in the script and visible on the sheet. One form is `If(Kilos < 0, 'Check this weight', 'OK') AS [Weight check]`. In a test, it gave Check this weight for -3 and OK for 12, for 0 and for a NULL, so with a NULL weight the If() took its else branch. It also gave Check this weight for a blank cell from an inline table, which holds an empty text. So decide whether a missing weight is one to check too. `If(Len(Trim(Kilos)) = 0, 'No weight', If(Kilos < 0, 'Check this weight', 'OK'))` gave No weight for both the NULL and the blank, and the same as the first form for the rest, in the same test.

**Several spellings of one thing are one thing.** When a source writes one apiary several ways, map every spelling to one key and one name, in a mapping table that every load reading them uses. ApplyMap() matches exactly, case and spaces included, as the main file's "A field name is the wiring" says, so even out both sides first with `Upper(Trim(...))`, list the spellings that still do not match, and ask the owner only about the ones you cannot place. In a test, with `NORTH MEADOW` and `N. MEADOW` mapped to one key and `RIVER BEND` to another, `ApplyMap('ApiaryKeys', Upper(Trim(ApiaryText)), 'Unplaced')` matched " north meadow " with a space at each end, river bend, and River Bend after a tab, and left NORTH  MEADOW, with two spaces inside, as Unplaced. In tests, Trim() removed spaces, tabs, line feeds and carriage returns at either end of a text, though Qlik's Trim page names only spaces, and it did not remove a non-breaking space or a space inside the text, so a spelling with either of those needs its own row in the mapping table. A non-breaking space can instead be replaced with a plain space before Trim(): in a test, `Trim(Replace(Chr(160) & 'x', Chr(160), ' '))` gave a text of length 1, the x alone. The default, Unplaced here, is a value that users can select, so the rows that matched no spelling stay in view. Afterwards, check that each key carries one name, for example with `Max(Aggr(Count(DISTINCT ApiaryName), ApiaryKey))` in a chart, which gave 2 in a test where one key had two names, North Meadow and North meadow, and 1 where each key had one.

**When a rebuild upstream leaves some fields empty,** keep each of those fields reading from the source it was built for rather than filling it from another source, and keep the fact tables loading and linked by their keys, so that no rows are lost while those fields are empty, as `references/large-apps-and-qvds.md` section 9 says.

## 5. Shared script files and a setup for each kind of space

**A block that is already the same in several apps** can move, unchanged, into one shared script file, with a few comments on how an app includes it and how an app that must differ takes a private copy. Only apps whose own block matches it word for word include the file, so no app behaves differently and the team already knows the code. Do not write a new, fuller version with a parameter for each variation in its place. A block that differs between apps stays in each app until the owners agree on one version. Include the shared file with Must_Include, which fails the reload when the file is missing, while a plain Include of a missing file runs nothing and gives no error (`references/script-statements.md` section 7):

```
$(Must_Include=lib://Coop Common:DataFiles/ApiaryNames.qvs);
```

In a test, a Must_Include of a script file in the data files of the app's own space ran the file's statement, in a space whose name has a space in it. An include from another space, as in the line above, was not run. Qlik's Include page (last updated 2026-11-23) also lets an Include name a script by `script://` and its ID, which was not tested. It lists the roles needed in the space that holds an inserted script, and for a QVS file in a shared space that is any one of Can consume data, Can edit, Can edit data in applications, Can manage or Owner. Who may change a shared file, and which roles people hold in a space, are for the qlik-cloud-administration skill.

**One small include can set up each kind of space.** It notes where the app runs, writes one standard line to the reload log, and takes each connection name from a small inline table that holds a test name and a live name, so one script moves between spaces unchanged. The script reads the kind of space when it reloads, so an app that is moved or published to another space keeps the connections of its last reload until it reloads there, which is inferred and was not run. It suits a team that keeps a test and a live connection for each source. The include chooses connection names only, and a path to a space's data files follows a rule of its own: in an app in a shared space, a path that names that space reads its data files, and a path that starts `lib://DataFiles/` does not (`references/qlik-cloud-scripts.md` section 6). Add nothing more to the include until a real need appears. An include this small can be read in a minute and kept up by whoever comes next, while a configuration file for each space, a lookup of every space's name and checks of names at each reload make shared script harder to adopt. A setup with several environments that each have needs of their own may justify more. One way to write it, on made-up names:

```
// Where this app runs decides which connections it reads.
LET vSpaceType = GetSysAttr('spaceType');   // GetSysAttr() gives shared in a shared space, and nothing in a personal space
LET vSpaceLabel = If(Len('$(vSpaceType)') = 0, 'personal', '$(vSpaceType)');   // This gives the log line the word personal when the app is in a personal space.
LET vUse = If('$(vSpaceType)' = 'shared' or Len('$(vSpaceType)') = 0, 'InTest', 'InLive');
Settings:
LOAD Setting, $(vUse) AS Value INLINE [
Setting, InTest, InLive
vHiveConn, Hives_Test, Hives_Live
vScaleConn, Scales_Test, Scales_Live
];
// This loop gives each name in the first column its value for this kind of space.
FOR i = 0 TO NoOfRows('Settings') - 1
  LET vName = Peek('Setting', $(i), 'Settings');
  LET $(vName) = Peek('Value', $(i), 'Settings');
NEXT i
// This line in the reload log says where the app ran and which connections it read.
TRACE This app is in a $(vSpaceLabel) space and reads $(vHiveConn) and $(vScaleConn).;
DROP TABLE Settings;
```

These lines ran as printed, comments included, inline in a script in a shared space, where they set vSpaceLabel to shared, vHiveConn to Hives_Test and vScaleConn to Scales_Test and wrote "This app is in a shared space and reads Hives_Test and Scales_Test." to the log. They were not run from an included file. The include was not run in a managed space or a personal space. Qlik's GetSysAttr page (last updated 2026-11-23) says that spaceType is defined only for an app in a shared or managed space, and that an empty value in Qlik Cloud means a personal space. The value shared is the one seen in a test and the empty value is the page's, so the include compares only against those two and reads the live names for any other value. `references/qlik-cloud-scripts.md` section 6 says to write what GetSysAttr() returns in a managed space with TRACE once before a script compares against it. In Qlik Sense Client-Managed the function returns only empty values, the page says, so there this include would read the test names.

## 6. Writing to the people around a script

Whatever you write to the people around a script is read by someone with their own work to do, so write it in plain words at their level, with the point first.

**To an app's owner,** say what users can now see or do rather than what was repaired, with no field names, table names or version numbers, and keep it short. Put to the owner only the questions that the team cannot settle, and gather small adjustments into one message rather than sending each on its own. The main file's "A reload that succeeds proves little about whether the data is right" shows a longer message to an owner after a fix. A short message to an owner could read: "The Harvests sheet now opens on last month. Every earlier month is still there when you choose it, and so are the days since the month ended."

**To a colleague who maintains the app,** first find out who built each object you are writing about, from the sheet owners and from who published the app, unless one person built the whole app, and word the note so that it does not blame them for work older than theirs. When you added your work beside theirs rather than changing it, tell them in the note what you set out to do, what problem you found and how you fixed it, which checks the new work passed, and that none of their objects changed, and offer to walk them through it. For example: "The kilos per hive figure counted hives with no harvest as zero, and that goes back to the app's first build. I've added a second measure for the new sheet and left yours as it is. The new one matches last season's report for all four apiaries. I'm happy to walk you through it."

**To another team,** such as the people who build the database the script reads, ask for what you need to receive, not for how to build it, and give exact logic only where the result depends on one exact rule or where the team asks for it. Name what each request is needed for, since that tells them what breaks if it is not met. Report only problems that the production data would still show, grouped by their cause with every table each one affects, and offer small fixes as suggestions for the source. Do not raise a problem with them again once it has been raised. For example: "We need, for each hive, the date its last treatment ended, counting the day the treatment ends. The treatment planning sheet needs it to show which hives can be treated next month."

## Limits

The tests behind this file's own results ran in Qlik Cloud through the reloads service on 2026-11-24, on a few rows of made-up data, in a shared space. The setup block of section 5 ran inline in a script and not from an included file. The file in the Must_Include test sat in the data files of the app's own space. The blank weight came from an inline table, and the flags were tested on dates with no time of day. No test ran in a managed space or a personal space, near midnight, or with an include named by `script://` or kept in another space. What this file says of a missing include rests on the tests of `references/script-statements.md` section 7. The recommended practices here describe ways of working, not engine behavior, and each holds where its reason holds.

## Sources

These Qlik pages, under https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/ , each showed "Last updated: 2026-11-23" when read on 2026-11-24: Scripting/DateAndTimeFunctions/today.htm, Scripting/StringFunctions/Trim.htm, Scripting/MappingFunctions/ApplyMap.htm, Scripting/InterRecordFunctions/Peek.htm, Scripting/SystemVariables/Include.htm and Scripting/SystemFunctions/GetSysAttr.htm. Scripting/DateAndTimeFunctions/monthstart.htm showed "Last updated: 2026-11-24" when read the same day.
