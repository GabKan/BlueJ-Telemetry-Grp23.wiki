## Reporting and Analytics Section

Keshav Maharaj (816044435)

### Summary

This part of the plugin turns the telemetry events collected during a BlueJ session into a two page PDF report.

---

## Diagram 1: Metric Calculation

### Design pattern

**Façade:** ReportDataBuilder, one build call hides the five aggregators and the editor activity handling.

### Benefits

- Callers use one method instead of six classes so they don't need to know which aggregators exist or what each one returns.
- An aggregator can be changed or added without touching the PDF code.
- The code can be extended easily by adding a new aggregator and a few lines in the builder.

### Code Snippets

**Snippet 1: ReportDataBuilder**

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/4ded587f-5782-4d53-a745-ca06e6bc6eb1" />

1. The builder uses the EventSource interface instead of a concrete class so it works with any source.
2. The five aggregators are created here which are the hidden subsystems.
3. Each aggregator is asked one question and returns one answer.
4. The active and idle totals come back in one map.
5. All data is merged into one ReportData object.

**Snippet 2: CompileSuccessAggregator**

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/2fd5bdf8-85cd-49c6-aacc-3147a069944a" />

1. If there were no compiles, the method returns zero straight away.
2. The pass rate is the calculation of how many compiles passed out of the total.
3. countTotal counts every finished compile event, whether it passed or failed.
4. countPassed counts only the finished compiles that passed.
5. isSuccessful reads the success value from one compile event's data, keeping that detail in one place.

**Snippet 3: EditorActivity**

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/3cc4a8d5-f237-4768-bb8f-2ec30e29ef5a" />

1. The nested maps are read one level at a time for each part of the telemetry data.
2. A flag is used so other classes can see whether any data was recorded.
3. Each total is read once so the rest of the report doesn't have to read it again.

### Class Diagram

<img width="1100" height="700" alt="image" src="https://github.com/user-attachments/assets/70a1f029-5460-43ad-b952-d2cb695b1975" />

### Class Breakdown

| Class | Responsibilities |
| --- | --- |
| ActiveIdleTimeAggregator.java | calculate(): goes through each pair of consecutive events. A gap of 60 000ms or less is added to active time and a longer gap is added to idle time. |
| ClassTimelineAggregator.java | calculate(): turns the class created,modified and deleted events into time lines actionFor: returns the right word for the event type.|
| CompileSuccessAggregator.java | calculate():returns the proportion of compiles that passed or return zero if there were no compiles. |
| CompileToRunRatioAggregator.java | calculate():  returns how many compiles the student dis for every run countRun():counts the program runs countType():counts how many events of a given type there are.|
| ErrorFrequencyAggregator.java | calculate():goes through the finished compiles and returns how many times each error type happened addErrorsFromEvent(): reads the list of errors from one compile event errorType(): gets the message of one error to use as its type cleanName(): keeps only the first line of the message, shortens very long messages addOne: adds one to the count of an error type|
| EditorActivity.java | Empty constructor: creates an object that reports no data. Constructor with a map: reads the typing, deleting, pasting and idle totals from the raw editor data.isAvailable: says whether any editor data was recorded. Getters for typing, deleting, pasting and idle: return the time, characters or counts for each activity, plus the longest idle pause and the number of edits.getActiveMs: adds typing, deleting and pasting time together.|
| ReportData.java | Constructor: stores every result the report needs Getters: return each stored result for the charts and tables to read getFailedCompiles: works out the failed compiles from the total and the passed getEditorActivity: returns the editor activity object isEmpty: true only when there are no events and no editor data.|
| ReportDataBuilder.java| Build(source): builds the report without any editor data build(source, editor activity):reads the events and session id from the source, runs every aggregator, turns the editor data into an editor activity object and merges all the results into one report object.|
| TimeFormatter.java| TimeFormat():turns milliseconds into minutes and seconds. |

### Test Breakdown

| Test Class | What it tests |
| --- | --- |
| CompileSuccessAggregatorTest.java | Checks the pass rate is worked out correctly, for example two passes out of three. Checks it returns zero when there are no events, no compiles or every compile failed, and checks the total and passed counts. |
| ErrorFrequencyAggregatorTest.java | Checks repeated errors are counted per type and passed compiles add nothing. Checks multi line messages are cut to their first line and grouped, and long messages are shortened. |
| ActiveIdleTimeAggregatorTest.java | Checks short gaps count as active and long gaps as idle. Tests the boundary at exactly 60 000ms and one over, and checks zero or one event gives zero for both. |
| CompileToRunRatioAggregatorTest.java | Checks four compiles and two runs gives the right ratio and run count, and zero when there are no runs or events. |
| ClassTimelineAggregatorTest.java | Checks created, deleted and modified events become the right timeline lines, other event types are ignored and no events gives an empty timeline. |
| EditorActivityTest.java | Checks a full editor map gives the right totals, active time and typing speed, and a missing or empty map reports no data with zeros. |
| ReportDataBuilderTest.java | Uses a fake event source to check the right rates, counts, timeline and session id. Checks an empty session gives zeros, editor data is passed through and editor data with no events is not empty. |

