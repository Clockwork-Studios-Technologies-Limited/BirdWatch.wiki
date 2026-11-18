# BirdWatch: Code Contribution Wiki

Every numbered entry below corresponds to a contributor-attribution comment in the source under `src/main/java/com/team/telemetry/`. The numbers are documentation indexes and follow the natural order in which the code would be developed (event model, event bus, storage, session, parsing, recording, analytics, export, facade, then the BlueJ adapters). File paths identify the source files; line-number references are omitted to avoid becoming stale as comments change.

Total entries: 108. Ihsan: 45, Jibril: 32, Gabriella: 31.

## 1. Ihsan contributed this code: added the telemetry event type catalogue

**File:** `src/main/java/com/team/telemetry/core/event/EventType.java`

```java
/** Every kind of telemetry event the plugin records. */
public enum EventType {
    SESSION_STARTED(false),
    SESSION_ENDED(false),
    PROJECT_OPENED(true),
    PROJECT_CLOSED(false),
    CLASS_CREATED(true),
    CLASS_STATE_CHANGED(false),
    CLASS_RENAMED(true),
    CLASS_REMOVED(true),
    METHOD_DEFINED(false),
    EDIT(true),
    COMPILE_STARTED(true),
    COMPILE_ERROR(true),
    COMPILE_WARNING(true),
    COMPILE_SUCCEEDED(true),
    COMPILE_FAILED(true),
    EXECUTION_FINISHED(true),
    EXECUTION_EXCEPTION(true),
    EXECUTION_TERMINATED(true);
```

Declares the `EventType` enum, the complete vocabulary of things the plugin can record: session start/end, project opened/closed, class created/state-changed/renamed/removed, method defined, edits, the five compile outcomes (started, error, warning, succeeded, failed) and the three execution outcomes (finished, exception, terminated). Every other package refers to events by these constants, which is why it was written first.

## 2. Ihsan contributed this code: added the activity flag on event types

**File:** `src/main/java/com/team/telemetry/core/event/EventType.java`

```java
private final boolean activity;

EventType(boolean activity) {
    this.activity = activity;
}

/** True if this event is evidence that the student was actively working. */
public boolean isActivity() {
    return activity;
}
```

Each constant carries a boolean passed to the private constructor and exposed through `isActivity()`. It marks whether the event is evidence that the student was actively working. Session lifecycle events, `PROJECT_CLOSED`, `CLASS_STATE_CHANGED` and `METHOD_DEFINED` are `false`; edits, compiles, executions and class changes made by the user are `true`. `ActivityAnalyzer` later relies on this to separate active from idle time.

## 3. Jibril contributed this code: added the immutable telemetry event record

**File:** `src/main/java/com/team/telemetry/core/event/TelemetryEvent.java`

```java
/** Immutable, time-stamped telemetry record. */
public final class TelemetryEvent {
    private final long id;
    private final EventType type;
    private final Instant timestamp;
    private final Map<String, Object> data;

    public TelemetryEvent(long id, EventType type, Instant timestamp, Map<String, Object> data) {
        this.id = id;
        this.type = Objects.requireNonNull(type, "type");
        this.timestamp = Objects.requireNonNull(timestamp, "timestamp");
        this.data = Collections.unmodifiableMap(new LinkedHashMap<>(data == null ? Map.of() : data));
    }
```

Defines `TelemetryEvent` as a `final` class with four fields: a numeric id, the `EventType`, an `Instant` timestamp and a free-form data map. The constructor rejects a null type or timestamp and stores the data as an unmodifiable copy of a `LinkedHashMap` (a null map becomes empty), so an event cannot change after creation and keeps its keys in insertion order.

## 4. Jibril contributed this code: added event accessors and typed data lookups

**File:** `src/main/java/com/team/telemetry/core/event/TelemetryEvent.java`

```java
public long getId() { return id; }
public EventType getType() { return type; }
public Instant getTimestamp() { return timestamp; }
public Map<String, Object> getData() { return data; }

public Object get(String key) { return data.get(key); }

public String getString(String key) {
    Object v = data.get(key);
    return v == null ? null : String.valueOf(v);
}

public long getLong(String key, long defaultValue) {
    Object v = data.get(key);
    return v instanceof Number n ? n.longValue() : defaultValue;
}
```

Plain getters for id, type, timestamp and data, plus convenience lookups into the data map. `get` returns the raw value, `getString` converts any value with `String.valueOf` (or returns null when absent), and `getLong` returns the numeric value or a caller-supplied default when the key is missing or not a `Number`. The analyzers use these to read fields such as `charsAdded` and `code`.

## 5. Jibril contributed this code: added background event detection

**File:** `src/main/java/com/team/telemetry/core/event/TelemetryEvent.java`

```java
/** True for events BlueJ raised on its own (e.g. background compile checks), not by a user action. */
public boolean isBackground() {
    return Boolean.FALSE.equals(data.get("userGenerated"));
}
```

`isBackground()` is true only when the data map explicitly contains `userGenerated = false`. A missing flag is treated as a user action. This lets the analytics ignore compilations BlueJ triggers on its own (for example background syntax checks) so they do not inflate compile counts or activity.

## 6. Jibril contributed this code: added identity-based equality and a readable string form

**File:** `src/main/java/com/team/telemetry/core/event/TelemetryEvent.java`

```java
@Override
public boolean equals(Object o) {
    return o instanceof TelemetryEvent other && other.id == id;
}

@Override
public int hashCode() { return Long.hashCode(id); }

@Override
public String toString() { return "TelemetryEvent{" + id + ", " + type + ", " + timestamp + ", " + data + "}"; }
```

`equals` and `hashCode` compare events by id only, since ids are unique per session. `toString` prints the id, type, timestamp and data, which makes failing tests and log lines easy to read.

## 7. Gabriella contributed this code: added the sequential time-stamped event factory

**File:** `src/main/java/com/team/telemetry/core/event/TelemetryEventFactory.java`

```java
/** Factory pattern: the single place where time-stamped, sequentially numbered events are built. */
public class TelemetryEventFactory {
    private final Clock clock;
    private final AtomicLong sequence = new AtomicLong();

    public TelemetryEventFactory(Clock clock) {
        this.clock = Objects.requireNonNull(clock, "clock");
    }

    public TelemetryEvent create(EventType type, Map<String, Object> data) {
        return new TelemetryEvent(sequence.incrementAndGet(), type, clock.instant(), data);
    }
```

Implements the Factory pattern: the single place events are built. It receives a `Clock` (so tests can control time) and keeps an `AtomicLong` sequence. `create` assigns the next id (starting at 1, thread-safe) and stamps the event with `clock.instant()`.

## 8. Gabriella contributed this code: added the key/value shorthand for building event data

**File:** `src/main/java/com/team/telemetry/core/event/TelemetryEventFactory.java`

```java
/** Convenience: create(type, "key1", value1, "key2", value2, ...). */
public TelemetryEvent of(EventType type, Object... keyValues) {
    return create(type, data(keyValues));
}

/** Builds an insertion-ordered map from alternating key/value arguments. */
public static Map<String, Object> data(Object... keyValues) {
    if (keyValues.length % 2 != 0) {
        throw new IllegalArgumentException("Key/value arguments must come in pairs");
    }
    Map<String, Object> map = new LinkedHashMap<>();
    for (int i = 0; i < keyValues.length; i += 2) {
        map.put(String.valueOf(keyValues[i]), keyValues[i + 1]);
    }
    return map;
}
```

`of(type, key1, value1, key2, value2, ...)` is a varargs convenience over `create`. The static `data` helper turns alternating key/value arguments into an insertion-ordered `LinkedHashMap`, converting keys with `String.valueOf` and throwing `IllegalArgumentException` if the arguments do not come in pairs.

## 9. Ihsan contributed this code: added the event subscriber contract

**File:** `src/main/java/com/team/telemetry/core/bus/EventSubscriber.java`

```java
/** Observer side of the event bus. */
@FunctionalInterface
public interface EventSubscriber {
    void onEvent(TelemetryEvent event);
}
```

The observer side of the event bus: a `@FunctionalInterface` with a single `onEvent(TelemetryEvent)` method. Because it is functional, subscribers can be lambdas as well as classes.

## 10. Ihsan contributed this code: added subscriber registration on the event bus

**File:** `src/main/java/com/team/telemetry/core/bus/EventBus.java`

```java
/** Observer pattern: decouples event producers (BlueJ adapters) from consumers (repository, etc.). */
public class EventBus {
    private static final Logger LOG = Logger.getLogger(EventBus.class.getName());
    private final List<EventSubscriber> subscribers = new CopyOnWriteArrayList<>();

    public void subscribe(EventSubscriber subscriber) {
        subscribers.add(Objects.requireNonNull(subscriber, "subscriber"));
    }

    public void unsubscribe(EventSubscriber subscriber) {
        subscribers.remove(subscriber);
    }

    public int subscriberCount() {
        return subscribers.size();
    }
```

Implements the Observer pattern so event producers do not depend on consumers. Subscribers live in a `CopyOnWriteArrayList`, which is safe to iterate while others subscribe or unsubscribe. `subscribe` rejects null, `unsubscribe` removes a subscriber and `subscriberCount` reports how many are registered.

## 11. Ihsan contributed this code: added fault-isolated event publishing

**File:** `src/main/java/com/team/telemetry/core/bus/EventBus.java`

```java
/** Delivers to every subscriber; one failing subscriber never blocks the others. */
public void publish(TelemetryEvent event) {
    for (EventSubscriber s : subscribers) {
        try {
            s.onEvent(event);
        } catch (RuntimeException e) {
            LOG.log(Level.WARNING, "Subscriber failed for " + event.getType(), e);
        }
    }
}
```

`publish` delivers the event to every subscriber in turn. Each call is wrapped in a `try/catch` for `RuntimeException`, logging a warning that names the event type, so one misbehaving subscriber can never stop the others from receiving the event.

## 12. Jibril contributed this code: added the event repository contract

**File:** `src/main/java/com/team/telemetry/core/store/EventRepository.java`

```java
public interface EventRepository {
    void add(TelemetryEvent event);
    List<TelemetryEvent> findAll();
    List<TelemetryEvent> findByType(EventType type);
    int count();
    void clear();
}
```

Declares the storage abstraction the rest of the system depends on: `add`, `findAll`, `findByType`, `count` and `clear`. Keeping this as an interface lets the in-memory store be swapped without touching the analytics or export code.

## 13. Jibril contributed this code: added thread-safe in-memory event storage

**File:** `src/main/java/com/team/telemetry/core/store/InMemoryEventRepository.java`

```java
/** Thread-safe, insertion-ordered store. Also an EventSubscriber so it can listen on the bus. */
public class InMemoryEventRepository implements EventRepository, EventSubscriber {
    private final List<TelemetryEvent> events = new ArrayList<>();

    @Override
    public synchronized void add(TelemetryEvent event) {
        events.add(event);
    }

    @Override
    public void onEvent(TelemetryEvent event) {
        add(event);
    }
```

Stores events in an `ArrayList` guarded by `synchronized` methods, preserving insertion order. It also implements `EventSubscriber`, and `onEvent` simply calls `add`, so the repository can be subscribed directly to the `EventBus`.

## 14. Jibril contributed this code: added event queries and clearing

**File:** `src/main/java/com/team/telemetry/core/store/InMemoryEventRepository.java`

```java
@Override
public synchronized List<TelemetryEvent> findAll() {
    return List.copyOf(events);
}

@Override
public synchronized List<TelemetryEvent> findByType(EventType type) {
    return events.stream().filter(e -> e.getType() == type).toList();
}

@Override
public synchronized int count() {
    return events.size();
}

@Override
public synchronized void clear() {
    events.clear();
}
```

