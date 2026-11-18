# API Reference

The Java sources are the authoritative API specification. All source-declared public types,
constructors, methods, enum constants, and record components are documented in Javadoc. Generate
the complete API site from the repository root with JDK 17 or later and Maven:

```shell
mvn clean javadoc:javadoc
```

Open `target/reports/apidocs/index.html`. To check Javadoc syntax and required tags, run:

```shell
mvn clean javadoc:javadoc "-DadditionalJOptions=-Xdoclint:all"
```

The JDK also reports implicit public default constructors as undocumented because they have no
source declaration to annotate. Adding explicit constructors solely to silence those notices
would change Java source rather than documentation, so they are intentionally left implicit.
This project uses Java 17 and the BlueJ Extensions API 3.x. The API site includes the BlueJ
integration package because `lib/bluej.jar` is required by the current Maven build. The
BlueJ-independent core can also be used through `TelemetryService`.

## Package guide

| Package | Responsibility | Main API |
|---|---|---|
| `com.team.telemetry` | Wires the core pipeline and exposes session lifecycle, report, and export operations | `TelemetryService`, `TelemetryService.ExportResult` |
| `com.team.telemetry.core.event` | Event vocabulary, immutable event values, and event creation | `EventType`, `TelemetryEvent`, `TelemetryEventFactory` |
| `com.team.telemetry.core.bus` | Synchronous event publication and subscriber contract | `EventBus`, `EventSubscriber` |
| `com.team.telemetry.core.store` | Event repository contract and in-memory implementation | `EventRepository`, `InMemoryEventRepository` |
| `com.team.telemetry.core.session` | Session state and immutable report metadata | `SessionManager`, `SessionMetadata` |
| `com.team.telemetry.core.parse` | Best-effort method scanning and compiler-message classification | `SourceScanner`, `CompileErrorClassifier` |
| `com.team.telemetry.core.recorder` | Converts observed BlueJ/editor values into telemetry events | `TelemetryRecorder`, `EditTracker` |
| `com.team.telemetry.analytics` | Activity, compilation, and progression summaries | `ActivityAnalyzer`, `CompilationAnalyzer`, `TimelineAnalyzer`, summary records, idle strategies |
| `com.team.telemetry.export` | Report assembly and JSON/PDF rendering | `ReportData`, `ReportDataAssembler`, `Exporter`, `JsonExporter`, `JsonSerialiser`, `PdfExporter` |
| `com.team.telemetry.bluej` | BlueJ listener adapters, editor polling, menu item, and extension lifecycle | `BlueJ*Adapter`, `EditorPoller`, `TelemetryMenu`, `TelemetryExtension` |

## Report JSON schema, version 1

`JsonSerialiser` emits a root object with `schemaVersion`, `session`, `summary`, `timeline`, and
`events` properties. Timestamps are ISO-8601 strings; the activity and compilation ratios are
rounded to two decimal places. `events` contains the raw event values and data maps.

| Object | Properties |
|---|---|
| `session` | `studentId`, `projectName`, `startTime`, `endTime`, `durationSeconds`, `totalCompilationAttempts`, `successfulCompilations`, `failedCompilations`, `totalEvents` |
| `summary.activity` | `activeSeconds`, `idleSeconds`, `activeRatio`, `editCount`, `charsAdded`, `charsRemoved`, `charsPerActiveMinute`, `editsPerActiveMinute` |
| `summary.compilation` | `attempts`, `succeeded`, `failed`, `warnings`, `errors`, `successRate`, `errorsPerAttempt`, `errorFrequency` |
| `timeline[]` | `timestamp`, `offsetSeconds`, `type`, `className`, `methodName`; entries represent inferred class creations and detected method/constructor definitions |
| `events[]` | `id`, `type`, `timestamp`, `data` |

`errorFrequency` maps derived compiler error codes to occurrence counts. Since BlueJ supplies
messages rather than javac error identifiers, these codes are message-based approximations; an
unmatched or blank message maps to `compiler.err.unknown`.

## API usage notes

- `TelemetryService` is the composition root for the BlueJ-independent pipeline. Call `start()`
  when collection begins, forward observations through `recorder()` and `editTracker()`, then use
  `buildReport()` or `export(Path)`.
- `ActivityAnalyzer` accepts an `IdleDetectionStrategy`; the service currently supplies
  `ThresholdIdleStrategy`.
- `EventBus` publishes synchronously. Runtime exceptions thrown by a subscriber are logged so
  they do not prevent delivery to later subscribers.
- `EditTracker` expects complete editor snapshots. Its first snapshot for a class establishes a
  baseline and does not record an edit.
- The BlueJ package is the only package that depends on BlueJ APIs. It polls open editors every
  500 ms because the extension API does not expose a keystroke listener.
