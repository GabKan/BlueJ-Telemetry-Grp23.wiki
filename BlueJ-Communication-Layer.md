# BlueJ Callback Adapter and Telemetry Collection

**Name:** GABRIEL KANHAI
**Student ID:** 816044593

## Purpose

The BlueJ communication layer turns callbacks from BlueJ's extension API into the project's own telemetry events. BlueJ supplies callback objects and BlueJ-specific data. The `BlueJApiAdapter` performs this translation and delegates the work to the collector listeners.

## How it uses the Adapter pattern

The adapter isolates the rest of the telemetry pipeline from BlueJ's callback interfaces and event-object formats. It implements BlueJ's
`CompileListener`, `InvocationFinishedListener`, and `ClassListener` interfaces, so BlueJ can register it and call it directly and on each callback, the adapter extracts the information it needs, normalizes it, then delegates to the appropriate collector listener. The collector listeners create telemetry events using the shared `TelemetryEventFactory` and submit them to the shared `EventSink`. The adapter implements BlueJ's callback interfaces and delegates to concrete application-side listeners. The collector listeners do not call BlueJ and do not depend on BlueJ callback types, keeping the telemetry event construction separate from the integration boundary.

### Structural view

<img width="1367" height="823" alt="image" src="https://github.com/user-attachments/assets/62cf444d-3dc4-440a-bc6c-794b147f6956" />

## Code examples

### 1. Translate a BlueJ compile callback

`compileStarted` extracts the source filenames from BlueJ's callback, derives
class names, and forwards normalized data to the compile and interaction
listeners. It records a start event for each source file in the callback.

```java
public void compileStarted(CompileEvent event) {
    errors.clear();
    compilingClassNames.clear();
    compileInProgress = true;
    long timestampMs = System.currentTimeMillis();
    File[] files = event.getFiles();
    rememberProjectDirectory(files);

    if (files == null || files.length == 0) {
        interactionListener.onCompileStarted(
            new ArrayList<>(), timestampMs, timestampMs - sessionStartMs
        );
        recordCompileStart("unknown", timestampMs);
        return;
    }

    for (File file : files) {
        String className = getClassName(file);
        if (!compilingClassNames.contains(className)) {
            compilingClassNames.add(className);
        }
        recordCompileStart(className, timestampMs);
    }
    interactionListener.onCompileStarted(
        new ArrayList<>(compilingClassNames), timestampMs, timestampMs - sessionStartMs
    );
}
```

The adapter supplies the callback timestamp and computes the session-relative
offset. The listeners do not need to understand BlueJ's `CompileEvent` object.

### 2. Finish a compile and infer class creation

When BlueJ reports success or failure, the adapter records one completion for
the active compile. On success, any compiled class name missing from the
baseline is reported as a newly observed class.

```java
private void recordCompileFinish(boolean success) {
    if (!compileInProgress)
        return;

    compileInProgress = false;
    long timestampMs = System.currentTimeMillis();
    compileListener.onCompileFinished(
        success, errors, timestampMs, timestampMs - sessionStartMs
    );
    interactionListener.onCompileFinished(timestampMs);

    if (success) {
        for (String className : compilingClassNames) {
            if (!knownClassNames.contains(className)) {
                knownClassNames.add(className);
                classListener.onClassCreated(
                    className, timestampMs, timestampMs - sessionStartMs
                );
            }
        }
    }
    compilingClassNames.clear();
}
```

The `compileInProgress` check prevents a completion callback without a matching
start from being counted. Creation is still an inference: it means the class
was not in the baseline when its successful compile was observed.

### 3. Build and store a telemetry event

The compile listener turns normalized values into a telemetry event and sends
it to the shared event sink.

```java
public void onCompileFinished(
    boolean success,
    List<Map<String, Object>> errors,
    long timestampMs,
    long sessionOffsetMs
) {
    Map<String, Object> data = new HashMap<>();
    data.put("success", success);
    data.put("errors", new ArrayList<>(errors));
    eventSink.accept(
        eventFactory.createCompileEvent(
            EventType.COMPILE_FINISH, timestampMs, sessionOffsetMs, data
        )
    );
}
```

The event factory creates the project's stable event format. The sink stores
it without requiring the collector to call or depend on BlueJ.

## Class and function responsibilities

### `BlueJApiAdapter`

The integration boundary: it implements BlueJ callbacks, extracts useful fields, assigns callback-time timestamps and session-relative offsets, and passes normalized values to collector listeners. It also tracks the active project directory and a baseline of known class names. 