`findAll` returns an immutable snapshot with `List.copyOf`, `findByType` filters the list with a stream, `count` returns the size and `clear` empties the store. All are `synchronized` to stay consistent with concurrent `add` calls from BlueJ and poller threads.

## 15. Gabriella contributed this code: added the session metadata value object

**File:** `src/main/java/com/team/telemetry/core/session/SessionMetadata.java`

```java
/** Session-level facts that head the JSON file and PDF report. Built with the Builder pattern. */
public final class SessionMetadata {
    private final String studentId;
    private final String projectName;
    private final Instant startTime;
    private final Instant endTime;
    private final int totalCompilationAttempts;
    private final int successfulCompilations;
    private final int failedCompilations;
    private final int totalEvents;

    private SessionMetadata(Builder b) {
        this.studentId = b.studentId;
        this.projectName = b.projectName;
        this.startTime = Objects.requireNonNull(b.startTime, "startTime");
        this.endTime = Objects.requireNonNull(b.endTime, "endTime");
        this.totalCompilationAttempts = b.totalCompilationAttempts;
        this.successfulCompilations = b.successfulCompilations;
        this.failedCompilations = b.failedCompilations;
        this.totalEvents = b.totalEvents;
    }
```

An immutable class holding the facts that head every report: student id, project name, start and end time, compile attempt/success/failure counts and total event count. Its private constructor copies values from a `Builder` and requires start and end times to be non-null.

## 16. Gabriella contributed this code: added session metadata accessors and duration calculation

**File:** `src/main/java/com/team/telemetry/core/session/SessionMetadata.java`

```java
public String getStudentId() { return studentId; }
public String getProjectName() { return projectName; }
public Instant getStartTime() { return startTime; }
public Instant getEndTime() { return endTime; }
public int getTotalCompilationAttempts() { return totalCompilationAttempts; }
public int getSuccessfulCompilations() { return successfulCompilations; }
public int getFailedCompilations() { return failedCompilations; }
public int getTotalEvents() { return totalEvents; }

public long getDurationSeconds() {
    return Math.max(0, Duration.between(startTime, endTime).getSeconds());
}
```

Getters for every field plus `getDurationSeconds()`, which returns the seconds between start and end and clamps negative results to zero in case of clock skew.

## 17. Gabriella contributed this code: added the session metadata builder

**File:** `src/main/java/com/team/telemetry/core/session/SessionMetadata.java`

```java
public static Builder builder() { return new Builder(); }

public static final class Builder {
    private String studentId = "STUDENT_ID_PLACEHOLDER";
    private String projectName = "";
    private Instant startTime;
    private Instant endTime;
    private int totalCompilationAttempts;
    private int successfulCompilations;
    private int failedCompilations;
    private int totalEvents;

    public Builder studentId(String v) { this.studentId = v; return this; }
    public Builder projectName(String v) { this.projectName = v; return this; }
    public Builder startTime(Instant v) { this.startTime = v; return this; }
    public Builder endTime(Instant v) { this.endTime = v; return this; }
    public Builder totalCompilationAttempts(int v) { this.totalCompilationAttempts = v; return this; }
    public Builder successfulCompilations(int v) { this.successfulCompilations = v; return this; }
    public Builder failedCompilations(int v) { this.failedCompilations = v; return this; }
    public Builder totalEvents(int v) { this.totalEvents = v; return this; }
    public SessionMetadata build() { return new SessionMetadata(this); }
}
```

Applies the Builder pattern. `SessionMetadata.builder()` returns a `Builder` whose defaults are the placeholder student id and an empty project name, with fluent setters for each field and a `build()` that creates the immutable object. This avoids a long, error-prone constructor.

## 18. Ihsan contributed this code: added student session tracking

**File:** `src/main/java/com/team/telemetry/core/session/SessionManager.java`

```java
/** Tracks who the student is, which project is open, and when the session began. */
public class SessionManager {
    private final Clock clock;
    private final String studentId;
    private volatile Instant startTime;
    private volatile String projectName = "";

    public SessionManager(Clock clock, String studentId) {
        this.clock = Objects.requireNonNull(clock, "clock");
        this.studentId = (studentId == null || studentId.isBlank()) ? "STUDENT_ID_PLACEHOLDER" : studentId;
        this.startTime = clock.instant();
    }

    public void start() { this.startTime = clock.instant(); }
    public Instant getStartTime() { return startTime; }
    public String getStudentId() { return studentId; }
    public String getProjectName() { return projectName; }
    public void setProjectName(String projectName) { this.projectName = projectName == null ? "" : projectName; }
```

Tracks who the student is, which project is open and when the session began. A null or blank student id becomes `STUDENT_ID_PLACEHOLDER`. Start time and project name are `volatile` because BlueJ callbacks and background threads read them; `start()` resets the start time and `setProjectName` turns null into an empty string.

## 19. Ihsan contributed this code: added a pre-populated session metadata builder

**File:** `src/main/java/com/team/telemetry/core/session/SessionManager.java`

```java
public SessionMetadata.Builder newMetadataBuilder() {
    return SessionMetadata.builder().studentId(studentId).projectName(projectName).startTime(startTime);
}
```

`newMetadataBuilder()` returns a `SessionMetadata.Builder` already filled with the student id, project name and start time. The report assembler only has to add the end time and the computed statistics.

## 20. Jibril contributed this code: added the javac-style error code rule table

**File:** `src/main/java/com/team/telemetry/core/parse/CompileErrorClassifier.java`

```java
/**
 * BlueJ's CompileEvent exposes a message and line number but no error code, so a stable javac-style
 * code is derived from the message text.
 */
public class CompileErrorClassifier {
    public static final String UNKNOWN = "compiler.err.unknown";

    private final Map<String, String> rules = new LinkedHashMap<>();

    public CompileErrorClassifier() {
        rules.put("cannot find symbol", "compiler.err.cant.resolve");
        rules.put("cannot be applied to", "compiler.err.cant.apply.symbol");
        rules.put("incompatible types", "compiler.err.prob.found.req");
        rules.put("missing return statement", "compiler.err.missing.ret.stmt");
        rules.put("might not have been initialized", "compiler.err.var.might.not.have.been.initialized");
        rules.put("is already defined", "compiler.err.already.defined");
        rules.put("unreachable statement", "compiler.err.unreachable.stmt");
        rules.put("reached end of file while parsing", "compiler.err.premature.eof");
        rules.put("class, interface, enum, or record expected", "compiler.err.expected4");
        rules.put("unclosed string literal", "compiler.err.unclosed.str.lit");
        rules.put("not a statement", "compiler.err.not.stmt");
        rules.put("illegal start of expression", "compiler.err.illegal.start.of.expr");
        rules.put("illegal start of type", "compiler.err.illegal.start.of.type");
        rules.put("unreported exception", "compiler.err.unreported.exception.need.to.catch.or.throw");
        rules.put("non-static", "compiler.err.non-static.cant.be.ref");
        rules.put("has private access", "compiler.err.report.access");
        rules.put("cannot be instantiated", "compiler.err.abstract.cant.be.instantiated");
        rules.put("does not exist", "compiler.err.doesnt.exist");
        rules.put("is not abstract and does not override", "compiler.err.does.not.override.abstract");
        rules.put("expected", "compiler.err.expected");
    }
```

BlueJ's `CompileEvent` provides a message but no error code, so this class derives one. The constructor fills an insertion-ordered map from message fragments (such as "cannot find symbol") to javac-style codes (such as `compiler.err.cant.resolve`). Order matters: specific phrases come first and the generic "expected" rule is last. `UNKNOWN` is the fallback code.

## 21. Jibril contributed this code: added message-based compile error classification

**File:** `src/main/java/com/team/telemetry/core/parse/CompileErrorClassifier.java`

```java
public String classify(String message) {
    if (message == null || message.isBlank()) {
        return UNKNOWN;
    }
    String lower = message.toLowerCase(Locale.ROOT);
    for (Map.Entry<String, String> rule : rules.entrySet()) {
        if (lower.contains(rule.getKey())) {
            return rule.getValue();
        }
    }
    return UNKNOWN;
}
```

`classify` returns `UNKNOWN` for null or blank messages. Otherwise it lower-cases the message (using `Locale.ROOT` for locale-independent behaviour) and returns the code of the first rule whose fragment the message contains.

## 22. Gabriella contributed this code: added the source-cleaning and method-declaration patterns

**File:** `src/main/java/com/team/telemetry/core/parse/SourceScanner.java`

```java
/** Lightweight scan of Java source text for method/constructor declarations (no BlueJ needed). */
public class SourceScanner {
    private static final Set<String> NOT_METHODS = Set.of(
            "if", "for", "while", "switch", "catch", "synchronized", "try", "do", "else", "return",
            "new", "super", "this", "throw");
    private static final Set<String> NOT_RETURN_TYPES = Set.of("new", "return", "else", "throw");

    private static final Pattern STRING_LITERAL = Pattern.compile("\"(?:\\\\.|[^\"\\\\\\n])*\"");
    private static final Pattern BLOCK_COMMENT = Pattern.compile("(?s)/\\*.*?\\*/");
    private static final Pattern LINE_COMMENT = Pattern.compile("//[^\\n]*");

    // [modifiers] [<generics>] [returnType] name(params) [throws ...] {   -- brace may be on the next line
    private static final Pattern METHOD = Pattern.compile(
            "(?m)^[ \\t]*(?:(?:public|protected|private|static|final|abstract|synchronized|native|default)\\s+)*"
                    + "(?:<[^>]+>\\s*)?(?:([\\w<>\\[\\]?,.]+)\\s+)?(\\w+)\\s*\\([^;{}()]*\\)\\s*"
                    + "(?:throws\\s+[\\w.,\\s]+)?\\{");
```

Sets up a lightweight, BlueJ-free scanner for Java method and constructor declarations. Two keyword sets list words that look like method calls but are not (`if`, `while`, `new`, ...). Three regexes match string literals, block comments and line comments so they can be removed, and the `METHOD` regex matches optional modifiers, generics, an optional return type, the name, parameters, an optional `throws` clause and the opening brace, which may be on the next line.

## 23. Gabriella contributed this code: added method name extraction from source text

**File:** `src/main/java/com/team/telemetry/core/parse/SourceScanner.java`

```java
public Set<String> findMethodNames(String source) {
    Set<String> names = new LinkedHashSet<>();
    if (source == null || source.isEmpty()) {
        return names;
    }
    String cleaned = LINE_COMMENT.matcher(BLOCK_COMMENT.matcher(
            STRING_LITERAL.matcher(source).replaceAll("\"\"")).replaceAll(" ")).replaceAll(" ");
    Matcher m = METHOD.matcher(cleaned);
    while (m.find()) {
        String returnType = m.group(1);
        String name = m.group(2);
        if (NOT_METHODS.contains(name) || (returnType != null && NOT_RETURN_TYPES.contains(returnType))) {
            continue;
        }
        names.add(name);
    }
    return names;
}
```

`findMethodNames` returns an empty set for null or empty source. It first replaces string literals with empty strings and strips block and line comments so they cannot produce false matches, then runs the `METHOD` regex. Matches whose name is a control keyword, or whose apparent return type is `new`, `return`, `else` or `throw`, are skipped. A `LinkedHashSet` keeps names in source order.

## 24. Ihsan contributed this code: added the recorder entry point that publishes events onto the bus

**File:** `src/main/java/com/team/telemetry/core/recorder/TelemetryRecorder.java`

