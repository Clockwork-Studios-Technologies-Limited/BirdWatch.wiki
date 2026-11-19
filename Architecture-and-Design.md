## Overview

The solution is split so that **only the `bluej` package knows about BlueJ**. Everything else is plain Java that can be unit tested without BlueJ running. Data flows one way: BlueJ callbacks become recorder calls, the recorder publishes events on a bus, a repository stores them, analyzers summarise them and exporters write the result.

<img width="1472" height="217" alt="Event Flow Diagram" src="https://github.com/user-attachments/assets/01bcdd03-6750-4267-be86-f4b5c0fd1af3" />

### Class diagram of the overall solution

Records (`ActivitySummary`, `CompilationSummary`, `TimelineEntry`), the BlueJ adapters and small helpers are omitted for readability; they appear in the pattern diagrams and the [API Reference](API-Reference).

<img width="1266" height="1017" alt="Class Diagram" src="https://github.com/user-attachments/assets/e56f2ab4-365f-443b-b1fe-6d860a8daf59" />

## Design patterns

Six patterns are used (the rubric requires at least three, and Singleton is deliberately not used). Each section names the exact classes and methods, with links to the annotated source and the contribution-log entry that explains the code.

### 1. Observer: `EventBus` and `EventSubscriber`

**Intent here:** event producers (the recorder) must not know who consumes events. Any number of subscribers can be attached to the bus; today the only one is the repository, but a live dashboard or a logger could be added without touching the producers.

<img width="328" height="776" alt="Observer Design Pattern Diagram" src="https://github.com/user-attachments/assets/43f255c8-b19d-47c6-bbd4-63e2b766296f" />