---

## Diagram 2: Chart Rendering

### Design pattern

**Strategy:** Strategy, ChartRender is the strategy interface implemented by three chart classes(EditorActivityBarChart,ErrorTypeBarChart,CompilePassFailPieChart).

### Benefits

- A new chart means a new class and addChart never changes.
- Each chart can be changed or tested without touching the others.
- If one chart fails the others are still drawn.
- It supports the Open/Closed principle (add charts without editing the context) and the Dependency Inversion principle (addChart depends on the interface).

### Code Snippets

**Snippet 1: ChartRenderer**

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/16e29dba-83df-4a90-981b-967cda6cd418" />

1. The interface says what every chart must do and not how, which makes the charts interchangeable.
2. Charts only receive finished report data.
3. The caller decides where the image is saved.


### Class Diagram

<img width="1100" height="700" alt="image" src="https://github.com/user-attachments/assets/6649e6d2-2de0-4dc4-a437-763c611a7138" />

### Class Breakdown

| Class | Responsibilities |
| --- | --- |
| ChartRenderer.java | render(): the contract every chart follows. It takes the report data and a location and saves the chart as an image. |
| CompilePassFailPieChart.java | render(): reads the passed and failed compile counts, builds a pie chart with passed in green and failed in red, adds a label to each slice, leaves out empty slices, shows a message if there were no compiles and saves the image. |
| ErrorTypeBarChart.java | render(): picks the six most frequent compile errors by repeatedly choosing the highest count not yet used, builds a horizontal bar chart shows a message if there were no errors and saves the image. |
| EditorActivityBarChart.java | render(): if editor data exists add the seconds spent typing, deleting, pasting and build a bar chart with a different colour for each, shows a message if nothing was recorded and saves the image. |

---

## Diagram 3: Export and Table Builders

### Design pattern

**Façade:** PdfReportGenerator. One export call hides the data building, charts, tables and the timeline.

### Benefits

- One call produces the whole report so the plugin doesn't need to know about the page layout.
- The layout can change freely, fonts, page order or table style can change inside the generator without affecting anything that calls it.
- It is safe inside BlueJ because exportQuietly logs a failure and never lets it reach the editor.
- It supports the Single Responsibility principle (table text, charts and layout are separate classes) and the Dependency Inversion principle (it uses the `EventSource` and `ChartRenderer` abstractions).

### Class Diagram

<img width="1100" height="700" alt="image" src="https://github.com/user-attachments/assets/e7420bc8-8683-46da-8653-251cb7c67875" />

### Class Breakdown

| Class | Responsibilities |
| --- | --- |
| PdfReportGenerator.java | reportFileName(): builds the report file name from the session id.<br>export(source, target): builds the report data and writes the PDF.<br>export(source, editor activity, target): does the same but also passes in the editor activity data.<br>exportQuietly(): creates the file name, exports into a folder and logs any failure instead of throwing it.<br>generate(): creates the folder, opens an A4 document and writes both pages.<br>addPageOne(): writes the title, session id, summary sentence and the three charts.<br>addPageTwo(): writes the compile summary, editor activity, most frequent errors and class timeline.<br>addTextTable(): turns lines of text into a two column table.<br>buildSummaryText(): creates the summary sentence about compiles, typing time and idle time, or says no activity was recorded.<br>addChart(): draws a chart to a temporary image, adds it to the page and logs a problem if it fails.<br>deleteQuietly(): removes the temporary image and logs a warning if it can't. |
| SummaryTableBuilder.java | build(): creates the text for the compile summary table, showing the total, passed and failed compiles and the success rate. |
| TopErrorsTableBuilder.java | build(): creates the text for the five most frequent errors by repeatedly picking the highest count not yet used. If there were no errors it adds a row saying so. |
| EditorActivityTableBuilder.java | build(): creates the text for the editor activity table with time and characters for typing, deleting, pasting, active time, idle time with the longest pause and the edits with typing speed. If nothing was recorded it says so.<br>timeText(): shows durations under a minute in seconds and longer ones in minutes and seconds. |
| ClassTimelineSection.java | build(): creates the class timeline text, shows the first 12 lines followed by how many more events there were, and shows a message if no classes were created, modified or deleted. |

### Test Breakdown

| Test Class | What it tests |
| --- | --- |
| EditorActivityTableBuilderTest.java | Checks the exact table text for a full set of editor activity and the no data message when nothing was recorded. |
| PdfReportGeneratorTest.java | Generates a PDF from sample data and checks the file exists and isn't empty. A second test passes no editor activity and checks the PDF is still created. |