```java
/**
 * BlueJ-independent entry point for everything the plugin observes. The BlueJ adapters translate
 * BlueJ's events into plain values and call these methods, so all mapping logic is unit-testable.
 */
public class TelemetryRecorder {
    static final int MAX_RESULT_LENGTH = 200;

    private final TelemetryEventFactory factory;
    private final EventBus bus;
    private final CompileErrorClassifier classifier;
    private final Set<String> knownClasses = ConcurrentHashMap.newKeySet();

    public TelemetryRecorder(TelemetryEventFactory factory, EventBus bus, CompileErrorClassifier classifier) {
        this.factory = factory;
        this.bus = bus;
        this.classifier = classifier;
    }

    private void emit(EventType type, Object... keyValues) {
        TelemetryEvent event = factory.of(type, keyValues);
        bus.publish(event);
    }
```

The BlueJ-independent entry point for everything the plugin observes. It holds the event factory, bus and error classifier, plus a concurrent set of known class names. The private `emit` method builds an event through the factory and publishes it on the bus. `MAX_RESULT_LENGTH` (200) caps stored execution results.

## 25. Ihsan contributed this code: added session and project lifecycle recording

**File:** `src/main/java/com/team/telemetry/core/recorder/TelemetryRecorder.java`

```java
// ---- session / project ----
public void sessionStarted(String studentId) { emit(EventType.SESSION_STARTED, "studentId", studentId); }
public void sessionEnded() { emit(EventType.SESSION_ENDED); }

public void projectOpened(String project, String packageName) {
    emit(EventType.PROJECT_OPENED, "project", project, "package", packageName);
}

public void projectClosing(String project, String packageName) {
    emit(EventType.PROJECT_CLOSED, "project", project, "package", packageName);
}
```

`sessionStarted` (with the student id), `sessionEnded`, `projectOpened` and `projectClosing` each emit the matching event type with the relevant project and package names.

## 26. Ihsan contributed this code: added class lifecycle recording

**File:** `src/main/java/com/team/telemetry/core/recorder/TelemetryRecorder.java`

```java
// ---- classes ----
/** Classes already present when a project opens are not "created" by the student. */
public void registerExistingClasses(Collection<String> classNames) {
    knownClasses.addAll(classNames);
}

public void classStateChanged(String className, boolean compiled, boolean hasError) {
    if (knownClasses.add(className)) {
        emit(EventType.CLASS_CREATED, "className", className);
    }
    emit(EventType.CLASS_STATE_CHANGED, "className", className, "compiled", compiled, "hasError", hasError);
}

public void classRenamed(String oldName, String newName) {
    knownClasses.remove(oldName);
    knownClasses.add(newName);
    emit(EventType.CLASS_RENAMED, "oldName", oldName, "newName", newName);
}

public void classRemoved(String className) {
    knownClasses.remove(className);
    emit(EventType.CLASS_REMOVED, "className", className);
}
```

`registerExistingClasses` seeds the known-class set so classes already in a project are not counted as created. `classStateChanged` emits `CLASS_CREATED` the first time an unseen class name appears (because BlueJ has no creation event) and then always emits `CLASS_STATE_CHANGED` with the compiled and error flags. `classRenamed` and `classRemoved` keep the known set in sync and emit their events.

## 27. Ihsan contributed this code: added edit and method-definition recording

**File:** `src/main/java/com/team/telemetry/core/recorder/TelemetryRecorder.java`

```java
// ---- editor ----
public void edit(String className, int charsAdded, int charsRemoved, int lineDelta, int totalChars) {
    emit(EventType.EDIT, "className", className, "charsAdded", charsAdded, "charsRemoved", charsRemoved,
            "lineDelta", lineDelta, "totalChars", totalChars);
}

public void methodDefined(String className, String methodName) {
    emit(EventType.METHOD_DEFINED, "className", className, "methodName", methodName);
}
```

`edit` records characters added and removed, the line-count change and the new total length for a class. `methodDefined` records a newly seen method name for a class. Both are called by `EditTracker`.

## 28. Ihsan contributed this code: added compilation event recording

**File:** `src/main/java/com/team/telemetry/core/recorder/TelemetryRecorder.java`

```java
// ---- compilation ----
public void compileStarted(List<String> files, boolean userGenerated) {
    emit(EventType.COMPILE_STARTED, "files", copy(files), "userGenerated", userGenerated);
}

public void compileError(List<String> files, int line, String message, boolean userGenerated) {
    emit(EventType.COMPILE_ERROR, "files", copy(files), "line", line, "message", message,
            "code", classifier.classify(message), "userGenerated", userGenerated);
}

public void compileWarning(List<String> files, int line, String message, boolean userGenerated) {
    emit(EventType.COMPILE_WARNING, "files", copy(files), "line", line, "message", message,
            "userGenerated", userGenerated);
}

public void compileSucceeded(List<String> files, boolean userGenerated) {
    emit(EventType.COMPILE_SUCCEEDED, "files", copy(files), "userGenerated", userGenerated);
}

public void compileFailed(List<String> files, boolean userGenerated) {
    emit(EventType.COMPILE_FAILED, "files", copy(files), "userGenerated", userGenerated);
}
```

One method per compile event: started, error, warning, succeeded and failed. Each records the compiled files (defensively copied) and whether the compile was user-generated. `compileError` also stores the line, the message and a code from `CompileErrorClassifier`; `compileWarning` stores line and message.

## 29. Ihsan contributed this code: added execution result recording with truncation

**File:** `src/main/java/com/team/telemetry/core/recorder/TelemetryRecorder.java`

```java
// ---- execution ----
/** exitType is the name of BlueJ's InvocationFinishedEvent.EventType constant. */
public void invocationFinished(String className, String objectName, String methodName, String exitType,
                               List<String> parameters, String result) {
    EventType type = switch (exitType == null ? "" : exitType) {
        case "EXCEPTION_EXIT" -> EventType.EXECUTION_EXCEPTION;
        case "TERMINATED_EXIT" -> EventType.EXECUTION_TERMINATED;
        default -> EventType.EXECUTION_FINISHED;
    };
    String shortResult = result == null ? null
            : (result.length() > MAX_RESULT_LENGTH ? result.substring(0, MAX_RESULT_LENGTH) + "..." : result);
    emit(type, "className", className, "objectName", objectName,
            "methodName", methodName == null ? "<constructor>" : methodName,
            "exit", exitType, "parameters", copy(parameters), "result", shortResult);
}
```

`invocationFinished` maps BlueJ's exit type name to an event type (`EXCEPTION_EXIT` to `EXECUTION_EXCEPTION`, `TERMINATED_EXIT` to `EXECUTION_TERMINATED`, anything else to `EXECUTION_FINISHED`). A null method name is recorded as `<constructor>`, and results longer than 200 characters are cut and suffixed with `...`.

## 30. Ihsan contributed this code: added a null-safe list copy helper

**File:** `src/main/java/com/team/telemetry/core/recorder/TelemetryRecorder.java`

```java
private static List<String> copy(List<String> list) {
    return list == null ? new ArrayList<>() : new ArrayList<>(list);
}
```

`copy` returns a new `ArrayList` of the input, or an empty list for null, so events never hold a reference to a caller's mutable list.

## 31. Jibril contributed this code: added the edit tracker state

**File:** `src/main/java/com/team/telemetry/core/recorder/EditTracker.java`

```java
/**
 * BlueJ's API has no keystroke listener, so the extension polls editor text and feeds snapshots here.
 * Differences between consecutive snapshots become EDIT events; newly seen methods become METHOD_DEFINED.
 */
public class EditTracker {
    private final TelemetryRecorder recorder;
    private final SourceScanner scanner;
    private final Map<String, String> lastText = new HashMap<>();
    private final Map<String, Set<String>> knownMethods = new HashMap<>();

    public EditTracker(TelemetryRecorder recorder, SourceScanner scanner) {
        this.recorder = recorder;
        this.scanner = scanner;
    }
```

BlueJ has no keystroke listener, so the extension polls editor text and passes snapshots to this class. It stores, per class name, the last text seen and the set of method names found, and holds the recorder and scanner it reports through.

## 32. Jibril contributed this code: added snapshot guards and baseline capture

**File:** `src/main/java/com/team/telemetry/core/recorder/EditTracker.java`

```java
/** @return true if the snapshot differed from the previous one and an EDIT was recorded. */
public synchronized boolean onSnapshot(String className, String text) {
    if (className == null || text == null) {
        return false;
    }
    String previous = lastText.put(className, text);
    Set<String> found = scanner.findMethodNames(text);
    Set<String> before = knownMethods.put(className, found);
    if (previous == null || previous.equals(text)) {
        return false; // first snapshot is only a baseline
    }
```

`onSnapshot` is `synchronized` and ignores null class names or text. It stores the new text and method set while retrieving the previous ones. If there is no previous text (the first snapshot) or the text is unchanged, it returns `false`; the first snapshot only establishes a baseline.

## 33. Jibril contributed this code: added diff measurement and EDIT recording

**File:** `src/main/java/com/team/telemetry/core/recorder/EditTracker.java`

```java
int prefix = commonPrefix(previous, text);
int suffix = commonSuffix(previous, text, prefix);
int removed = previous.length() - prefix - suffix;
int added = text.length() - prefix - suffix;
recorder.edit(className, added, removed, countLines(text) - countLines(previous), text.length());
```

Computes the common prefix and suffix of the old and new text; what lies between them is the change. It derives characters removed and added and the line-count delta, and calls `recorder.edit(...)` so the change becomes an `EDIT` event.

## 34. Ihsan contributed this code: added new method detection

**File:** `src/main/java/com/team/telemetry/core/recorder/EditTracker.java`

```java
for (String method : found) {
    if (before == null || !before.contains(method)) {
        recorder.methodDefined(className, method);
    }
}
return true;
```

Compares the methods found now with those known before the edit. Any method not previously known triggers `recorder.methodDefined(...)`, and the method returns `true` to say an edit was recorded.

## 35. Jibril contributed this code: added per-class tracking state removal

**File:** `src/main/java/com/team/telemetry/core/recorder/EditTracker.java`

```java
public synchronized void forget(String className) {
    lastText.remove(className);
    knownMethods.remove(className);
}
```

`forget` removes the cached text and method set for a class. The class adapter calls it when a class is renamed or deleted so stale state is not compared against later text.

## 36. Jibril contributed this code: added the common prefix and suffix diff helpers

**File:** `src/main/java/com/team/telemetry/core/recorder/EditTracker.java`

```java
private static int commonPrefix(String a, String b) {
    int max = Math.min(a.length(), b.length());
    int i = 0;
    while (i < max && a.charAt(i) == b.charAt(i)) {
        i++;
    }
    return i;
}

private static int commonSuffix(String a, String b, int prefix) {
    int max = Math.min(a.length(), b.length()) - prefix;
    int i = 0;
    while (i < max && a.charAt(a.length() - 1 - i) == b.charAt(b.length() - 1 - i)) {
        i++;
    }
    return i;
}
```

`commonPrefix` counts matching characters from the start of two strings. `commonSuffix` counts matching characters from the end, limited so it never overlaps the prefix already matched. Together they give a cheap change region without a full diff algorithm.

## 37. Jibril contributed this code: added line counting

**File:** `src/main/java/com/team/telemetry/core/recorder/EditTracker.java`

```java
private static int countLines(String s) {
    int lines = 1;
    for (int i = 0; i < s.length(); i++) {
        if (s.charAt(i) == '\n') {
            lines++;
        }
    }
    return lines;
}
```

`countLines` returns one plus the number of newline characters, so an empty string counts as one line. It is used to compute the line delta between snapshots.

## 38. Ihsan contributed this code: added the idle detection strategy contract

**File:** `src/main/java/com/team/telemetry/analytics/IdleDetectionStrategy.java`

```java
/** Strategy pattern: decides whether a gap between two activity events counts as idle time. */
@FunctionalInterface
public interface IdleDetectionStrategy {
    boolean isIdle(Duration gap);
}
```