| Function | Responsibility |
| --- | --- |
| `BlueJApiAdapter(...)` | Receives the BlueJ instance, four collector listeners, and the session start time. |
| `registerEventListeners()` | Registers this object with BlueJ for compile, invocation-finished, and class callbacks. |
| `unregisterEventListeners()` | Removes those registrations during extension shutdown. |
| `rememberOpenProjectDirectory()` | Resolves the currently open project at startup and seeds the known-class baseline. |
| `rememberExistingClasses(File)` | Recursively scans Java source filenames under a project directory to establish known class names. |
| `compileStarted(CompileEvent)` | Clears per-compile state, gets source files, records `COMPILE_START` per class, and notifies the interaction listener. If BlueJ supplies no files, it records `"unknown"` as the class name. |
| `compileError(CompileEvent)` | Collects each compiler message and line number for the pending compile result. The current payload uses a `null` error code. |
| `compileWarning(CompileEvent)` | Receives BlueJ's warning callback; currently it does not add warnings to telemetry. |
| `compileSucceeded(CompileEvent)` | Finishes compile bookkeeping as successful and allows newly observed class names to be inferred as created. |
| `compileFailed(CompileEvent)` | Finishes compile bookkeeping as unsuccessful. |
| `invocationFinished(InvocationFinishedEvent)` | Captures the class name and whether the invocation exited with `EXCEPTION_EXIT`, records execution activity, then delegates execution telemetry. |
| `classRemoved(ClassEvent)` | Removes the class from the known-name list and delegates a class-deletion event and activity. |
| `classNameChanged(ClassEvent)` | Updates the known-name list and delegates the old and new names as a class-modification event and activity. |
| `classStateChanged(ClassEvent)` | Intentionally records nothing: a compilation-state change alone is not treated as a source edit. |
| `rememberProjectDirectory(File[])` | Searches upward from the first compiled file for a `package.bluej` marker and updates the project directory and class baseline. |
| `rememberClassProjectDirectory(ClassEvent)` | Resolves the project directory from a class callback's package and project. |
| `rememberExecutionProjectDirectory(InvocationFinishedEvent)` | Resolves the project directory from an invocation callback's package and project. |
| `recordCompileStart(String, long)` | Passes compile start time and session offset to `CompileEventListener`. |
| `recordCompileFinish(boolean)` | Sends the compile result and collected errors, updates interaction state, infers new classes on success, and clears the current class list. |
| `getProjectDirectory()` | Exposes the most recently resolved project directory for session export. |
| `getClassName(File)` | Derives a class name from a Java source filename by removing its final extension. |

Class creation is not received as a direct BlueJ callback here. It is inferred when a successful compile includes a class name not in the known-class baseline. Consequently, this signals a newly observed class, not necessarily proof that the source file was created during the current session.

### `CompileEventListener`

Converts normalized compile information into compile telemetry. It receives the shared `EventSink` and `TelemetryEventFactory`.

| Function | Responsibility |
| --- | --- |
| `CompileEventListener(EventSink, TelemetryEventFactory)` | Stores the event destination and factory used for emitted compile events. |
| `onCompileStarted(String, long, long)` | Creates `COMPILE_START` with the `className` payload, callback timestamp, and session offset. |
| `onCompileFinished(boolean, List, long, long)` | Creates `COMPILE_FINISH` with `success` and a copy of the compile `errors` list. |

### `ExecutionEventListener`

Converts a completed BlueJ invocation into an `EXECUTION` event. It does not measure invocation duration; the adapter timestamps callback receipt.

| Function | Responsibility |
| --- | --- |
| `ExecutionEventListener(EventSink, TelemetryEventFactory)` | Stores the event destination and factory. |
| `onExecution(String, String, long, long)` | Creates `EXECUTION` with `className` and `exception` payload values, then submits it to the sink. `exception` is `EXCEPTION_EXIT` for that exit type and otherwise `null`. |

### `InteractionEventListener`

Tracks the timing and type of callback-based activity. It creates `EDIT_ACTIVITY` for compile starts and `IDLE_PERIOD` when the gap between
tracked callbacks reaches `DEFAULT_IDLE_THRESHOLD_MS` (60 seconds). Its compile-related edit activity is a proxy for interaction, not a record of keystrokes or source changes.

| Function / state | Responsibility |
| --- | --- |
| `DEFAULT_IDLE_THRESHOLD_MS` | Sets the minimum callback gap recorded as an idle period: 60,000 milliseconds. |
| `eventSink`, `eventFactory` | Shared destination and event creator used to emit interaction events. |
| `lastActivityTimestampMs`, `lastActivityType` | Remember the previous tracked callback to calculate idle gaps and describe the surrounding activities. |
| `InteractionEventListener(EventSink, TelemetryEventFactory, long)` | Initializes the collaborators and starts the activity clock at the session start. |
| `onCompileStarted(List, long, long)` | Checks for an idle gap, then emits `EDIT_ACTIVITY` with activity source `COMPILE` and the class names. |
| `onActivity(String, long, long)` | Checks and records a possible idle gap before updating the last activity state. The specific activity event is emitted by the corresponding execution or class listener. |
| `onCompileFinished(long)` | Marks compile completion as the latest activity; it does not emit a separate interaction event. |
| `recordIdlePeriod(String, long, long)` | Emits `IDLE_PERIOD` when the threshold is met, including duration, previous activity, and resumed activity; then advances activity state. |

### `ClassEventListener`

Converts class lifecycle information into class telemetry. The adapter supplies the class names and timestamps; this listener builds the event payloads.

| Function | Responsibility |
| --- | --- |
| `ClassEventListener(EventSink, TelemetryEventFactory)` | Stores the event destination and factory. |
| `onClassCreated(String, long, long)` | Emits `CLASS_CREATED` with the new class name. |
| `onClassDeleted(String, long, long)` | Emits `CLASS_DELETED` with the removed class name. |
| `onClassRenamed(String, String, long, long)` | Emits `CLASS_MODIFIED` with both the current `className` and `oldName`. |

## Telemetry flow and limits

1. BlueJ invokes a callback on the registered adapter.
2. The adapter extracts callback values, sets `timestampMs` using the callback
   receipt time, and computes `sessionOffsetMs` from the session start.
3. It delegates to the compile, execution, interaction, or class listener.
4. The listener creates a type-appropriate `TelemetryEvent` through
   `TelemetryEventFactory` and submits it to `EventSink`.
5. In the running extension, `BufferedEventSink` retains those events in
   memory. On termination, the extension serializes the session to raw JSON
   and generates JSON and PDF reports.