**Where applied:** observer interface [#13](Code-Contribution-Log#13-ihsan-contributed-this-code-added-the-event-subscriber-contract) ([`EventSubscriber` L6-10](../src/main/java/com/team/telemetry/core/bus/EventSubscriber.java)); subject registration [#14](Code-Contribution-Log#14-ihsan-contributed-this-code-added-subscriber-registration-on-the-event-bus); notification [#15](Code-Contribution-Log#15-ihsan-contributed-this-code-added-fault-isolated-event-publishing); concrete subscriber [#17](Code-Contribution-Log#17-jibril-contributed-this-code-added-thread-safe-in-memory-event-storage); wiring (`bus.subscribe(repository)`) [#109](Code-Contribution-Log#109-ihsan-contributed-this-code-added-the-telemetry-service-facade-wiring).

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

**Annotated:** `publish` loops over a copy-on-write list of subscribers and calls `onEvent` on each. The `try/catch` around each call means one faulty subscriber cannot stop the others.

**Benefits:** loose coupling between recording and storage; new consumers need no changes to the recorder; failures are isolated (proved by [#19](Code-Contribution-Log#19-jibril-contributed-this-code-added-unit-tests-for-event-bus-delivery-fault-isolation-and-unsubscribing)).

### 2. Factory: `TelemetryEventFactory`

**Intent here:** every event needs a unique, increasing id and a trustworthy timestamp. Centralising creation guarantees both, and because the `Clock` is injected, tests can control time exactly.

<img width="465" height="623" alt="Factory Design Pattern Diagram" src="https://github.com/user-attachments/assets/fc33e0a3-5f0c-41a6-9a7c-698d23e078d5" />

**Where applied:** [#7](Code-Contribution-Log#7-gabriella-contributed-this-code-added-the-sequential-time-stamped-event-factory) (sequence and clock), [#8](Code-Contribution-Log#8-gabriella-contributed-this-code-added-the-keyvalue-shorthand-for-building-event-data) (`of` and `data`); used by `TelemetryRecorder.emit` [#35](Code-Contribution-Log#35-ihsan-contributed-this-code-added-the-recorder-entry-point-that-publishes-events-onto-the-bus).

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

**Annotated:** the `AtomicLong` makes id assignment thread-safe (BlueJ callbacks and the poller run on different threads); `clock.instant()` stamps the event; the `TelemetryEvent` constructor then freezes the data map.

**Benefits:** one place to change id/timestamp policy; deterministic tests ([#9](Code-Contribution-Log#9-jibril-contributed-this-code-added-a-manually-advanceable-test-clock)); callers never construct events by hand.

### 3. Builder: `SessionMetadata.Builder` and `ReportData.Builder`

**Intent here:** both objects are immutable and have many fields, several optional. Builders give readable construction without telescoping constructors.

<img width="1177" height="470" alt="Builder Design Pattern Diagram" src="https://github.com/user-attachments/assets/96083f14-ca04-4979-8be7-8dd8d040e28e" />

**Where applied:** [#23](Code-Contribution-Log#23-gabriella-contributed-this-code-added-the-session-metadata-builder) and [#82](Code-Contribution-Log#82-ihsan-contributed-this-code-added-the-report-data-builder); the pre-filled builder from [#25](Code-Contribution-Log#25-ihsan-contributed-this-code-added-a-pre-populated-session-metadata-builder) is completed in [#84](Code-Contribution-Log#84-jibril-contributed-this-code-added-session-metadata-assembly).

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

**Annotated:** `builder()` returns a `Builder` with defaults (placeholder student id, empty project); setters return the builder so calls chain; `build()` creates the immutable `SessionMetadata`, which rejects a missing start or end time.

**Benefits:** readable call sites (see `ReportDataAssembler.assemble`), safe immutability, and validation in one place ([#26](Code-Contribution-Log#26-jibril-contributed-this-code-added-unit-tests-for-session-metadata-and-its-builder)).

### 4. Strategy: `IdleDetectionStrategy` and `Exporter`

**Intent here:** two behaviours need to be swappable. *What counts as idle* varies by instructor, and *which output format* is produced varies by need. Each is an interface with interchangeable implementations.

<img width="943" height="527" alt="Strategy Design Pattern Diagram" src="https://github.com/user-attachments/assets/81404211-7f62-4aea-87bb-c8ee9965964a" />

**Where applied:** idle: [#57](Code-Contribution-Log#57-ihsan-contributed-this-code-added-the-idle-detection-strategy-contract), [#59](Code-Contribution-Log#59-ihsan-contributed-this-code-added-the-threshold-idle-rule), context [#61](Code-Contribution-Log#61-jibril-contributed-this-code-added-the-activity-analyzer-with-an-injectable-idle-strategy); export: [#86](Code-Contribution-Log#86-jibril-contributed-this-code-added-the-exporter-strategy-interface), [#87](Code-Contribution-Log#87-gabriella-contributed-this-code-added-json-file-export), [#97](Code-Contribution-Log#97-gabriella-contributed-this-code-added-pdf-file-export).

```java
@Override
public boolean isIdle(Duration gap) {
    return gap.compareTo(threshold) > 0;
}
```

**Annotated:** `ActivityAnalyzer` never mentions a number of seconds; it asks the strategy whether a gap is idle. `ThresholdIdleStrategy` implements the default rule (gap strictly longer than the threshold, 30 s unless `idleSeconds` is set). Likewise `JsonExporter` and `PdfExporter` both honour the `Exporter` contract.

**Benefits:** a new rule (for example "idle only if no compile or edit for N seconds") or a new format (CSV) is a new class, not an edit to the analyzers or the facade ([#67](Code-Contribution-Log#67-jibril-contributed-this-code-added-activity-analyzer-boundary-and-degenerate-session-tests)).

### 5. Adapter: the `BlueJ*Adapter` classes

**Intent here:** BlueJ's listener interfaces are fixed by the Extensions API. The adapters convert those callbacks into calls on our own, BlueJ-independent `TelemetryRecorder`/`TelemetryService`, so the rest of the system never imports a BlueJ class.

<img width="1188" height="472" alt="Adapter Design Pattern Diagram" src="https://github.com/user-attachments/assets/ef77d36c-5a7d-4673-a648-1def8814bc92" />

**Where applied:** compile [#125](Code-Contribution-Log#125-gabriella-contributed-this-code-added-compile-event-translation); class [#126](Code-Contribution-Log#126-ihsan-contributed-this-code-added-class-adapter-setup-and-class-state-change-translation), [#127](Code-Contribution-Log#127-ihsan-contributed-this-code-added-class-rename-translation), [#128](Code-Contribution-Log#128-ihsan-contributed-this-code-added-class-removal-translation); invocation [#129](Code-Contribution-Log#129-jibril-contributed-this-code-added-method-invocation-result-translation); package [#131](Code-Contribution-Log#131-jibril-contributed-this-code-added-project-open-handling), [#132](Code-Contribution-Log#132-jibril-contributed-this-code-added-project-close-handling-and-last-package-export-trigger).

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

**Annotated:** each BlueJ callback (`compileStarted`, `compileError`, ...) calls the matching recorder method, passing file names, line, message and BlueJ's `isUserGeneratedCompilation()` flag. The class, package, and invocation adapters catch and log callback exceptions; the compile adapter forwards callbacks directly.

**Benefits:** the core has no BlueJ API dependency, and a change in the BlueJ API touches only this package. The BlueJ integration package is excluded from JaCoCo coverage; the adapters are not exercised by the core unit-test suite.

### 6. Facade: `TelemetryService`

**Intent here:** the pipeline has about fifteen collaborating objects. The facade builds and connects them once and exposes a handful of methods to the BlueJ layer.

<img width="1075" height="677" alt="Facade Design Pattern Diagram" src="https://github.com/user-attachments/assets/b9589308-88be-44d0-a791-72c1d9c8ad6b" />

**Where applied:** wiring [#109](Code-Contribution-Log#109-ihsan-contributed-this-code-added-the-telemetry-service-facade-wiring), one-call export [#112](Code-Contribution-Log#112-ihsan-contributed-this-code-added-combined-json-and-pdf-export); used by [#139](Code-Contribution-Log#139-ihsan-contributed-this-code-added-extension-startup-configuration-and-service-creation).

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

**Annotated:** `export` builds the report once, derives one base file name from the clock and writes both the JSON and PDF through their exporters.

**Benefits:** callers need only `start`, `end`, `recorder`, `editTracker` and `export`; the whole pipeline can be tested end to end without BlueJ ([#114](Code-Contribution-Log#114-jibril-contributed-this-code-added-an-end-to-end-export-test-through-the-facade)).

## SOLID principles

| Principle | How it is followed | Honest limitations |
|---|---|---|
| **S**ingle Responsibility | `JsonSerialiser` only builds JSON while `JsonExporter` only writes files; each analyzer produces one summary; `EventBus` only dispatches; `SessionManager` only holds session facts ([#88](Code-Contribution-Log#88-ihsan-contributed-this-code-added-the-json-serialiser-configuration), [#87](Code-Contribution-Log#87-gabriella-contributed-this-code-added-json-file-export)). | `PdfExporter` combines layout and rendering in one large class; `TelemetryRecorder` has one method per event type. |
| **O**pen/Closed | New idle rules, exporters or subscribers are new classes ([#57](Code-Contribution-Log#57-ihsan-contributed-this-code-added-the-idle-detection-strategy-contract), [#86](Code-Contribution-Log#86-jibril-contributed-this-code-added-the-exporter-strategy-interface), [#13](Code-Contribution-Log#13-ihsan-contributed-this-code-added-the-event-subscriber-contract)). | Adding an `EventType` can require editing the `switch` in `CompilationAnalyzer`; `TelemetryService` hard-wires JSON and PDF. |
| **L**iskov Substitution | `JsonExporter` and `PdfExporter` are interchangeable as `Exporter`; `InMemoryEventRepository` can replace any `EventRepository`; `ThresholdIdleStrategy` honours `IdleDetectionStrategy`. | None found. |
| **I**nterface Segregation | `EventSubscriber` and `IdleDetectionStrategy` have one method, `Exporter` two ([#13](Code-Contribution-Log#13-ihsan-contributed-this-code-added-the-event-subscriber-contract)). | `EventRepository` has five methods, though its only client (`ReportDataAssembler`) uses a subset. |
| **D**ependency Inversion | `ReportDataAssembler` depends on `EventRepository`, `ActivityAnalyzer` on `IdleDetectionStrategy`, factories on `Clock`; collaborators arrive through constructors ([#16](Code-Contribution-Log#16-jibril-contributed-this-code-added-the-event-repository-contract), [#84](Code-Contribution-Log#84-jibril-contributed-this-code-added-session-metadata-assembly)). | `TelemetryService` (the composition root) and `TelemetryRecorder` construct or accept concrete classes rather than interfaces. |

## Other design decisions

- **Immutability:** events, session metadata, report data and the summaries are immutable, so they can be shared across threads safely.
- **Dependency injection of time:** every class that needs the time takes a `Clock`, which makes all time-based behaviour exactly testable.
- **Fault isolation:** `EventBus` logs and isolates subscriber runtime exceptions. The class, package, and invocation adapters log callback exceptions; the compile adapter forwards events directly, and export failures are logged by the extension.
- **Thread safety:** state shared by asynchronous export or editor polling uses synchronised methods, concurrent collections, atomics, or `volatile` where appropriate.

## Known limitations

See *The team will not* on the [Home](Home) page. The most important: typing is polled, not event-driven; error codes are derived from messages; execution events do not include console output.