Strategy pattern interface with one method, `isIdle(Duration gap)`, deciding whether the gap between two activity events counts as idle. It lets the idle rule be replaced without changing `ActivityAnalyzer`.

## 39. Ihsan contributed this code: added idle threshold validation

**File:** `src/main/java/com/team/telemetry/analytics/ThresholdIdleStrategy.java`

```java
/** A gap longer than the threshold is idle. */
public class ThresholdIdleStrategy implements IdleDetectionStrategy {
    private final Duration threshold;

    public ThresholdIdleStrategy(Duration threshold) {
        if (threshold == null || threshold.isNegative() || threshold.isZero()) {
            throw new IllegalArgumentException("Idle threshold must be positive");
        }
        this.threshold = threshold;
    }
```

Defines `ThresholdIdleStrategy`, which stores a `Duration` threshold. The constructor throws `IllegalArgumentException` if the threshold is null, zero or negative, so an invalid idle limit fails at startup rather than producing wrong reports.

## 40. Ihsan contributed this code: added the threshold idle rule

**File:** `src/main/java/com/team/telemetry/analytics/ThresholdIdleStrategy.java`

```java
@Override
public boolean isIdle(Duration gap) {
    return gap.compareTo(threshold) > 0;
}
```

A gap is idle when it is strictly longer than the threshold (`gap.compareTo(threshold) > 0`). The extension's `idleSeconds` property, default 30, supplies the threshold.

## 41. Jibril contributed this code: added the activity summary record and derived ratios

**File:** `src/main/java/com/team/telemetry/analytics/ActivitySummary.java`

```java
public record ActivitySummary(long activeMillis, long idleMillis, int editCount, long charsAdded,
                              long charsRemoved, double charsPerActiveMinute, double editsPerActiveMinute) {

    public long totalMillis() { return activeMillis + idleMillis; }

    public double activeRatio() {
        long total = totalMillis();
        return total == 0 ? 0.0 : (double) activeMillis / total;
    }
}
```

An immutable record with active and idle milliseconds, edit count, characters added and removed, characters per active minute and edits per active minute. `totalMillis()` adds active and idle time and `activeRatio()` returns active divided by total, or 0 when total is zero.

## 42. Jibril contributed this code: added the activity analyzer with an injectable idle strategy

**File:** `src/main/java/com/team/telemetry/analytics/ActivityAnalyzer.java`

```java
/**
 * Splits the session into active and idle time. The session is the timeline start -> activity events -> end;
 * each gap between consecutive points is active unless the injected strategy calls it idle.
 */
public class ActivityAnalyzer {
    private final IdleDetectionStrategy idleStrategy;

    public ActivityAnalyzer(IdleDetectionStrategy idleStrategy) {
        this.idleStrategy = idleStrategy;
    }
```

Splits a session into active and idle time. The class receives an `IdleDetectionStrategy` through its constructor (dependency injection), so the rule for what counts as idle is decided outside the class.

## 43. Jibril contributed this code: added session timeline point collection

**File:** `src/main/java/com/team/telemetry/analytics/ActivityAnalyzer.java`

```java
public ActivitySummary analyze(List<TelemetryEvent> events, Instant sessionStart, Instant sessionEnd) {
    final Instant end = sessionEnd.isBefore(sessionStart) ? sessionStart : sessionEnd;

    List<Instant> points = new ArrayList<>();
    points.add(sessionStart);
    events.stream()
            .filter(e -> e.getType().isActivity() && !e.isBackground())
            .map(TelemetryEvent::getTimestamp)
            .filter(t -> !t.isBefore(sessionStart) && !t.isAfter(end))
            .sorted(Comparator.naturalOrder())
            .forEach(points::add);
    points.add(end);
```

`analyze` first guards against an end time earlier than the start. It then builds a sorted list of points: the session start, the timestamps of events that are activity and not background and that fall inside the session window, and the session end.

## 44. Jibril contributed this code: added active versus idle gap classification

**File:** `src/main/java/com/team/telemetry/analytics/ActivityAnalyzer.java`

```java
long active = 0;
long idle = 0;
for (int i = 1; i < points.size(); i++) {
    Duration gap = Duration.between(points.get(i - 1), points.get(i));
    if (idleStrategy.isIdle(gap)) {
        idle += gap.toMillis();
    } else {
        active += gap.toMillis();
    }
}
```

Walks consecutive pairs of points, computes the gap between them and asks the strategy whether it is idle. Idle gaps add to the idle total and all other gaps add to the active total, both in milliseconds.

## 45. Jibril contributed this code: added edit volume totals

**File:** `src/main/java/com/team/telemetry/analytics/ActivityAnalyzer.java`

```java
int edits = 0;
long added = 0;
long removed = 0;
for (TelemetryEvent e : events) {
    if (e.getType() == EventType.EDIT) {
        edits++;
        added += e.getLong("charsAdded", 0);
        removed += e.getLong("charsRemoved", 0);
    }
}
```

Loops over all events and, for each `EDIT`, increments the edit count and sums `charsAdded` and `charsRemoved`.

## 46. Jibril contributed this code: added typing cadence and edit rate calculation

**File:** `src/main/java/com/team/telemetry/analytics/ActivityAnalyzer.java`

```java
double activeMinutes = active / 60_000.0;
double cadence = activeMinutes > 0 ? added / activeMinutes : 0.0;
double editRate = activeMinutes > 0 ? edits / activeMinutes : 0.0;
return new ActivitySummary(active, idle, edits, added, removed, cadence, editRate);
```

Converts active time to minutes, computes characters added per active minute and edits per active minute (both 0 when there was no active time) and returns the finished `ActivitySummary`.

## 47. Gabriella contributed this code: added the compilation summary record

**File:** `src/main/java/com/team/telemetry/analytics/CompilationSummary.java`

```java
/** attempts = finished user-triggered compilations (succeeded + failed). */
public record CompilationSummary(int attempts, int succeeded, int failed, int warnings, int errorCount,
                                 Map<String, Integer> errorFrequency, double successRate,
                                 double errorsPerAttempt) {
}
```

An immutable record with attempts, succeeded, failed, warnings, error count, an error-code frequency map, success rate and errors per attempt. The comment defines an attempt as a finished user-triggered compilation (succeeded plus failed).

## 48. Gabriella contributed this code: added compile outcome counting

**File:** `src/main/java/com/team/telemetry/analytics/CompilationAnalyzer.java`

```java
/** Aggregates compile outcomes and error frequencies. BlueJ's own background checks are ignored. */
public class CompilationAnalyzer {

    public CompilationSummary analyze(List<TelemetryEvent> events) {
        int succeeded = 0;
        int failed = 0;
        int warnings = 0;
        int errors = 0;
        Map<String, Integer> counts = new HashMap<>();

        for (TelemetryEvent e : events) {
            if (e.isBackground()) {
                continue;
            }
            switch (e.getType()) {
                case COMPILE_SUCCEEDED -> succeeded++;
                case COMPILE_FAILED -> failed++;
                case COMPILE_WARNING -> warnings++;
                case COMPILE_ERROR -> {
                    errors++;
                    String code = e.getString("code");
                    counts.merge(code == null ? "compiler.err.unknown" : code, 1, Integer::sum);
                }
                default -> { }
            }
        }
```

Scans events, skipping background ones, and counts successes, failures, warnings and errors with a `switch` on event type. For each `COMPILE_ERROR` it also increments a per-code counter, using `compiler.err.unknown` when no code was stored.

## 49. Gabriella contributed this code: added error frequency ranking

**File:** `src/main/java/com/team/telemetry/analytics/CompilationAnalyzer.java`

```java
Map<String, Integer> sorted = new LinkedHashMap<>();
counts.entrySet().stream()
        .sorted(Map.Entry.<String, Integer>comparingByValue().reversed().thenComparing(Map.Entry.comparingByKey()))
        .forEach(en -> sorted.put(en.getKey(), en.getValue()));
```

Sorts the error-code counts by count descending, then by code alphabetically, and copies them into a `LinkedHashMap` so the most common errors come first in reports and are ordered deterministically.

## 50. Gabriella contributed this code: added compilation success metrics

**File:** `src/main/java/com/team/telemetry/analytics/CompilationAnalyzer.java`

```java
int attempts = succeeded + failed;
double rate = attempts == 0 ? 0.0 : (double) succeeded / attempts;
double errorsPerAttempt = attempts == 0 ? 0.0 : (double) errors / attempts;
return new CompilationSummary(attempts, succeeded, failed, warnings, errors, sorted, rate, errorsPerAttempt);
```

Defines attempts as succeeded plus failed, then computes the success rate and errors per attempt (both 0 if there were no attempts) and returns the `CompilationSummary`.

## 51. Ihsan contributed this code: added the timeline entry record

**File:** `src/main/java/com/team/telemetry/analytics/TimelineEntry.java`

```java
public record TimelineEntry(Instant timestamp, long offsetSeconds, EventType type, String className,
                            String methodName) {
}
```

An immutable record with timestamp, offset in seconds from session start, event type, class name and method name. The method name is null for class creations.

## 52. Jibril contributed this code: added the class and method progression timeline

**File:** `src/main/java/com/team/telemetry/analytics/TimelineAnalyzer.java`

```java
/** Builds the progression of class creations and method definitions, ordered by time. */
public class TimelineAnalyzer {

    public List<TimelineEntry> analyze(List<TelemetryEvent> events, Instant sessionStart) {
        List<TimelineEntry> entries = new ArrayList<>();
        for (TelemetryEvent e : events) {
            if (e.getType() == EventType.CLASS_CREATED) {
                entries.add(entry(e, sessionStart, e.getString("className"), null));
            } else if (e.getType() == EventType.METHOD_DEFINED) {
                entries.add(entry(e, sessionStart, e.getString("className"), e.getString("methodName")));
            }
        }
        entries.sort(Comparator.comparing(TimelineEntry::timestamp));
        return entries;
    }
```

Builds the progression of the student's work. It scans events for `CLASS_CREATED` (no method name) and `METHOD_DEFINED` (with class and method name), creates a `TimelineEntry` for each and sorts the entries by timestamp.

## 53. Jibril contributed this code: added timeline offset calculation

**File:** `src/main/java/com/team/telemetry/analytics/TimelineAnalyzer.java`

```java
private static TimelineEntry entry(TelemetryEvent e, Instant start, String className, String methodName) {
    long offset = Math.max(0, Duration.between(start, e.getTimestamp()).getSeconds());
    return new TimelineEntry(e.getTimestamp(), offset, e.getType(), className, methodName);
}
```

The `entry` helper computes how many seconds after the session start the event happened, clamped to zero, and creates the `TimelineEntry`.

## 54. Ihsan contributed this code: added duration formatting

**File:** `src/main/java/com/team/telemetry/export/DurationFormatter.java`

```java
public final class DurationFormatter {
    private DurationFormatter() { }

    /** Formats milliseconds as H:MM:SS. */
    public static String format(long millis) {
        long totalSeconds = Math.max(0, millis) / 1000;
        long h = totalSeconds / 3600;
        long m = (totalSeconds % 3600) / 60;
        long s = totalSeconds % 60;
        return String.format("%d:%02d:%02d", h, m, s);
    }
}
```

A utility class (private constructor) whose `format` turns milliseconds into `H:MM:SS`. Negative inputs are clamped to zero. The PDF report uses it for durations and timeline offsets.

## 55. Ihsan contributed this code: added the report data transfer object

**File:** `src/main/java/com/team/telemetry/export/ReportData.java`

