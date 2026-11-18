## Reporting and Analytics Section

Keshav Maharaj (816044435)

Summary:
This part of the plugin turns the telemetry events collected during a BlueJ session into a two paged  PDF report.

Design pattern: Façade, ReportDataBuilder hides five aggregators and the EditorActivity parsing. The PdfReportGenerator and JsonReportGenerator never interact with the aggregators.


## Diagram 1: Metric Calculation 

<img width="1100" height="600" alt="image" src="https://github.com/user-attachments/assets/65eb0d67-b4e9-49f3-a2ed-b924c8373e60" />



## Class Breakdown:
 
| Class | Responsibilities |
| --- | --- |
| ActiveIdleTimeAggregator.java | It records gabs between each pair of consecutive events. A gap of 60 000ms or less counts as active time and a longer gap counts as idle time  |
| ClassTimelineAggregator.java | Creates a timeline of classes created modified and deleted events and the returns the different actions for the different class events |
| CompileSuccessAggregator.java | Counts the total number of compiles and how many of them passed then returns the proportion that passes. It returns zero when there is no compiles |
| CompileToRunRatioAggregator.java | Works out how many compiles the student did for every program run. It returns zero when the program was never run  |
| ErrorFrequencyAggregator.java | Counts how many times each type of compile error occurs and formats it to fit within the pdf |
| EditorActivity.java | Reads the raw editor activity data recorded by the tracker and turns it into simple values the report can use such as time and characters typed, deleted, pasted, idle time and the number of edits. It also works out the total active editing time and the typing speed. If no data exists it records that nothing was recorded |
| ReportData.java | Compiles all the final result data the report needs in to one location so the charts and table only read from this class. It is read only once created and works out the failed compile count from the totals. It counts as empty if there were no events or data |
| ReportDataBuilder.java| It reads the events and session details from the source, runs all the aggregators and compiles all the results into one report data object. It can also take the editor activity data an extra input and if none is given the report builds without it |
| TimeFormatter.java| Turns a duration in milliseconds into a readable format of minutes and seconds |



