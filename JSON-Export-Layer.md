##   **Purpose**

The JSON layer converts the session's event list into a machine-readable document. It reads from EventSource, TelemetryEvent, EventType and SessionMetadata, and produces a JSON document containing a schema version key followed by six top-level objects in a fixed order: session, compilation, execution, code, gui and events. The document is assembled at session end and returned as a string.
## How it uses the Builder Pattern
The serialiser holds a list of SectionBuilder implementations, namely SessionJsonBuilder, CompilationJsonBuilder, ExecutionJsonBuilder, CodeJsonBuilder and EventsJsonBuilder. Each builder takes the same EventSource and returns its own named section. Each builder covers one section and one set of calculations, so compile_success_rate is derived in CompilationJsonBuilder. The serialiser acts as the director: it holds the contract's key order and the six objects, and every value comes from a builder rather than being calculated in the serialiser itself. The builders have no references to each other or to the serialiser, which keeps the calculation of a section separate from the assembly of the document. Adding a seventh object requires one new class and one new entry in the list, with no change to the serialising logic.

<img width="1324" height="600" alt="image" src="https://github.com/user-attachments/assets/cd84bf88-0afc-4859-a371-367b0da55f5d" />

**The builder interface:**

```
public interface SectionBuilder {

    String sectionName();
    Map<String, Object> build(EventSource source);
}
```


**The director holds the order:**

```
private final List<SectionBuilder> sections = Arrays.asList(
        new SessionJsonBuilder(),
        new CompilationJsonBuilder(),
        new ExecutionJsonBuilder(),
        new CodeJsonBuilder(),
        new EventsJsonBuilder());
}
```


**The director assembles step by step:**

```
for (SectionBuilder section : sections) {
    Map<String, Object> sectionData = section.build(source);
    if ("events".equals(section.sectionName())) {
        if (editorActivity != null) {
            Map<String, Object> gui = new HashMap<>();
            gui.put("editorActivity", editorActivity);
            json.put("gui", gui);
        }
        json.put("events", sectionData.get("events"));
    } else {
        json.put(section.sectionName(), sectionData);
    }
}
```

## **Class and Function Responsibilities**

### TelemetryJsonSerialiser
| Member | Responsibility |
| --- | --- |
| sections | Holds the five SectionBuilder instances in contract order. The order of this list determines the key order of the output document. |
| serialise(EventSource) | Entry point that takes only an event source. Passes a null editor activity map to the two-argument overload. |
|serialise(EventSource, Map<String, Object>)|Builds the top-level map. Writes the schema version, then iterates the section list, calling each builder once. Inserts the gui object before the events section and unwraps the events list from the map the builder returns.|
|buildGui(Map<String, Object>) | Returns a map holding the editor activity data under one key. Substitutes an empty map when the caller passes null.|
|serialise(Map<String, Object>) | Converts the assembled map into formatted JSON text. Delegates to appendValue at indentation zero.|
|appendValue(StringBuilder, Object, int) |Dispatches on the runtime type of a value: null, string, number, boolean, map or list. Throws IllegalArgumentException for any other type. |
| appendObject(StringBuilder, Map<?, ?>, int)|Writes a JSON object with one key per line, comma separated, and closing indentation. Handles the empty map case without a trailing newline. |
| appendArray(StringBuilder, List<?>, int)|Writes a JSON array with one element per line, comma separated, and closing indentation. Handles the empty list case. |
|appendString(StringBuilder, String) |Writes a quoted string, escaping quotes, backslashes, the six named control characters, and any character below 0x20 as a unicode escape. |
|appendIndentation(StringBuilder, int) | Writes one space per indentation level.|

### SectionBuilder
| Member| Responsibility|
| --- | --- |
| sectionName()|Returns the top-level key this builder contributes, as a lowercase string matching the contract. |
| build(EventSource)|Returns the section content as a map. Called once per serialise, with the same source every time. |

### SessionJsonBuilder
| Member | Responsibility |
| --- | --- |
| sectionName()|Returns the session key. |
|build(EventSource) | Reads the session metadata and produces the session object: session ID, user ID placeholder, start and end timestamps, and duration in seconds. Clamps a negative elapsed time to zero.|

### ExecutionJsonBuilder
| Member | Responsibility |
| --- | --- |
|sectionName() | Returns the execution key.|
|build(EventSource) | Counts execution events, splits them into runs with and without exceptions, and computes the compile to run ratio.|
|calculateCompileToRunRatio(int, int) |Divides total compiles by total invocations and rounds to four places. Returns zero when there are no invocations. |

### CodeJsonBuilder
| Member | Responsibility |
| --- | --- |
|sectionName() |Returns the code key. |
| build(EventSource)|Counts class created, deleted and modified events, and collects the distinct class names seen across those events. |

### EventsJsonBuilder
| Member | Responsibility |
| --- | --- |
|sectionName() | Returns the events key.|
| build(EventSource)|Serialises the event list into a list of maps, one per event, each carrying the event type as lowercase text, the timestamp, the session offset and the event's data map. Returns the list wrapped under the events key. |