```java
/** Everything the exporters need: a DTO assembled once, consumed by both JSON and PDF. */
public final class ReportData {
    private final SessionMetadata session;
    private final List<TelemetryEvent> events;
    private final ActivitySummary activity;
    private final CompilationSummary compilation;
    private final List<TimelineEntry> timeline;

    private ReportData(Builder b) {
        this.session = Objects.requireNonNull(b.session, "session");
        this.events = List.copyOf(b.events);
        this.activity = Objects.requireNonNull(b.activity, "activity");
        this.compilation = Objects.requireNonNull(b.compilation, "compilation");
        this.timeline = List.copyOf(b.timeline);
    }

    public SessionMetadata getSession() { return session; }
    public List<TelemetryEvent> getEvents() { return events; }
    public ActivitySummary getActivity() { return activity; }
    public CompilationSummary getCompilation() { return compilation; }
    public List<TimelineEntry> getTimeline() { return timeline; }
```

An immutable object holding everything the exporters need: session metadata, raw events, activity summary, compilation summary and timeline. It is assembled once and used by both JSON and PDF output. The constructor requires the mandatory parts and takes defensive list copies.

## 56. Ihsan contributed this code: added the report data builder

**File:** `src/main/java/com/team/telemetry/export/ReportData.java`

```java
public static Builder builder() { return new Builder(); }

public static final class Builder {
    private SessionMetadata session;
    private List<TelemetryEvent> events = List.of();
    private ActivitySummary activity;
    private CompilationSummary compilation;
    private List<TimelineEntry> timeline = List.of();

    public Builder session(SessionMetadata v) { this.session = v; return this; }
    public Builder events(List<TelemetryEvent> v) { this.events = v; return this; }
    public Builder activity(ActivitySummary v) { this.activity = v; return this; }
    public Builder compilation(CompilationSummary v) { this.compilation = v; return this; }
    public Builder timeline(List<TimelineEntry> v) { this.timeline = v; return this; }
    public ReportData build() { return new ReportData(this); }
}
```

`ReportData.builder()` and its nested `Builder` provide fluent setters (events and timeline default to empty lists) and a `build()` that creates the immutable object.

## 57. Jibril contributed this code: added the report assembler wiring

**File:** `src/main/java/com/team/telemetry/export/ReportDataAssembler.java`

```java
/** Runs all analyzers over the repository and packages the result for the exporters. */
public class ReportDataAssembler {
    private final EventRepository repository;
    private final SessionManager session;
    private final ActivityAnalyzer activityAnalyzer;
    private final CompilationAnalyzer compilationAnalyzer;
    private final TimelineAnalyzer timelineAnalyzer;
    private final Clock clock;

    public ReportDataAssembler(EventRepository repository, SessionManager session, ActivityAnalyzer activityAnalyzer,
                               CompilationAnalyzer compilationAnalyzer, TimelineAnalyzer timelineAnalyzer,
                               Clock clock) {
        this.repository = repository;
        this.session = session;
        this.activityAnalyzer = activityAnalyzer;
        this.compilationAnalyzer = compilationAnalyzer;
        this.timelineAnalyzer = timelineAnalyzer;
        this.clock = clock;
    }
```

Holds the repository, session manager, the three analyzers and the clock, all passed in through the constructor. Its job is to run every analyzer over the stored events and package the result.

## 58. Jibril contributed this code: added session metadata assembly

**File:** `src/main/java/com/team/telemetry/export/ReportDataAssembler.java`

```java
public ReportData assemble() {
    Instant end = clock.instant();
    Instant start = session.getStartTime();
    List<TelemetryEvent> events = repository.findAll();
    CompilationSummary compilation = compilationAnalyzer.analyze(events);

    SessionMetadata metadata = session.newMetadataBuilder()
            .endTime(end)
            .totalCompilationAttempts(compilation.attempts())
            .successfulCompilations(compilation.succeeded())
            .failedCompilations(compilation.failed())
            .totalEvents(events.size())
            .build();
```

`assemble` takes the end time from the clock and the start from the session manager, reads all events, runs the compilation analysis and uses the session's pre-filled builder to add the end time, attempt/success/failure counts and total event count.

## 59. Jibril contributed this code: added final report assembly

**File:** `src/main/java/com/team/telemetry/export/ReportDataAssembler.java`

```java
return ReportData.builder()
        .session(metadata)
        .events(events)
        .activity(activityAnalyzer.analyze(events, start, end))
        .compilation(compilation)
        .timeline(timelineAnalyzer.analyze(events, start))
        .build();
```

Builds the `ReportData` from the metadata, the events, the activity analysis over the session window, the compilation summary and the timeline analysis.

## 60. Jibril contributed this code: added the exporter strategy interface

**File:** `src/main/java/com/team/telemetry/export/Exporter.java`

```java
/** Strategy pattern: interchangeable output formats. */
public interface Exporter {
    String fileExtension();
    void export(ReportData data, Path target) throws IOException;
}
```

Strategy pattern interface for interchangeable output formats: `fileExtension()` and `export(ReportData, Path)`. `JsonExporter` and `PdfExporter` implement it.

## 61. Gabriella contributed this code: added JSON file export

**File:** `src/main/java/com/team/telemetry/export/JsonExporter.java`

```java
public class JsonExporter implements Exporter {
    private final JsonSerialiser serialiser;

    public JsonExporter(JsonSerialiser serialiser) {
        this.serialiser = serialiser;
    }

    @Override
    public String fileExtension() { return "json"; }

    @Override
    public void export(ReportData data, Path target) throws IOException {
        Path parent = target.toAbsolutePath().getParent();
        if (parent != null) {
            Files.createDirectories(parent);
        }
        Files.writeString(target, serialiser.serialise(data), StandardCharsets.UTF_8);
    }
}
```

Implements `Exporter` for JSON with extension `json`. `export` creates the parent directory if needed and writes the serialiser's output as UTF-8. All JSON formatting is delegated to `JsonSerialiser`.

## 62. Ihsan contributed this code: added the JSON serialiser configuration

**File:** `src/main/java/com/team/telemetry/export/JsonSerialiser.java`

```java
/** Pure translation of ReportData into the documented JSON schema (no file I/O). */
public class JsonSerialiser {
    public static final int SCHEMA_VERSION = 1;

    private final Gson gson = new GsonBuilder().setPrettyPrinting().serializeNulls().disableHtmlEscaping().create();

    public String serialise(ReportData data) {
        return gson.toJson(toJson(data));
    }
```

A pure translator from `ReportData` to JSON with no file I/O. It defines `SCHEMA_VERSION` (1) and a Gson instance configured for pretty printing, serialising nulls and not escaping HTML. `serialise` turns the built JSON tree into a string.

## 63. Ihsan contributed this code: added the JSON root, session and summary sections

**File:** `src/main/java/com/team/telemetry/export/JsonSerialiser.java`

```java
public JsonObject toJson(ReportData data) {
    JsonObject root = new JsonObject();
    root.addProperty("schemaVersion", SCHEMA_VERSION);
    root.add("session", session(data.getSession()));

    JsonObject summary = new JsonObject();
    summary.add("activity", activity(data.getActivity()));
    summary.add("compilation", compilation(data.getCompilation()));
    root.add("summary", summary);
```

`toJson` creates the root object with `schemaVersion` and the `session` section, then a `summary` object holding the `activity` and `compilation` sections.

## 64. Ihsan contributed this code: added the JSON timeline section

**File:** `src/main/java/com/team/telemetry/export/JsonSerialiser.java`

```java
JsonArray timeline = new JsonArray();
for (TimelineEntry t : data.getTimeline()) {
    JsonObject o = new JsonObject();
    o.addProperty("timestamp", t.timestamp().toString());
    o.addProperty("offsetSeconds", t.offsetSeconds());
    o.addProperty("type", t.type().name());
    o.addProperty("className", t.className());
    o.addProperty("methodName", t.methodName());
    timeline.add(o);
}
root.add("timeline", timeline);
```

Writes the `timeline` array with timestamp, offset seconds, event type name, class name and method name for each entry.

## 65. Ihsan contributed this code: added the JSON raw events section

**File:** `src/main/java/com/team/telemetry/export/JsonSerialiser.java`

```java
JsonArray events = new JsonArray();
for (TelemetryEvent e : data.getEvents()) {
    JsonObject o = new JsonObject();
    o.addProperty("id", e.getId());
    o.addProperty("type", e.getType().name());
    o.addProperty("timestamp", e.getTimestamp().toString());
    o.add("data", gson.toJsonTree(new LinkedHashMap<>(e.getData())));
    events.add(o);
}
root.add("events", events);
return root;
```

Writes the `events` array with each event's id, type name, timestamp and data map (converted by Gson), then returns the root object.

## 66. Ihsan contributed this code: added the session JSON mapping

**File:** `src/main/java/com/team/telemetry/export/JsonSerialiser.java`

```java
private static JsonObject session(SessionMetadata s) {
    JsonObject o = new JsonObject();
    o.addProperty("studentId", s.getStudentId());
    o.addProperty("projectName", s.getProjectName());
    o.addProperty("startTime", s.getStartTime().toString());
    o.addProperty("endTime", s.getEndTime().toString());
    o.addProperty("durationSeconds", s.getDurationSeconds());
    o.addProperty("totalCompilationAttempts", s.getTotalCompilationAttempts());
    o.addProperty("successfulCompilations", s.getSuccessfulCompilations());
    o.addProperty("failedCompilations", s.getFailedCompilations());
    o.addProperty("totalEvents", s.getTotalEvents());
    return o;
}
```

Converts `SessionMetadata` into JSON: student id, project, start and end times, duration in seconds, compile attempt/success/failure counts and total events.

## 67. Ihsan contributed this code: added the activity JSON mapping

**File:** `src/main/java/com/team/telemetry/export/JsonSerialiser.java`

```java
private static JsonObject activity(ActivitySummary a) {
    JsonObject o = new JsonObject();
    o.addProperty("activeSeconds", a.activeMillis() / 1000);
    o.addProperty("idleSeconds", a.idleMillis() / 1000);
    o.addProperty("activeRatio", round(a.activeRatio()));
    o.addProperty("editCount", a.editCount());
    o.addProperty("charsAdded", a.charsAdded());
    o.addProperty("charsRemoved", a.charsRemoved());
    o.addProperty("charsPerActiveMinute", round(a.charsPerActiveMinute()));
    o.addProperty("editsPerActiveMinute", round(a.editsPerActiveMinute()));
    return o;
}
```

Converts `ActivitySummary` into JSON: active and idle seconds (from milliseconds), active ratio, edit count, characters added/removed and the two per-minute rates, with ratios rounded.

## 68. Ihsan contributed this code: added the compilation JSON mapping

**File:** `src/main/java/com/team/telemetry/export/JsonSerialiser.java`

```java
private JsonObject compilation(CompilationSummary c) {
    JsonObject o = new JsonObject();
    o.addProperty("attempts", c.attempts());
    o.addProperty("succeeded", c.succeeded());
    o.addProperty("failed", c.failed());
    o.addProperty("warnings", c.warnings());
    o.addProperty("errors", c.errorCount());
    o.addProperty("successRate", round(c.successRate()));
    o.addProperty("errorsPerAttempt", round(c.errorsPerAttempt()));
    Map<String, Integer> freq = c.errorFrequency();
    o.add("errorFrequency", gson.toJsonTree(new LinkedHashMap<>(freq)));
    return o;
}
```

Converts `CompilationSummary` into JSON: attempts, succeeded, failed, warnings, errors, rounded success rate and errors per attempt, and the error-code frequency map.

## 69. Ihsan contributed this code: added two-decimal rounding

**File:** `src/main/java/com/team/telemetry/export/JsonSerialiser.java`

```java
private static double round(double v) {
    return Math.round(v * 100.0) / 100.0;
}
```

