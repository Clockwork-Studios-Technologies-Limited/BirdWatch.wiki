# BirdWatch

## Contribution overview

| Contributor | Production comments | Test comments | Total |
|---|---|---|---|
| Ihsan | 45 | 0 | 45 |
| Jibril | 32 | 17 | 49 |
| Gabriella | 31 | 0 | 31 |

### Where each contributor contributed

- **Ihsan:** `EventType`, `EventSubscriber`, `EventBus`, `SessionManager`, `TelemetryRecorder`, `EditTracker`, `IdleDetectionStrategy`, `ThresholdIdleStrategy`, `TimelineEntry`, `DurationFormatter`, `ReportData`, `JsonSerialiser`, `TelemetryService`, `BlueJClassAdapter`, `TelemetryMenu`, `TelemetryExtension`
- **Jibril:** `TelemetryEvent`, `EventRepository`, `InMemoryEventRepository`, `CompileErrorClassifier`, `EditTracker`, `ActivitySummary`, `ActivityAnalyzer`, `TimelineAnalyzer`, `ReportDataAssembler`, `Exporter`, `OpenPackageRegistry`, `BlueJInvocationAdapter`, `BlueJPackageAdapter` (plus tests, see the log)
- **Gabriella:** `TelemetryEventFactory`, `SessionMetadata`, `SourceScanner`, `CompilationSummary`, `CompilationAnalyzer`, `JsonExporter`, `PdfExporter`, `BlueJCompileAdapter`, `EditorPoller`

## Scope objectives

**The team will:**

1. Listen to BlueJ events and record project/class lifecycle, editor activity (characters added/removed, edit frequency, idle time), compilation results (success, failure, errors with line numbers and derived codes, warnings) and execution results (see [#140](WIKI#140-ihsan-contributed-this-code-added-listener-registration-and-editor-polling-start), [#35](WIKI#35-ihsan-contributed-this-code-added-the-recorder-entry-point-that-publishes-events-onto-the-bus)).
2. Export every session as clean, time-stamped, parseable JSON with session metadata ([#88](WIKI#88-ihsan-contributed-this-code-added-the-json-serialiser-configuration)).
3. Generate a neat PDF report with active vs. idle time, compile-error frequency and a class/method timeline ([#98](WIKI#98-gabriella-contributed-this-code-added-pdf-document-assembly)).
4. Test the BlueJ-independent core with JUnit 5 and enforce at least 75% line coverage with JaCoCo ([Testing and Evaluation](Testing-and-Evaluation)).
5. Package as a Maven project with a CI build and document the design (patterns, SOLID, class diagrams).

**The team will not:**

- capture individual keystrokes (the BlueJ Extensions API has no keystroke listener, so typing is detected by polling open editors every 500 ms);
- capture console output (the API has no console hook, so execution events carry only the invocation result summary);
- obtain real `javac` error codes (BlueJ passes only the message, so codes are derived from the message text);
- send data anywhere (all output stays in a local folder), or identify students beyond the optional configured `studentId`.

## Essential features and where to find them

| Rubric feature | Implementation | Detail |
|---|---|---|
| BlueJ telemetry data collection | Adapters translate BlueJ listener callbacks into recorder calls | [#131](WIKI#131-jibril-contributed-this-code-added-project-open-handling), [#126](WIKI#126-ihsan-contributed-this-code-added-class-adapter-setup-and-class-state-change-translation), [#125](WIKI#125-gabriella-contributed-this-code-added-compile-event-translation), [#129](WIKI#129-jibril-contributed-this-code-added-method-invocation-result-translation), [#135](WIKI#135-gabriella-contributed-this-code-added-the-editor-polling-pass) |
| Telemetry data export (JSON) | `JsonSerialiser` + `JsonExporter` | [#89](WIKI#89-ihsan-contributed-this-code-added-the-json-root-session-and-summary-sections), [#87](WIKI#87-gabriella-contributed-this-code-added-json-file-export) |
| PDF report generation | `PdfExporter` (OpenPDF) | [#99](WIKI#99-gabriella-contributed-this-code-added-the-pdf-session-summary-section), [#100](WIKI#100-gabriella-contributed-this-code-added-the-pdf-active-and-idle-statistics-table), [#103](WIKI#103-gabriella-contributed-this-code-added-the-pdf-compilation-error-frequency-table), [#104](WIKI#104-gabriella-contributed-this-code-added-the-pdf-class-and-method-progression-table) |
| JUnit test suite | 17 test files, JaCoCo gate | [Testing and Evaluation](Testing-and-Evaluation) |
| Maven project | Maven build configured for Java 17 and the BlueJ 5 API; shaded jar | [How to Run](How-to-Run) |
| Design patterns and SOLID | Observer, Factory, Builder, Strategy, Adapter, Facade | [Architecture and Design](Architecture-and-Design) |

## Repository layout

```text
src/main/java/com/team/telemetry/
  core/event      EventType, TelemetryEvent, TelemetryEventFactory
  core/bus        EventBus, EventSubscriber
  core/store      EventRepository, InMemoryEventRepository
  core/session    SessionManager, SessionMetadata
  core/parse      CompileErrorClassifier, SourceScanner
  core/recorder   TelemetryRecorder, EditTracker
  analytics       ActivityAnalyzer, CompilationAnalyzer, TimelineAnalyzer, summaries, idle strategies
  export          ReportDataAssembler, ReportData, Exporter, JsonExporter, JsonSerialiser, PdfExporter
  bluej           the only package that imports BlueJ classes (adapters, poller, menu, extension)
  TelemetryService.java   facade wiring everything together
src/test/java/...  JUnit 5 tests mirroring the production packages, plus support/ helpers
```

## Wiki pages

- [Architecture and Design](Architecture-and-Design): class diagrams, design patterns, SOLID
- [API Reference](API-Reference): package guide, report schema, and generated Javadoc instructions
- [How to Run](How-to-Run): build, test, install, use
- [Testing and Evaluation](Testing-and-Evaluation): test strategy, test data, coverage, demo video
- [Demo Scenarios](Demo-Scenarios): the three student-submission scenarios used in the demo video
- [Code Contribution Wiki](WIKI): numbered entries mapped to the source attribution comments
