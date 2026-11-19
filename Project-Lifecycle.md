# System Flow and Lifecycle

## 1. Purpose

This project is a BlueJ plugin that watches what happens in a BlueJ session,
stores the activity, and creates reports when the session ends.

It records:

- compiling
- running or invoking methods
- class creation, deletion, and renaming
- approximate activity and idle time
- visible Java-editor text-length changes

It does not store source code or individual key presses. The plugin does not send data to a server or use a database. It keeps events in
memory during the session and writes files only at the end.

## 2. Main components

The system has three main layers:

1. **BlueJ connection**
   - `TelemetryExtension` starts and stops the plugin.
   - `BlueJApiAdapter` translates BlueJ callbacks into telemetry.
   - `BlueJEditorActivityTracker` polls visible Java editors.

2. **Telemetry storage**
   - `BufferedEventSink` stores events in memory.
   - `TelemetryEvent` represents one timestamped activity.
   - `SessionMetadata` stores the session ID and start/end times.

3. **Analysis and reports**
   - `ReportDataBuilder` calculates the report totals.
   - `JsonReportGenerator` creates the calculated JSON report.
   - `PdfReportGenerator` creates the human-readable PDF report.
   - `TelemetryJsonSerialiser` converts raw data and report data to JSON.

## 3. Session lifecycle

### 3.1 When BlueJ starts the plugin

When BlueJ loads the plugin JAR, it checks whether the BlueJ extension API is
compatible. The plugin requires extension API major version 3 or higher.

BlueJ then calls `TelemetryExtension.startup(BlueJ)`. Startup:

1. records the session start time
2. creates a session ID such as `session-1700000000000`
3. creates in-memory session metadata
4. creates the event sink
5. creates listeners for compile, execution, class, and interaction events
6. registers those listeners with BlueJ
7. remembers the open project directory
8. starts the editor text-length tracker.

The plugin now uses two collection channels:

- **Push channel:** BlueJ calls the plugin when compile, execution, or class
  events occur.
- **Polling channel:** the plugin checks visible Java editors every 250 ms.

### 3.2 During the session

#### Compile events

When a compilation starts or finishes:

1. BlueJ calls a compile callback.
2. `BlueJApiAdapter` passes the information to `CompileEventListener`.
3. the listener creates `COMPILE_START` or `COMPILE_FINISH` events.
4. the event sink stores a copy of each event in memory.

A successful compile is a compile that produces no compile failure. Errors are
stored with the associated compile-finish event.

#### Execution events

When a method invocation finishes:

1. BlueJ calls `invocationFinished(...)`.
2. the adapter records the class name.
3. it records whether the invocation ended with an exception.
4. it creates an `EXECUTION` event.

#### Class events

The plugin records:

- `CLASS_DELETED` when a class is removed
- `CLASS_RENAMED` when a class is renamed
- `CLASS_CREATED` when a successful compile suggests that a new class appeared.

The adapter first scans existing Java source filenames at startup or when it
first discovers a project. It uses this baseline to infer which classes were
newly created. It does not receive a direct public "class was created" callback
in every situation.

#### Interaction events

Compile, execution, and class callbacks also produce activity events. These
events are used as observed activity points.

The plugin does not capture exact keystrokes or source edits directly.

### 3.3 Editor text-length polling

Every 250 ms, `BlueJEditorActivityTracker` checks each visible Java editor.
It records:

- class name
- text length
- wall-clock time.

It does not store editor source text or individual keystrokes.

For each class, the tracker compares the current text length with the previous
text-length sample.

## 4. Typing Interaction Metric

| Text-length change | Classification |
| --- | --- |
| Increase greater than 20 characters | Paste |
| Increase between 1 and 20 characters | Typing |
| No change | Idle |
| Decrease | Deletion |

Important details:

- typing is an estimate, not confirmed keyboard typing
- a paste, auto-completion, or template may also increase the text length
- paste is any increase above 20 characters
- deletion records the absolute number of characters removed
- after 2 seconds of no text-length change, the tracker creates an idle segment
- the tracker is stopped at session end and any open segment is closed.

The editor result is separate from the event-gap active/idle calculation.

## 5. Session end

BlueJ calls `TelemetryExtension.terminate()` when it closes or unloads the
extension. Terminate follows this order:

1. unregister compile, execution, and class listeners
2. stop editor polling
3. close any open editor activity segments
4. create the final session end timestamp
5. update the session metadata
6. find the BlueJ project directory
7. write the raw telemetry JSON
8. calculate report metrics
9. write the calculated JSON report
10. write the PDF report.