`round` multiplies by 100, rounds and divides by 100 to keep ratios in the JSON to two decimal places.

## 70. Gabriella contributed this code: added the PDF styling constants and fonts

**File:** `src/main/java/com/team/telemetry/export/PdfExporter.java`

```java
/** Renders the end-of-session PDF: session summary, active vs idle time, compile errors, timeline. */
public class PdfExporter implements Exporter {
    static final int MAX_TIMELINE_ROWS = 100;
    private static final Color HEADER_BG = new Color(226, 234, 246);
    private static final Color ACTIVE = new Color(46, 160, 67);
    private static final Color IDLE = new Color(190, 190, 190);
    private static final Color ERROR_BAR = new Color(207, 60, 60);

    private final Font titleFont = FontFactory.getFont(FontFactory.HELVETICA_BOLD, 20f, Color.BLACK);
    private final Font h2Font = FontFactory.getFont(FontFactory.HELVETICA_BOLD, 13f, Color.BLACK);
    private final Font bodyFont = FontFactory.getFont(FontFactory.HELVETICA, 10f, Color.BLACK);
    private final Font boldFont = FontFactory.getFont(FontFactory.HELVETICA_BOLD, 10f, Color.BLACK);
```

Defines the report's look using OpenPDF: the maximum timeline rows (100), colours for table headers, active time, idle time and error bars, and Helvetica fonts for title, section headings, body and bold text.

## 71. Gabriella contributed this code: added PDF file export

**File:** `src/main/java/com/team/telemetry/export/PdfExporter.java`

```java
@Override
public String fileExtension() { return "pdf"; }

@Override
public void export(ReportData data, Path target) throws IOException {
    Path parent = target.toAbsolutePath().getParent();
    if (parent != null) {
        Files.createDirectories(parent);
    }
    try (OutputStream out = Files.newOutputStream(target)) {
        write(data, out);
    }
}
```

Implements `Exporter` for PDF (extension `pdf`). `export` creates the parent directory if needed, opens an output stream to the target and calls `write`.

## 72. Gabriella contributed this code: added PDF document assembly

**File:** `src/main/java/com/team/telemetry/export/PdfExporter.java`

```java
public void write(ReportData data, OutputStream out) throws IOException {
    Document document = new Document(PageSize.A4, 40, 40, 50, 50);
    try {
        PdfWriter.getInstance(document, out);
        document.open();
        document.add(new Paragraph("BirdWatch Report", titleFont));
        document.add(spacer());
        addSession(document, data.getSession());
        addActivity(document, data.getActivity());
        addCompilation(document, data.getCompilation());
        addTimeline(document, data.getTimeline());
    } catch (DocumentException e) {
        throw new IOException("Could not build PDF report", e);
    } finally {
        if (document.isOpen()) {
            document.close();
        }
    }
}
```

`write` creates an A4 `Document` with margins, adds the title and then the session, activity, compilation and timeline sections. A `DocumentException` is rethrown as an `IOException`, and a `finally` block closes the document if it is still open.

## 73. Gabriella contributed this code: added the PDF session summary section

**File:** `src/main/java/com/team/telemetry/export/PdfExporter.java`

```java
private void addSession(Document doc, SessionMetadata s) throws DocumentException {
    doc.add(new Paragraph("Session", h2Font));
    PdfPTable t = table(30f, 70f);
    row(t, "Student ID", s.getStudentId());
    row(t, "Project", s.getProjectName().isEmpty() ? "-" : s.getProjectName());
    row(t, "Start", s.getStartTime().toString());
    row(t, "End", s.getEndTime().toString());
    row(t, "Duration", DurationFormatter.format(s.getDurationSeconds() * 1000));
    row(t, "Compilation attempts", String.valueOf(s.getTotalCompilationAttempts()));
    row(t, "Total events", String.valueOf(s.getTotalEvents()));
    doc.add(t);
    doc.add(spacer());
}
```

Adds the "Session" heading and a two-column table with student id, project (or `-` when empty), start and end times, formatted duration, compile attempts and total events.

## 74. Gabriella contributed this code: added the PDF active and idle statistics table

**File:** `src/main/java/com/team/telemetry/export/PdfExporter.java`

```java
private void addActivity(Document doc, ActivitySummary a) throws DocumentException {
    doc.add(new Paragraph("Active vs idle time", h2Font));
    PdfPTable t = table(30f, 70f);
    row(t, "Active time", DurationFormatter.format(a.activeMillis()));
    row(t, "Idle time", DurationFormatter.format(a.idleMillis()));
    row(t, "Active ratio", String.format("%.0f%%", a.activeRatio() * 100));
    row(t, "Edits recorded", String.valueOf(a.editCount()));
    row(t, "Characters added / removed", a.charsAdded() + " / " + a.charsRemoved());
    row(t, "Typing cadence", String.format("%.1f chars per active minute", a.charsPerActiveMinute()));
    row(t, "Edit frequency", String.format("%.1f edits per active minute", a.editsPerActiveMinute()));
    doc.add(t);
```

Adds the "Active vs idle time" heading and a table with active time, idle time, active ratio as a percentage, edit count, characters added and removed, typing cadence and edit frequency.

## 75. Gabriella contributed this code: added the PDF active versus idle bar

**File:** `src/main/java/com/team/telemetry/export/PdfExporter.java`

```java
    if (a.totalMillis() > 0) {
        doc.add(new Paragraph("Green = active, grey = idle", bodyFont));
        PdfPTable wrapper = new PdfPTable(1);
        wrapper.setWidthPercentage(100);
        wrapper.addCell(barCell(a.activeRatio(), ACTIVE, IDLE));
        doc.add(wrapper);
    } else {
        doc.add(new Paragraph("No activity was recorded.", bodyFont));
    }
    doc.add(spacer());
}
```

If any time was recorded, prints a green-versus-grey legend and a single-cell table containing a proportional bar of the active ratio. Otherwise it prints "No activity was recorded.", then adds spacing.

## 76. Gabriella contributed this code: added the PDF compilation summary table

**File:** `src/main/java/com/team/telemetry/export/PdfExporter.java`

```java
private void addCompilation(Document doc, CompilationSummary c) throws DocumentException {
    doc.add(new Paragraph("Compilation", h2Font));
    PdfPTable t = table(30f, 70f);
    row(t, "Attempts", String.valueOf(c.attempts()));
    row(t, "Succeeded / failed", c.succeeded() + " / " + c.failed());
    row(t, "Success rate", String.format("%.0f%%", c.successRate() * 100));
    row(t, "Errors / warnings", c.errorCount() + " / " + c.warnings());
    doc.add(t);
    doc.add(spacer());
```

Adds the "Compilation" heading and a table with attempts, succeeded/failed, success rate as a percentage and errors/warnings.

## 77. Gabriella contributed this code: added the PDF compilation error frequency table

**File:** `src/main/java/com/team/telemetry/export/PdfExporter.java`

```java
    doc.add(new Paragraph("Compilation error frequency", h2Font));
    Map<String, Integer> freq = c.errorFrequency();
    if (freq.isEmpty()) {
        doc.add(new Paragraph("No compilation errors were recorded.", bodyFont));
    } else {
        int max = freq.values().stream().mapToInt(Integer::intValue).max().orElse(1);
        PdfPTable ft = new PdfPTable(new float[] {50f, 10f, 40f});
        ft.setWidthPercentage(100);
        ft.addCell(headerCell("Error code"));
        ft.addCell(headerCell("Count"));
        ft.addCell(headerCell("Share"));
        for (Map.Entry<String, Integer> e : freq.entrySet()) {
            ft.addCell(cell(e.getKey(), bodyFont));
            ft.addCell(cell(String.valueOf(e.getValue()), bodyFont));
            ft.addCell(barCell((double) e.getValue() / max, ERROR_BAR, null));
        }
        doc.add(ft);
    }
    doc.add(spacer());
}
```

Adds the "Compilation error frequency" section. With no errors it prints a message. Otherwise it builds a three-column table of error code, count and a red bar scaled against the most frequent error.

## 78. Gabriella contributed this code: added the PDF class and method progression table

**File:** `src/main/java/com/team/telemetry/export/PdfExporter.java`

```java
private void addTimeline(Document doc, List<TimelineEntry> timeline) throws DocumentException {
    doc.add(new Paragraph("Class and method progression", h2Font));
    if (timeline.isEmpty()) {
        doc.add(new Paragraph("No class creations or method definitions were recorded.", bodyFont));
        return;
    }
    PdfPTable t = new PdfPTable(new float[] {15f, 20f, 30f, 35f});
    t.setWidthPercentage(100);
    t.addCell(headerCell("Offset"));
    t.addCell(headerCell("Event"));
    t.addCell(headerCell("Class"));
    t.addCell(headerCell("Method"));
    int shown = Math.min(timeline.size(), MAX_TIMELINE_ROWS);
    for (int i = 0; i < shown; i++) {
        TimelineEntry e = timeline.get(i);
        t.addCell(cell(DurationFormatter.format(e.offsetSeconds() * 1000), bodyFont));
        t.addCell(cell(e.type().name(), bodyFont));
        t.addCell(cell(e.className() == null ? "-" : e.className(), bodyFont));
        t.addCell(cell(e.methodName() == null ? "-" : e.methodName(), bodyFont));
    }
    doc.add(t);
    if (timeline.size() > shown) {
        doc.add(new Paragraph("... and " + (timeline.size() - shown) + " more (see the JSON export).", bodyFont));
    }
}
```

Adds the progression section with columns for offset, event, class and method. Empty timelines produce a message; otherwise up to 100 rows are shown, with `-` for missing values, followed by a note pointing to the JSON export if rows were omitted.

## 79. Gabriella contributed this code: added PDF layout helpers for spacing, tables and label rows

**File:** `src/main/java/com/team/telemetry/export/PdfExporter.java`

```java
// ---- helpers ----
private static Paragraph spacer() {
    return new Paragraph(" ");
}

private PdfPTable table(float... widths) throws DocumentException {
    PdfPTable t = new PdfPTable(widths);
    t.setWidthPercentage(100);
    return t;
}

private void row(PdfPTable t, String label, String value) {
    PdfPCell l = cell(label, boldFont);
    l.setBackgroundColor(HEADER_BG);
    t.addCell(l);
    t.addCell(cell(value, bodyFont));
}
```

`spacer` makes a blank paragraph, `table` creates a full-width table with the given column widths and `row` adds a shaded bold label cell and a value cell.

## 80. Gabriella contributed this code: added PDF header and text cell helpers

**File:** `src/main/java/com/team/telemetry/export/PdfExporter.java`

```java
private PdfPCell headerCell(String text) {
    PdfPCell c = cell(text, boldFont);
    c.setBackgroundColor(HEADER_BG);
    return c;
}

private static PdfPCell cell(String text, Font font) {
    PdfPCell c = new PdfPCell(new Phrase(text == null ? "" : text, font));
    c.setPadding(4f);
    return c;
}
```

`headerCell` makes a shaded bold header cell and `cell` makes a padded cell from text and a font, treating null text as empty.

## 81. Gabriella contributed this code: added the PDF proportional bar

**File:** `src/main/java/com/team/telemetry/export/PdfExporter.java`

```java
/** A horizontal bar built from a nested two-cell table, so no low-level drawing is needed. */
private static PdfPCell barCell(double fraction, Color fill, Color rest) {
    int filled = (int) Math.round(Math.max(0.0, Math.min(1.0, fraction)) * 100);
    PdfPTable bar;
    try {
        if (filled <= 0 || filled >= 100) {
            bar = new PdfPTable(1);
            bar.addCell(solid(filled >= 100 ? fill : rest));
        } else {
            bar = new PdfPTable(new float[] {filled, 100 - filled});
            bar.addCell(solid(fill));
            bar.addCell(solid(rest));
        }
    } catch (DocumentException e) {
        throw new IllegalStateException(e);
    }
    bar.setWidthPercentage(100);
    PdfPCell wrapper = new PdfPCell(bar);
    wrapper.setPadding(4f);
    wrapper.setVerticalAlignment(Element.ALIGN_MIDDLE);
    return wrapper;
}
```

`barCell` draws a horizontal bar using a nested table, so no low-level drawing is needed. The fraction is clamped to 0-1 and converted to a percentage. Fully filled or empty bars use one cell and partial bars use two cells with widths in that ratio.

## 82. Gabriella contributed this code: added the solid colour bar segment

**File:** `src/main/java/com/team/telemetry/export/PdfExporter.java`

```java
private static PdfPCell solid(Color color) {
    PdfPCell c = new PdfPCell(new Phrase(" "));
    c.setBorder(Rectangle.NO_BORDER);
    c.setFixedHeight(10f);
    if (color != null) {
        c.setBackgroundColor(color);
    }
    return c;
}
```

`solid` creates a borderless, fixed-height (10pt) cell filled with a colour, or unfilled if the colour is null. It is the building block for `barCell`.

## 83. Ihsan contributed this code: added the telemetry service facade wiring

**File:** `src/main/java/com/team/telemetry/TelemetryService.java`

```java
/** Facade: wires the whole BlueJ-independent pipeline together using constructor injection. */
public class TelemetryService {
    private static final DateTimeFormatter STAMP = DateTimeFormatter.ofPattern("yyyyMMdd-HHmmss").withZone(ZoneOffset.UTC);

    public record ExportResult(Path json, Path pdf) { }

    private final Clock clock;
    private final SessionManager session;
    private final InMemoryEventRepository repository = new InMemoryEventRepository();
    private final TelemetryRecorder recorder;
    private final EditTracker editTracker;
    private final ReportDataAssembler assembler;
    private final JsonExporter jsonExporter = new JsonExporter(new JsonSerialiser());
    private final PdfExporter pdfExporter = new PdfExporter();
    private boolean ended;

    public TelemetryService(Clock clock, String studentId, Duration idleThreshold) {
        this.clock = clock;
        this.session = new SessionManager(clock, studentId);
        EventBus bus = new EventBus();
        bus.subscribe(repository);
        this.recorder = new TelemetryRecorder(new TelemetryEventFactory(clock), bus, new CompileErrorClassifier());
        this.editTracker = new EditTracker(recorder, new SourceScanner());
        this.assembler = new ReportDataAssembler(repository, session,
                new ActivityAnalyzer(new ThresholdIdleStrategy(idleThreshold)),
                new CompilationAnalyzer(), new TimelineAnalyzer(), clock);
    }
```

Implements the Facade pattern. The constructor builds the whole BlueJ-independent pipeline with constructor injection: session manager, event bus with the in-memory repository subscribed, recorder (with factory and classifier), edit tracker (with scanner) and report assembler (with the three analyzers and a threshold idle strategy). It also defines the timestamp pattern and `ExportResult` record.

## 84. Ihsan contributed this code: added session start and idempotent end control

**File:** `src/main/java/com/team/telemetry/TelemetryService.java`

```java
public void start() {
    session.start();
    recorder.sessionStarted(session.getStudentId());
}

public synchronized void end() {
    if (!ended) {
        ended = true;
        recorder.sessionEnded();
    }
}
```

`start` resets the session clock and records `SESSION_STARTED`. `end` is `synchronized` and guarded by a flag so `SESSION_ENDED` is recorded only once, even if shutdown paths run twice.

## 85. Ihsan contributed this code: added facade accessors

**File:** `src/main/java/com/team/telemetry/TelemetryService.java`

```java
public TelemetryRecorder recorder() { return recorder; }
public EditTracker editTracker() { return editTracker; }
public void setProjectName(String name) { session.setProjectName(name); }
public ReportData buildReport() { return assembler.assemble(); }
```

Exposes the recorder and edit tracker to the BlueJ adapters, forwards the project name to the session manager and provides `buildReport()`.

## 86. Ihsan contributed this code: added combined JSON and PDF export

**File:** `src/main/java/com/team/telemetry/TelemetryService.java`

```java
/** Writes telemetry-yyyyMMdd-HHmmss.json and .pdf into the directory. */
public ExportResult export(Path directory) throws IOException {
    ReportData data = buildReport();
    String base = "telemetry-" + STAMP.format(clock.instant());
    Path json = directory.resolve(base + "." + jsonExporter.fileExtension());
    Path pdf = directory.resolve(base + "." + pdfExporter.fileExtension());
    jsonExporter.export(data, json);
    pdfExporter.export(data, pdf);
    return new ExportResult(json, pdf);
}
```

`export` builds the report data once, creates a base file name `telemetry-yyyyMMdd-HHmmss` from the current time and writes both the `.json` and `.pdf` files into the target directory, returning their paths in an `ExportResult`.

## 87. Jibril contributed this code: added open package tracking

**File:** `src/main/java/com/team/telemetry/bluej/OpenPackageRegistry.java`

```java
/** Remembers which BlueJ packages are open so the editor poller knows where to look. */
public class OpenPackageRegistry {
    private final Set<BPackage> packages = ConcurrentHashMap.newKeySet();

    public void add(BPackage p) { packages.add(p); }
    public void remove(BPackage p) { packages.remove(p); }
    public boolean isEmpty() { return packages.isEmpty(); }
    public Collection<BPackage> snapshot() { return new ArrayList<>(packages); }
}
```

A thread-safe set of open BlueJ packages with `add`, `remove`, `isEmpty` and `snapshot` (a copy). The editor poller uses it to know where to look and the package adapter uses it to detect that the last package closed.

## 88. Gabriella contributed this code: added compile adapter setup and file name extraction

**File:** `src/main/java/com/team/telemetry/bluej/BlueJCompileAdapter.java`

```java
/** Adapter pattern: BlueJ CompileListener -> TelemetryRecorder calls. */
public class BlueJCompileAdapter implements CompileListener {
    private final TelemetryRecorder recorder;

    public BlueJCompileAdapter(TelemetryRecorder recorder) {
        this.recorder = recorder;
    }

    private static List<String> names(CompileEvent e) {
        List<String> names = new ArrayList<>();
        File[] files = e.getFiles();
        if (files != null) {
            for (File f : files) {
                names.add(f.getName());
            }
        }
        return names;
    }
```

Adapter pattern: implements BlueJ's `CompileListener` and forwards to `TelemetryRecorder`. The private `names` helper turns the event's `File[]` into a list of file names, tolerating null.

## 89. Gabriella contributed this code: added compile event translation

**File:** `src/main/java/com/team/telemetry/bluej/BlueJCompileAdapter.java`

```java
@Override
public void compileStarted(CompileEvent e) {
    recorder.compileStarted(names(e), e.isUserGeneratedCompilation());
}

@Override
public void compileError(CompileEvent e) {
    recorder.compileError(names(e), e.getErrorLineNumber(), e.getErrorMessage(), e.isUserGeneratedCompilation());
}

@Override
public void compileWarning(CompileEvent e) {
    recorder.compileWarning(names(e), e.getErrorLineNumber(), e.getErrorMessage(), e.isUserGeneratedCompilation());
}

@Override
public void compileSucceeded(CompileEvent e) {
    recorder.compileSucceeded(names(e), e.isUserGeneratedCompilation());
}

@Override
public void compileFailed(CompileEvent e) {
    recorder.compileFailed(names(e), e.isUserGeneratedCompilation());
}
```

Each callback (started, error, warning, succeeded, failed) calls the matching recorder method with the file names, the error line and message where relevant, and BlueJ's `isUserGeneratedCompilation()` flag.

## 90. Ihsan contributed this code: added class adapter setup and class state change translation

**File:** `src/main/java/com/team/telemetry/bluej/BlueJClassAdapter.java`

```java
/** Adapter pattern: BlueJ ClassListener -> TelemetryRecorder calls. */
public class BlueJClassAdapter implements ClassListener {
    private static final Logger LOG = Logger.getLogger(BlueJClassAdapter.class.getName());
    private final TelemetryService service;

    public BlueJClassAdapter(TelemetryService service) {
        this.service = service;
    }

    @Override
    public void classStateChanged(ClassEvent event) {
        try {
            service.recorder().classStateChanged(event.getBClass().getName(), event.isClassCompiled(), event.hasError());
        } catch (Exception e) {
            LOG.log(Level.WARNING, "classStateChanged failed", e);
        }
    }
```

Adapter pattern: implements BlueJ's `ClassListener`. `classStateChanged` passes the class name, compiled flag and error flag to the recorder, with exceptions caught and logged so a telemetry bug cannot disturb BlueJ.

## 91. Ihsan contributed this code: added class rename translation

**File:** `src/main/java/com/team/telemetry/bluej/BlueJClassAdapter.java`

```java
@Override
public void classNameChanged(ClassEvent event) {
    try {
        String oldName = event.getOldName();
        service.editTracker().forget(oldName);
        service.recorder().classRenamed(oldName, event.getBClass().getName());
    } catch (Exception e) {
        LOG.log(Level.WARNING, "classNameChanged failed", e);
    }
}
```

On a rename it clears the edit tracker's state for the old name and records the rename with old and new names, all inside a `try/catch` that logs failures.

## 92. Ihsan contributed this code: added class removal translation

**File:** `src/main/java/com/team/telemetry/bluej/BlueJClassAdapter.java`

```java
@Override
public void classRemoved(ClassEvent event) {
    try {
        String name = event.getBClass().getName();
        service.editTracker().forget(name);
        service.recorder().classRemoved(name);
    } catch (Exception e) {
        LOG.log(Level.WARNING, "classRemoved failed", e);
    }
}
```

On removal it clears the edit tracker's state for the class and records `CLASS_REMOVED`, with failures logged instead of thrown.

## 93. Jibril contributed this code: added method invocation result translation

**File:** `src/main/java/com/team/telemetry/bluej/BlueJInvocationAdapter.java`

```java
/** Adapter pattern: BlueJ InvocationFinishedListener -> TelemetryRecorder calls. */
public class BlueJInvocationAdapter implements InvocationFinishedListener {
    private static final Logger LOG = Logger.getLogger(BlueJInvocationAdapter.class.getName());
    private final TelemetryRecorder recorder;

    public BlueJInvocationAdapter(TelemetryRecorder recorder) {
        this.recorder = recorder;
    }

    @Override
    public void invocationFinished(InvocationFinishedEvent e) {
        try {
            String[] params = e.getParameters();
            List<String> parameters = params == null ? Collections.emptyList() : Arrays.asList(params);
            Object result = e.getResult();
            recorder.invocationFinished(e.getClassName(), e.getObjectName(), e.getMethodName(),
                    e.getEventType().name(), parameters, result == null ? null : String.valueOf(result));
        } catch (Exception ex) {
            LOG.log(Level.WARNING, "invocationFinished failed", ex);
        }
    }
```

Adapter pattern: implements `InvocationFinishedListener`. It reads the class, object and method names, parameters (null becomes an empty list), exit type name and result (converted to a string) and calls `recorder.invocationFinished`. Failures are caught and logged.

## 94. Jibril contributed this code: added package adapter setup

**File:** `src/main/java/com/team/telemetry/bluej/BlueJPackageAdapter.java`