The project directory is found from the editor tracker first or from the
BlueJ API adapter as a fallback. If no project directory is found, reports
cannot be placed and no report files are written.

## 6. Raw telemetry JSON

The raw telemetry file is written to:

```text
<BlueJ project root>/.telemetry/telemetry_<session-id>.json
```

It contains:

- session ID
- student/user placeholder, normally `"unknown"`
- start time
- end time
- session duration
- all telemetry events
- editor activity, if editor sampling produced data.

A simplified raw JSON structure is:

```json
{
  "session": {
    "session_id": "session-1700000000000",
    "user_id": "unknown",
    "start_time": 1700000000000,
    "end_time": 1700003600000
  },
  "gui": {
    "editorActivity": {
      "segments": []
    }
  },
  "events": [
    {
      "type": "COMPILE_FINISH",
      "timestampMs": 1700000100000,
      "sessionOffsetMs": 100000,
      "data": {}
    }
  ]
}
```

The raw file is an audit-style record. It is not the same as the calculated
JSON report.

## 7. Active and idle time

There are two related activity calculations.

### Event-gap active/idle time

The plugin compares the time between consecutive telemetry events:

- gap greater than 60 seconds: counted as idle
- gap equal to or less than 60 seconds: counted as active.

For the report summary, idle time is calculated as:

```text
idle time = session duration - active time
```

Active time is limited to the session duration. This prevents the report from
showing negative or impossible idle values.

This is an estimate based on observed events, not proof that the student was
physically idle.

### Editor idle time

The editor tracker separately records no-change periods after 2 seconds.
Those totals are included in the editor activity section of the live JSON and
PDF reports.

## 8. Calculated JSON report

The JSON report is written to:

```text
<BlueJ project root>/json_reports/report_<session-id>.json
```

It contains:

- session ID, student placeholder, start/end times, and duration
- event count
- compile totals and success rate
- failed compile count
- error frequencies
- execution count
- compile-to-run ratio
- active and idle time
- class timeline
- editor activity totals when available.

The editor activity section contains fields such as:

- `available`
- `typingMs`
- `typingChars`
- `deletionMs`
- `deletionChars`
- `pasteMs`
- `pasteCount`
- `activeMs`
- `idleMs`
- `longestIdleMs`
- `editCount`
- `typingSpeedCharsPerMinute`.

If editor sampling is not available, `available` is `false` and its numeric
values are zero.

## 9. PDF report

The PDF report is written to:

```text
<BlueJ project root>/pdf_reports/report_<session-id>.pdf
```

It is an A4, two-page report:

**Page 1**

- BlueJ telemetry title and session ID
- compile summary sentence
- compile pass/fail chart
- error-frequency chart
- editor activity chart.

**Page 2**

- compile summary table
- editor activity table
- most frequent errors table
- class timeline.

JFreeChart creates temporary PNG charts, and OpenPDF writes the final PDF.
Chart temporary files are deleted after insertion. If one chart cannot be
created, the PDF can still be generated and the failed chart is replaced with
a warning.

## 10. PDF and JSON linkage

The PDF and calculated JSON should be viewed as two presentations of the same
session metrics:

```text
Raw events
  -> ReportDataBuilder
  -> JSON report values
  -> PDF text and charts
```

Both use the same `ReportData` object, so compile totals, error frequencies,
active/idle time, class timeline, and editor totals are calculated once and
then represented in both formats.

The raw JSON is the source record. The calculated JSON is the summarized
analysis. The PDF is a readable report of the same analysis.

File linkage example:

```text
.telemetry/telemetry_session-1700000000000.json
        |
        +-> json_reports/report_session-1700000000000.json
        |
        +-> pdf_reports/report_session-1700000000000.pdf
```

## 11. Limitations

`TelemetryJsonReader` can read the raw JSON and rebuild in-memory events. This
allows the JSON and PDF report generators to be used again from a saved raw
telemetry file.

The reader restores session metadata and events. It does not restore
`gui.editorActivity` into the normal report aggregation path. As a result,
regeneration can recover event-based metrics but may not recover editor
activity totals unless that activity map is supplied again.

Current limitations include:

- no project open/close or editor open/close events are actively created
- class creation is inferred rather than directly observed
- compile activity is used as an editing proxy
- text-length changes are only estimates
- the student ID remains the placeholder `"unknown"`
- reports depend on finding a project directory.