```java
/** Adapter pattern: BlueJ PackageListener -> TelemetryRecorder calls. */
public class BlueJPackageAdapter implements PackageListener {
    private static final Logger LOG = Logger.getLogger(BlueJPackageAdapter.class.getName());

    private final TelemetryService service;
    private final OpenPackageRegistry registry;
    private final Runnable onLastPackageClosed;

    public BlueJPackageAdapter(TelemetryService service, OpenPackageRegistry registry, Runnable onLastPackageClosed) {
        this.service = service;
        this.registry = registry;
        this.onLastPackageClosed = onLastPackageClosed;
    }
```

Adapter pattern: implements `PackageListener`. It holds the service, the open-package registry and a `Runnable` to run when the last package closes.

## 95. Jibril contributed this code: added project open handling

**File:** `src/main/java/com/team/telemetry/bluej/BlueJPackageAdapter.java`

```java
@Override
public void packageOpened(PackageEvent event) {
    try {
        BPackage pkg = event.getPackage();
        String project = pkg.getProject().getName();
        service.setProjectName(project);
        service.recorder().projectOpened(project, pkg.getName());
        List<String> existing = new ArrayList<>();
        for (BClass c : pkg.getClasses()) {
            existing.add(c.getName());
        }
        service.recorder().registerExistingClasses(existing);
        registry.add(pkg);
    } catch (Exception e) {
        LOG.log(Level.WARNING, "packageOpened failed", e);
    }
}
```

When a package opens, it records the project name on the service, records `PROJECT_OPENED`, registers the package's existing classes (so they are not counted as created) and adds the package to the registry. Errors are logged.

## 96. Jibril contributed this code: added project close handling and last-package export trigger

**File:** `src/main/java/com/team/telemetry/bluej/BlueJPackageAdapter.java`

```java
@Override
public void packageClosing(PackageEvent event) {
    try {
        BPackage pkg = event.getPackage();
        service.recorder().projectClosing(pkg.getProject().getName(), pkg.getName());
        registry.remove(pkg);
    } catch (Exception e) {
        LOG.log(Level.WARNING, "packageClosing failed", e);
    }
    if (registry.isEmpty()) {
        onLastPackageClosed.run();
    }
}
```

When a package is closing, it records `PROJECT_CLOSED` and removes the package from the registry. If no packages remain open it runs the callback, which the extension uses to export the report.

## 97. Gabriella contributed this code: added the editor poller setup

**File:** `src/main/java/com/team/telemetry/bluej/EditorPoller.java`

```java
/**
 * The extensions API has no keystroke/document listener, so open Java editors are polled and their text
 * is handed to the (BlueJ-independent) EditTracker, which turns differences into EDIT events.
 */
public class EditorPoller {
    private static final Logger LOG = Logger.getLogger(EditorPoller.class.getName());

    private final Supplier<Collection<BPackage>> packages;
    private final EditTracker tracker;
    private final long periodMillis;
    private final ScheduledExecutorService executor = Executors.newSingleThreadScheduledExecutor(r -> {
        Thread t = new Thread(r, "telemetry-editor-poller");
        t.setDaemon(true);
        return t;
    });
    private volatile boolean failureLogged;

    public EditorPoller(Supplier<Collection<BPackage>> packages, EditTracker tracker, long periodMillis) {
        this.packages = packages;
        this.tracker = tracker;
        this.periodMillis = periodMillis;
    }
```

Because the extensions API has no document listener, this class polls open editors. It receives a supplier of open packages, the `EditTracker` and a period, and creates a single-thread scheduled executor whose thread is a named daemon so it never keeps BlueJ alive. A flag limits failure logging to once.

## 98. Gabriella contributed this code: added poller start and stop

**File:** `src/main/java/com/team/telemetry/bluej/EditorPoller.java`

```java
public void start() {
    executor.scheduleWithFixedDelay(this::pollOnce, periodMillis, periodMillis, TimeUnit.MILLISECONDS);
}

public void stop() {
    executor.shutdownNow();
}
```

`start` schedules `pollOnce` with a fixed delay after each run, using the period for both the initial delay and the interval. `stop` shuts the executor down immediately.

## 99. Gabriella contributed this code: added the editor polling pass

**File:** `src/main/java/com/team/telemetry/bluej/EditorPoller.java`

```java
void pollOnce() {
    for (BPackage pkg : packages.get()) {
        try {
            for (BClass cls : pkg.getClasses()) {
                JavaEditor editor = cls.getJavaEditorIfOpen();
                if (editor != null) {
                    tracker.onSnapshot(cls.getName(), readText(editor));
                }
            }
        } catch (Exception e) {
            if (!failureLogged) {
                failureLogged = true;
                LOG.log(Level.WARNING, "Editor polling failed (logged once)", e);
            }
        }
    }
}
```

`pollOnce` goes through each open package and each class, and for any class with an open Java editor reads the text and passes it to `tracker.onSnapshot`. Exceptions are caught and logged only the first time to avoid flooding the log.

## 100. Gabriella contributed this code: added editor text reading

**File:** `src/main/java/com/team/telemetry/bluej/EditorPoller.java`

```java
private static String readText(JavaEditor editor) {
    TextLocation end = editor.getTextLocationFromOffset(editor.getTextLength());
    return editor.getText(new TextLocation(0, 0), end);
}
```

`readText` finds the text location at the end of the document and returns the full editor text from position (0, 0) to that end.

## 101. Ihsan contributed this code: added the Export BirdWatch Report menu item

**File:** `src/main/java/com/team/telemetry/bluej/TelemetryMenu.java`

```java
/** Adds Tools > "Export BirdWatch Report". A fresh MenuItem is returned on every call (JavaFX requirement). */
public class TelemetryMenu extends MenuGenerator {
    private final Runnable exportAction;

    public TelemetryMenu(Runnable exportAction) {
        this.exportAction = exportAction;
    }

    @Override
    public MenuItem getToolsMenuItem(BPackage bPackage) {
        MenuItem item = new MenuItem("Export BirdWatch Report");
        item.setOnAction(event -> exportAction.run());
        return item;
    }
}
```

Extends BlueJ's `MenuGenerator` to add Tools > "Export BirdWatch Report". A fresh JavaFX `MenuItem` is created on each call (a JavaFX requirement) and its action runs the supplied export `Runnable`.

## 102. Ihsan contributed this code: added the extension entry point and background export executor

**File:** `src/main/java/com/team/telemetry/bluej/TelemetryExtension.java`

```java
/**
 * Entry point named in the jar manifest (Main-Class). The only class that wires BlueJ to the telemetry core.
 *
 * BlueJ extension properties (stored in BlueJ's properties file): "studentId", "outputDir", "idleSeconds".
 */
public class TelemetryExtension extends Extension {
    private static final Logger LOG = Logger.getLogger(TelemetryExtension.class.getName());
    private static final long POLL_MILLIS = 500;

    private TelemetryService service;
    private EditorPoller poller;
    private Path outputDir;
    private final ExecutorService exportExecutor = Executors.newSingleThreadExecutor(r -> {
        Thread t = new Thread(r, "telemetry-export");
        t.setDaemon(true);
        return t;
    });
```

The class named in the jar manifest and the only one that wires BlueJ to the telemetry core. It defines a logger, the 500 ms poll interval, fields for the service, poller and output directory, and a single-thread daemon executor for exports. The Javadoc lists the extension properties `studentId`, `outputDir` and `idleSeconds`.

## 103. Ihsan contributed this code: added extension startup configuration and service creation

**File:** `src/main/java/com/team/telemetry/bluej/TelemetryExtension.java`

```java
@Override
public void startup(BlueJ bluej) {
    String studentId = bluej.getExtensionPropertyString("studentId", "STUDENT_ID_PLACEHOLDER");
    outputDir = Path.of(bluej.getExtensionPropertyString("outputDir",
            Path.of(System.getProperty("user.home"), "bluej").toString()));
    long idleSeconds = parseLong(bluej.getExtensionPropertyString("idleSeconds", "30"), 30);

    service = new TelemetryService(Clock.systemUTC(), studentId, Duration.ofSeconds(idleSeconds));
    service.start();
```

`startup` reads `studentId` (default placeholder), `outputDir` (default `bluej` under the user's home directory) and `idleSeconds` (default 30), creates the `TelemetryService` with a UTC clock and idle threshold and starts the session.

## 104. Ihsan contributed this code: added listener registration and editor polling start

**File:** `src/main/java/com/team/telemetry/bluej/TelemetryExtension.java`

```java
    OpenPackageRegistry registry = new OpenPackageRegistry();
    bluej.addPackageListener(new BlueJPackageAdapter(service, registry, () -> exportAsync(false)));
    bluej.addClassListener(new BlueJClassAdapter(service));
    bluej.addCompileListener(new BlueJCompileAdapter(service.recorder()));
    bluej.addInvocationFinishedListener(new BlueJInvocationAdapter(service.recorder()));
    bluej.setMenuGenerator(new TelemetryMenu(() -> exportAsync(true)));

    poller = new EditorPoller(registry::snapshot, service.editTracker(), POLL_MILLIS);
    poller.start();
}
```

Registers the package, class, compile and invocation adapters with BlueJ and installs the tools menu. A package-closed callback and the menu each call `exportAsync`. Finally it creates and starts the `EditorPoller` using the registry's snapshot.

## 105. Ihsan contributed this code: added background report export

**File:** `src/main/java/com/team/telemetry/bluej/TelemetryExtension.java`

```java
/** Exports on a background thread so BlueJ's JavaFX thread is never blocked. */
private void exportAsync(boolean notifyUser) {
    exportExecutor.submit(() -> {
        try {
            TelemetryService.ExportResult result = service.export(outputDir);
            if (notifyUser) {
                Platform.runLater(() -> new Alert(Alert.AlertType.INFORMATION,
                        "Telemetry saved:\n" + result.json() + "\n" + result.pdf(), ButtonType.OK).show());
            }
        } catch (Exception e) {
            LOG.log(Level.WARNING, "Telemetry export failed", e);
        }
    });
}
```

`exportAsync` submits the export to the executor so BlueJ's JavaFX thread is never blocked. If the user requested it, a JavaFX alert (via `Platform.runLater`) shows the saved file paths. Failures are logged.

## 106. Ihsan contributed this code: added shutdown and final export

**File:** `src/main/java/com/team/telemetry/bluej/TelemetryExtension.java`

```java
@Override
public void terminate() {
    if (poller != null) {
        poller.stop();
    }
    if (service != null) {
        service.end();
        try {
            service.export(outputDir); // final report at end of session
        } catch (Exception e) {
            LOG.log(Level.WARNING, "Final telemetry export failed", e);
        }
    }
    exportExecutor.shutdown();
}
```

`terminate` stops the poller, ends the session, writes a final report synchronously (logging any failure) and shuts down the export executor.

## 107. Ihsan contributed this code: added extension compatibility and descriptive metadata

**File:** `src/main/java/com/team/telemetry/bluej/TelemetryExtension.java`

```java
@Override
public boolean isCompatible() {
    return getExtensionsAPIVersionMajor() >= 3;
}

@Override
public String getVersion() { return "1.0.0"; }

@Override
public String getName() { return "BirdWatch"; }

@Override
public String getDescription() {
    return "Records coding telemetry and exports a JSON file and PDF report";
}

@Override
public URL getURL() { return null; }
```

`isCompatible` requires Extensions API major version 3 or higher. `getVersion`, `getName`, `getDescription` and `getURL` give BlueJ the extension's metadata (the URL is null).

## 108. Ihsan contributed this code: added safe numeric property parsing

**File:** `src/main/java/com/team/telemetry/bluej/TelemetryExtension.java`

```java
private static long parseLong(String s, long fallback) {
    try {
        return Long.parseLong(s.trim());
    } catch (NumberFormatException e) {
        return fallback;
    }
}
```

`parseLong` trims and parses a property value, returning a fallback if it is not a valid number, so a bad `idleSeconds` cannot stop startup.
