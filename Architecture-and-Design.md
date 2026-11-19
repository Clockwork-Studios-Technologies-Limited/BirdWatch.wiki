<html>
<body>
<!--StartFragment--><!-- obsidian --><h2 data-heading="Overview">Overview</h2>
<p>The solution is split so that <strong>only the <code>bluej</code> package knows about BlueJ</strong>. Everything else is plain Java that can be unit tested without BlueJ running. Data flows one way: BlueJ callbacks become recorder calls, the recorder publishes events on a bus, a repository stores them, analyzers summarise them and exporters write the result.</p>
<pre><code class="language-mermaid">flowchart LR
    BJ[BlueJ listeners and open editors] --> AD[bluej adapters and EditorPoller]
    AD --> RC[TelemetryRecorder and EditTracker]
    RC --> BUS[EventBus]
    BUS --> REPO[InMemoryEventRepository]
    REPO --> ASM[ReportDataAssembler]
    ASM --> AN[Activity, Compilation and Timeline analyzers]
    AN --> RD[ReportData]
    RD --> J[JsonExporter]
    RD --> P[PdfExporter]
    J --> F1[telemetry-timestamp.json]
    P --> F2[telemetry-timestamp.pdf]
</code></pre>
<h3 data-heading="Class diagram of the overall solution">Class diagram of the overall solution</h3>
<p>Records (<code>ActivitySummary</code>, <code>CompilationSummary</code>, <code>TimelineEntry</code>), the BlueJ adapters and small helpers are omitted for readability; they appear in the pattern diagrams and the <a href="API-Reference" data-href="API-Reference" class="internal-link">API Reference</a>.</p>
<pre><code class="language-mermaid">classDiagram
    direction LR
    class TelemetryService {
        +start()
        +end()
        +recorder() TelemetryRecorder
        +editTracker() EditTracker
        +buildReport() ReportData
        +export(Path) ExportResult
    }
    class TelemetryRecorder
    class EditTracker
    class SourceScanner
    class CompileErrorClassifier
    class TelemetryEventFactory
    class TelemetryEvent
    class EventType {
        &#x3C;&#x3C;enumeration>>
    }
    class EventBus {
        +subscribe(EventSubscriber)
        +unsubscribe(EventSubscriber)
        +publish(TelemetryEvent)
    }
    class EventSubscriber {
        &#x3C;&#x3C;interface>>
        +onEvent(TelemetryEvent)
    }
    class EventRepository {
        &#x3C;&#x3C;interface>>
        +add(TelemetryEvent)
        +findAll()
        +findByType(EventType)
    }
    class InMemoryEventRepository
    class SessionManager
    class SessionMetadata
    class ReportDataAssembler {
        +assemble() ReportData
    }
    class ActivityAnalyzer
    class CompilationAnalyzer
    class TimelineAnalyzer
    class IdleDetectionStrategy {
        &#x3C;&#x3C;interface>>
        +isIdle(Duration) boolean
    }
    class ThresholdIdleStrategy
    class ReportData
    class Exporter {
        &#x3C;&#x3C;interface>>
        +fileExtension() String
        +export(ReportData, Path)
    }
    class JsonExporter
    class JsonSerialiser
    class PdfExporter
    TelemetryService *-- TelemetryRecorder
    TelemetryService *-- EditTracker
    TelemetryService *-- SessionManager
    TelemetryService *-- ReportDataAssembler
    TelemetryService *-- JsonExporter
    TelemetryService *-- PdfExporter
    TelemetryRecorder --> TelemetryEventFactory : creates events
    TelemetryRecorder --> EventBus : publishes
    TelemetryRecorder --> CompileErrorClassifier
    TelemetryEventFactory ..> TelemetryEvent
    TelemetryEvent --> EventType
    EditTracker --> TelemetryRecorder
    EditTracker --> SourceScanner
    EventBus o-- EventSubscriber
    EventSubscriber &#x3C;|.. InMemoryEventRepository
    EventRepository &#x3C;|.. InMemoryEventRepository
    ReportDataAssembler --> EventRepository
    ReportDataAssembler --> SessionManager
    ReportDataAssembler --> ActivityAnalyzer
    ReportDataAssembler --> CompilationAnalyzer
    ReportDataAssembler --> TimelineAnalyzer
    ReportDataAssembler ..> ReportData
    SessionManager ..> SessionMetadata
    ActivityAnalyzer --> IdleDetectionStrategy
    IdleDetectionStrategy &#x3C;|.. ThresholdIdleStrategy
    Exporter &#x3C;|.. JsonExporter
    Exporter &#x3C;|.. PdfExporter
    JsonExporter --> JsonSerialiser
</code></pre>
<h2 data-heading="Design patterns">Design patterns</h2>
<p>Six patterns are used (the rubric requires at least three, and Singleton is deliberately not used). Each section names the exact classes and methods, with links to the annotated source and the contribution-log entry that explains the code.</p>
<h3 data-heading="1. Observer: &#x60;EventBus&#x60; and &#x60;EventSubscriber&#x60;">1. Observer: <code>EventBus</code> and <code>EventSubscriber</code></h3>
<p><strong>Intent here:</strong> event producers (the recorder) must not know who consumes events. Any number of subscribers can be attached to the bus; today the only one is the repository, but a live dashboard or a logger could be added without touching the producers.</p>
<pre><code class="language-mermaid">classDiagram
    class EventBus {
        +subscribe(EventSubscriber)
        +unsubscribe(EventSubscriber)
        +subscriberCount() int
        +publish(TelemetryEvent)
    }
    class EventSubscriber {
        &#x3C;&#x3C;interface>>
        +onEvent(TelemetryEvent)
    }
    class InMemoryEventRepository {
        +onEvent(TelemetryEvent)
    }
    class TelemetryRecorder
    EventBus o-- EventSubscriber : notifies
    EventSubscriber &#x3C;|.. InMemoryEventRepository
    TelemetryRecorder --> EventBus : publishes to
</code></pre>
<p><strong>Where applied:</strong> observer interface <a href="Code-Contribution-Log#13-ihsan-contributed-this-code-added-the-event-subscriber-contract" data-href="Code-Contribution-Log#13-ihsan-contributed-this-code-added-the-event-subscriber-contract" class="internal-link">#13</a> (<a href="../src/main/java/com/team/telemetry/core/bus/EventSubscriber.java" data-href="../src/main/java/com/team/telemetry/core/bus/EventSubscriber.java" class="internal-link"><code>EventSubscriber</code> L6-10</a>); subject registration <a href="Code-Contribution-Log#14-ihsan-contributed-this-code-added-subscriber-registration-on-the-event-bus" data-href="Code-Contribution-Log#14-ihsan-contributed-this-code-added-subscriber-registration-on-the-event-bus" class="internal-link">#14</a>; notification <a href="Code-Contribution-Log#15-ihsan-contributed-this-code-added-fault-isolated-event-publishing" data-href="Code-Contribution-Log#15-ihsan-contributed-this-code-added-fault-isolated-event-publishing" class="internal-link">#15</a>; concrete subscriber <a href="Code-Contribution-Log#17-jibril-contributed-this-code-added-thread-safe-in-memory-event-storage" data-href="Code-Contribution-Log#17-jibril-contributed-this-code-added-thread-safe-in-memory-event-storage" class="internal-link">#17</a>; wiring (<code>bus.subscribe(repository)</code>) <a href="Code-Contribution-Log#109-ihsan-contributed-this-code-added-the-telemetry-service-facade-wiring" data-href="Code-Contribution-Log#109-ihsan-contributed-this-code-added-the-telemetry-service-facade-wiring" class="internal-link">#109</a>.</p>
<pre><code class="language-java">/** Delivers to every subscriber; one failing subscriber never blocks the others. */
public void publish(TelemetryEvent event) {
    for (EventSubscriber s : subscribers) {
        try {
            s.onEvent(event);
        } catch (RuntimeException e) {
            LOG.log(Level.WARNING, "Subscriber failed for " + event.getType(), e);
        }
    }
}
</code></pre>
<p><strong>Annotated:</strong> <code>publish</code> loops over a copy-on-write list of subscribers and calls <code>onEvent</code> on each. The <code>try/catch</code> around each call means one faulty subscriber cannot stop the others.</p>
<p><strong>Benefits:</strong> loose coupling between recording and storage; new consumers need no changes to the recorder; failures are isolated (proved by <a href="Code-Contribution-Log#19-jibril-contributed-this-code-added-unit-tests-for-event-bus-delivery-fault-isolation-and-unsubscribing" data-href="Code-Contribution-Log#19-jibril-contributed-this-code-added-unit-tests-for-event-bus-delivery-fault-isolation-and-unsubscribing" class="internal-link">#19</a>).</p>
<h3 data-heading="2. Factory: &#x60;TelemetryEventFactory&#x60;">2. Factory: <code>TelemetryEventFactory</code></h3>
<p><strong>Intent here:</strong> every event needs a unique, increasing id and a trustworthy timestamp. Centralising creation guarantees both, and because the <code>Clock</code> is injected, tests can control time exactly.</p>
<pre><code class="language-mermaid">classDiagram
    class TelemetryEventFactory {
        +create(EventType, Map) TelemetryEvent
        +of(EventType, Object...) TelemetryEvent
        +data(Object...) Map$
    }
    class TelemetryEvent
    class Clock {
        &#x3C;&#x3C;JDK>>
    }
    TelemetryEventFactory --> Clock : stamps time
    TelemetryEventFactory ..> TelemetryEvent : creates
    TelemetryRecorder --> TelemetryEventFactory
</code></pre>
<p><strong>Where applied:</strong> <a href="Code-Contribution-Log#7-gabriella-contributed-this-code-added-the-sequential-time-stamped-event-factory" data-href="Code-Contribution-Log#7-gabriella-contributed-this-code-added-the-sequential-time-stamped-event-factory" class="internal-link">#7</a> (sequence and clock), <a href="Code-Contribution-Log#8-gabriella-contributed-this-code-added-the-keyvalue-shorthand-for-building-event-data" data-href="Code-Contribution-Log#8-gabriella-contributed-this-code-added-the-keyvalue-shorthand-for-building-event-data" class="internal-link">#8</a> (<code>of</code> and <code>data</code>); used by <code>TelemetryRecorder.emit</code> <a href="Code-Contribution-Log#35-ihsan-contributed-this-code-added-the-recorder-entry-point-that-publishes-events-onto-the-bus" data-href="Code-Contribution-Log#35-ihsan-contributed-this-code-added-the-recorder-entry-point-that-publishes-events-onto-the-bus" class="internal-link">#35</a>.</p>
<pre><code class="language-java">/** Factory pattern: the single place where time-stamped, sequentially numbered events are built. */
public class TelemetryEventFactory {
    private final Clock clock;
    private final AtomicLong sequence = new AtomicLong();

    public TelemetryEventFactory(Clock clock) {
        this.clock = Objects.requireNonNull(clock, "clock");
    }

    public TelemetryEvent create(EventType type, Map&#x3C;String, Object> data) {
        return new TelemetryEvent(sequence.incrementAndGet(), type, clock.instant(), data);
    }
</code></pre>
<p><strong>Annotated:</strong> the <code>AtomicLong</code> makes id assignment thread-safe (BlueJ callbacks and the poller run on different threads); <code>clock.instant()</code> stamps the event; the <code>TelemetryEvent</code> constructor then freezes the data map.</p>
<p><strong>Benefits:</strong> one place to change id/timestamp policy; deterministic tests (<a href="Code-Contribution-Log#9-jibril-contributed-this-code-added-a-manually-advanceable-test-clock" data-href="Code-Contribution-Log#9-jibril-contributed-this-code-added-a-manually-advanceable-test-clock" class="internal-link">#9</a>); callers never construct events by hand.</p>
<h3 data-heading="3. Builder: &#x60;SessionMetadata.Builder&#x60; and &#x60;ReportData.Builder&#x60;">3. Builder: <code>SessionMetadata.Builder</code> and <code>ReportData.Builder</code></h3>
<p><strong>Intent here:</strong> both objects are immutable and have many fields, several optional. Builders give readable construction without telescoping constructors.</p>
<pre><code class="language-mermaid">classDiagram
    class SessionMetadata {
        +builder() Builder$
        +getDurationSeconds() long
    }
    class SessionMetadataBuilder {
        +studentId(String)
        +projectName(String)
        +startTime(Instant)
        +endTime(Instant)
        +build() SessionMetadata
    }
    class ReportData {
        +builder() Builder$
    }
    class ReportDataBuilder {
        +build() ReportData
    }
    SessionMetadata ..> SessionMetadataBuilder : created by
    ReportData ..> ReportDataBuilder : created by
    SessionManager --> SessionMetadataBuilder : pre-populates
    ReportDataAssembler --> ReportDataBuilder : assembles with
</code></pre>
<p><strong>Where applied:</strong> <a href="Code-Contribution-Log#23-gabriella-contributed-this-code-added-the-session-metadata-builder" data-href="Code-Contribution-Log#23-gabriella-contributed-this-code-added-the-session-metadata-builder" class="internal-link">#23</a> and <a href="Code-Contribution-Log#82-ihsan-contributed-this-code-added-the-report-data-builder" data-href="Code-Contribution-Log#82-ihsan-contributed-this-code-added-the-report-data-builder" class="internal-link">#82</a>; the pre-filled builder from <a href="Code-Contribution-Log#25-ihsan-contributed-this-code-added-a-pre-populated-session-metadata-builder" data-href="Code-Contribution-Log#25-ihsan-contributed-this-code-added-a-pre-populated-session-metadata-builder" class="internal-link">#25</a> is completed in <a href="Code-Contribution-Log#84-jibril-contributed-this-code-added-session-metadata-assembly" data-href="Code-Contribution-Log#84-jibril-contributed-this-code-added-session-metadata-assembly" class="internal-link">#84</a>.</p>
<pre><code class="language-java">public static Builder builder() { return new Builder(); }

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
</code></pre>
<p><strong>Annotated:</strong> <code>builder()</code> returns a <code>Builder</code> with defaults (placeholder student id, empty project); setters return the builder so calls chain; <code>build()</code> creates the immutable <code>SessionMetadata</code>, which rejects a missing start or end time.</p>
<p><strong>Benefits:</strong> readable call sites (see <code>ReportDataAssembler.assemble</code>), safe immutability, and validation in one place (<a href="Code-Contribution-Log#26-jibril-contributed-this-code-added-unit-tests-for-session-metadata-and-its-builder" data-href="Code-Contribution-Log#26-jibril-contributed-this-code-added-unit-tests-for-session-metadata-and-its-builder" class="internal-link">#26</a>).</p>
<h3 data-heading="4. Strategy: &#x60;IdleDetectionStrategy&#x60; and &#x60;Exporter&#x60;">4. Strategy: <code>IdleDetectionStrategy</code> and <code>Exporter</code></h3>
<p><strong>Intent here:</strong> two behaviours need to be swappable. <em>What counts as idle</em> varies by instructor, and <em>which output format</em> is produced varies by need. Each is an interface with interchangeable implementations.</p>
<pre><code class="language-mermaid">classDiagram
    class IdleDetectionStrategy {
        &#x3C;&#x3C;interface>>
        +isIdle(Duration) boolean
    }
    class ThresholdIdleStrategy {
        +isIdle(Duration) boolean
    }
    class ActivityAnalyzer {
        +analyze(List, Instant, Instant) ActivitySummary
    }
    class Exporter {
        &#x3C;&#x3C;interface>>
        +fileExtension() String
        +export(ReportData, Path)
    }
    class JsonExporter
    class PdfExporter
    IdleDetectionStrategy &#x3C;|.. ThresholdIdleStrategy
    ActivityAnalyzer --> IdleDetectionStrategy : context
    Exporter &#x3C;|.. JsonExporter
    Exporter &#x3C;|.. PdfExporter
    TelemetryService --> Exporter : uses
</code></pre>
<p><strong>Where applied:</strong> idle: <a href="Code-Contribution-Log#57-ihsan-contributed-this-code-added-the-idle-detection-strategy-contract" data-href="Code-Contribution-Log#57-ihsan-contributed-this-code-added-the-idle-detection-strategy-contract" class="internal-link">#57</a>, <a href="Code-Contribution-Log#59-ihsan-contributed-this-code-added-the-threshold-idle-rule" data-href="Code-Contribution-Log#59-ihsan-contributed-this-code-added-the-threshold-idle-rule" class="internal-link">#59</a>, context <a href="Code-Contribution-Log#61-jibril-contributed-this-code-added-the-activity-analyzer-with-an-injectable-idle-strategy" data-href="Code-Contribution-Log#61-jibril-contributed-this-code-added-the-activity-analyzer-with-an-injectable-idle-strategy" class="internal-link">#61</a>; export: <a href="Code-Contribution-Log#86-jibril-contributed-this-code-added-the-exporter-strategy-interface" data-href="Code-Contribution-Log#86-jibril-contributed-this-code-added-the-exporter-strategy-interface" class="internal-link">#86</a>, <a href="Code-Contribution-Log#87-gabriella-contributed-this-code-added-json-file-export" data-href="Code-Contribution-Log#87-gabriella-contributed-this-code-added-json-file-export" class="internal-link">#87</a>, <a href="Code-Contribution-Log#97-gabriella-contributed-this-code-added-pdf-file-export" data-href="Code-Contribution-Log#97-gabriella-contributed-this-code-added-pdf-file-export" class="internal-link">#97</a>.</p>
<pre><code class="language-java">@Override
public boolean isIdle(Duration gap) {
    return gap.compareTo(threshold) > 0;
}
</code></pre>
<p><strong>Annotated:</strong> <code>ActivityAnalyzer</code> never mentions a number of seconds; it asks the strategy whether a gap is idle. <code>ThresholdIdleStrategy</code> implements the default rule (gap strictly longer than the threshold, 30 s unless <code>idleSeconds</code> is set). Likewise <code>JsonExporter</code> and <code>PdfExporter</code> both honour the <code>Exporter</code> contract.</p>
<p><strong>Benefits:</strong> a new rule (for example "idle only if no compile or edit for N seconds") or a new format (CSV) is a new class, not an edit to the analyzers or the facade (<a href="Code-Contribution-Log#67-jibril-contributed-this-code-added-activity-analyzer-boundary-and-degenerate-session-tests" data-href="Code-Contribution-Log#67-jibril-contributed-this-code-added-activity-analyzer-boundary-and-degenerate-session-tests" class="internal-link">#67</a>).</p>
<h3 data-heading="5. Adapter: the &#x60;BlueJ*Adapter&#x60; classes">5. Adapter: the <code>BlueJ*Adapter</code> classes</h3>
<p><strong>Intent here:</strong> BlueJ's listener interfaces are fixed by the Extensions API. The adapters convert those callbacks into calls on our own, BlueJ-independent <code>TelemetryRecorder</code>/<code>TelemetryService</code>, so the rest of the system never imports a BlueJ class.</p>
<pre><code class="language-mermaid">classDiagram
    class CompileListener {
        &#x3C;&#x3C;BlueJ_API>>
    }
    class ClassListener {
        &#x3C;&#x3C;BlueJ_API>>
    }
    class PackageListener {
        &#x3C;&#x3C;BlueJ_API>>
    }
    class InvocationFinishedListener {
        &#x3C;&#x3C;BlueJ_API>>
    }
    class BlueJCompileAdapter
    class BlueJClassAdapter
    class BlueJPackageAdapter
    class BlueJInvocationAdapter
    class TelemetryRecorder
    class TelemetryService
    CompileListener &#x3C;|.. BlueJCompileAdapter
    ClassListener &#x3C;|.. BlueJClassAdapter
    PackageListener &#x3C;|.. BlueJPackageAdapter
    InvocationFinishedListener &#x3C;|.. BlueJInvocationAdapter
    BlueJCompileAdapter --> TelemetryRecorder
    BlueJInvocationAdapter --> TelemetryRecorder
    BlueJClassAdapter --> TelemetryService
    BlueJPackageAdapter --> TelemetryService
</code></pre>
<p><strong>Where applied:</strong> compile <a href="Code-Contribution-Log#125-gabriella-contributed-this-code-added-compile-event-translation" data-href="Code-Contribution-Log#125-gabriella-contributed-this-code-added-compile-event-translation" class="internal-link">#125</a>; class <a href="Code-Contribution-Log#126-ihsan-contributed-this-code-added-class-adapter-setup-and-class-state-change-translation" data-href="Code-Contribution-Log#126-ihsan-contributed-this-code-added-class-adapter-setup-and-class-state-change-translation" class="internal-link">#126</a>, <a href="Code-Contribution-Log#127-ihsan-contributed-this-code-added-class-rename-translation" data-href="Code-Contribution-Log#127-ihsan-contributed-this-code-added-class-rename-translation" class="internal-link">#127</a>, <a href="Code-Contribution-Log#128-ihsan-contributed-this-code-added-class-removal-translation" data-href="Code-Contribution-Log#128-ihsan-contributed-this-code-added-class-removal-translation" class="internal-link">#128</a>; invocation <a href="Code-Contribution-Log#129-jibril-contributed-this-code-added-method-invocation-result-translation" data-href="Code-Contribution-Log#129-jibril-contributed-this-code-added-method-invocation-result-translation" class="internal-link">#129</a>; package <a href="Code-Contribution-Log#131-jibril-contributed-this-code-added-project-open-handling" data-href="Code-Contribution-Log#131-jibril-contributed-this-code-added-project-open-handling" class="internal-link">#131</a>, <a href="Code-Contribution-Log#132-jibril-contributed-this-code-added-project-close-handling-and-last-package-export-trigger" data-href="Code-Contribution-Log#132-jibril-contributed-this-code-added-project-close-handling-and-last-package-export-trigger" class="internal-link">#132</a>.</p>
<pre><code class="language-java">@Override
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
</code></pre>
<p><strong>Annotated:</strong> each BlueJ callback (<code>compileStarted</code>, <code>compileError</code>, ...) calls the matching recorder method, passing file names, line, message and BlueJ's <code>isUserGeneratedCompilation()</code> flag. The class, package, and invocation adapters catch and log callback exceptions; the compile adapter forwards callbacks directly.</p>
<p><strong>Benefits:</strong> the core has no BlueJ API dependency, and a change in the BlueJ API touches only this package. The BlueJ integration package is excluded from JaCoCo coverage; the adapters are not exercised by the core unit-test suite.</p>
<h3 data-heading="6. Facade: &#x60;TelemetryService&#x60;">6. Facade: <code>TelemetryService</code></h3>
<p><strong>Intent here:</strong> the pipeline has about fifteen collaborating objects. The facade builds and connects them once and exposes a handful of methods to the BlueJ layer.</p>
<pre><code class="language-mermaid">classDiagram
    class TelemetryService {
        +start()
        +end()
        +recorder() TelemetryRecorder
        +editTracker() EditTracker
        +setProjectName(String)
        +buildReport() ReportData
        +export(Path) ExportResult
    }
    class TelemetryExtension
    class BlueJPackageAdapter
    class EditorPoller
    TelemetryExtension --> TelemetryService
    BlueJPackageAdapter --> TelemetryService
    EditorPoller --> EditTracker
    TelemetryService --> TelemetryRecorder
    TelemetryService --> EditTracker
    TelemetryService --> ReportDataAssembler
    TelemetryService --> JsonExporter
    TelemetryService --> PdfExporter
</code></pre>
<p><strong>Where applied:</strong> wiring <a href="Code-Contribution-Log#109-ihsan-contributed-this-code-added-the-telemetry-service-facade-wiring" data-href="Code-Contribution-Log#109-ihsan-contributed-this-code-added-the-telemetry-service-facade-wiring" class="internal-link">#109</a>, one-call export <a href="Code-Contribution-Log#112-ihsan-contributed-this-code-added-combined-json-and-pdf-export" data-href="Code-Contribution-Log#112-ihsan-contributed-this-code-added-combined-json-and-pdf-export" class="internal-link">#112</a>; used by <a href="Code-Contribution-Log#139-ihsan-contributed-this-code-added-extension-startup-configuration-and-service-creation" data-href="Code-Contribution-Log#139-ihsan-contributed-this-code-added-extension-startup-configuration-and-service-creation" class="internal-link">#139</a>.</p>
<pre><code class="language-java">/** Writes telemetry-yyyyMMdd-HHmmss.json and .pdf into the directory. */
public ExportResult export(Path directory) throws IOException {
    ReportData data = buildReport();
    String base = "telemetry-" + STAMP.format(clock.instant());
    Path json = directory.resolve(base + "." + jsonExporter.fileExtension());
    Path pdf = directory.resolve(base + "." + pdfExporter.fileExtension());
    jsonExporter.export(data, json);
    pdfExporter.export(data, pdf);
    return new ExportResult(json, pdf);
}
</code></pre>
<p><strong>Annotated:</strong> <code>export</code> builds the report once, derives one base file name from the clock and writes both the JSON and PDF through their exporters.</p>
<p><strong>Benefits:</strong> callers need only <code>start</code>, <code>end</code>, <code>recorder</code>, <code>editTracker</code> and <code>export</code>; the whole pipeline can be tested end to end without BlueJ (<a href="Code-Contribution-Log#114-jibril-contributed-this-code-added-an-end-to-end-export-test-through-the-facade" data-href="Code-Contribution-Log#114-jibril-contributed-this-code-added-an-end-to-end-export-test-through-the-facade" class="internal-link">#114</a>).</p>
<h2 data-heading="SOLID principles">SOLID principles</h2>

Principle | How it is followed | Honest limitations
-- | -- | --
Single Responsibility | JsonSerialiser only builds JSON while JsonExporter only writes files; each analyzer produces one summary; EventBus only dispatches; SessionManager only holds session facts (#88, #87). | PdfExporter combines layout and rendering in one large class; TelemetryRecorder has one method per event type.
Open/Closed | New idle rules, exporters or subscribers are new classes (#57, #86, #13). | Adding an EventType can require editing the switch in CompilationAnalyzer; TelemetryService hard-wires JSON and PDF.
Liskov Substitution | JsonExporter and PdfExporter are interchangeable as Exporter; InMemoryEventRepository can replace any EventRepository; ThresholdIdleStrategy honours IdleDetectionStrategy. | None found.
Interface Segregation | EventSubscriber and IdleDetectionStrategy have one method, Exporter two (#13). | EventRepository has five methods, though its only client (ReportDataAssembler) uses a subset.
Dependency Inversion | ReportDataAssembler depends on EventRepository, ActivityAnalyzer on IdleDetectionStrategy, factories on Clock; collaborators arrive through constructors (#16, #84). | TelemetryService (the composition root) and TelemetryRecorder construct or accept concrete classes rather than interfaces.


<h2 data-heading="Other design decisions">Other design decisions</h2>
<ul>
<li><strong>Immutability:</strong> events, session metadata, report data and the summaries are immutable, so they can be shared across threads safely.</li>
<li><strong>Dependency injection of time:</strong> every class that needs the time takes a <code>Clock</code>, which makes all time-based behaviour exactly testable.</li>
<li><strong>Fault isolation:</strong> <code>EventBus</code> logs and isolates subscriber runtime exceptions. The class, package, and invocation adapters log callback exceptions; the compile adapter forwards events directly, and export failures are logged by the extension.</li>
<li><strong>Thread safety:</strong> state shared by asynchronous export or editor polling uses synchronised methods, concurrent collections, atomics, or <code>volatile</code> where appropriate.</li>
</ul>
<h2 data-heading="Known limitations">Known limitations</h2>
<p>See <em>The team will not</em> on the <a href="Home" data-href="Home" class="internal-link">Home</a> page. The most important: typing is polled, not event-driven; error codes are derived from messages; execution events do not include console output.</p><!--EndFragment-->
</body>
</html>## Overview

The solution is split so that **only the `bluej` package knows about BlueJ**. Everything else is plain Java that can be unit tested without BlueJ running. Data flows one way: BlueJ callbacks become recorder calls, the recorder publishes events on a bus, a repository stores them, analyzers summarise them and exporters write the result.

```mermaid
flowchart LR
    BJ[BlueJ listeners and open editors] --> AD[bluej adapters and EditorPoller]
    AD --> RC[TelemetryRecorder and EditTracker]
    RC --> BUS[EventBus]
    BUS --> REPO[InMemoryEventRepository]
    REPO --> ASM[ReportDataAssembler]
    ASM --> AN[Activity, Compilation and Timeline analyzers]
    AN --> RD[ReportData]
    RD --> J[JsonExporter]
    RD --> P[PdfExporter]
    J --> F1[telemetry-timestamp.json]
    P --> F2[telemetry-timestamp.pdf]
```

### Class diagram of the overall solution

Records (`ActivitySummary`, `CompilationSummary`, `TimelineEntry`), the BlueJ adapters and small helpers are omitted for readability; they appear in the pattern diagrams and the [[API Reference](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/API-Reference)](API-Reference).

<img width="1266" height="1017" alt="Class Diagram" src="https://github.com/user-attachments/assets/f96d09d9-2e32-41b6-b1b9-a4130336644a" />


## Design patterns

Six patterns are used (the rubric requires at least three, and Singleton is deliberately not used). Each section names the exact classes and methods, with links to the annotated source and the contribution-log entry that explains the code.

### 1. Observer: `EventBus` and `EventSubscriber`

**Intent here:** event producers (the recorder) must not know who consumes events. Any number of subscribers can be attached to the bus; today the only one is the repository, but a live dashboard or a logger could be added without touching the producers.

```mermaid
classDiagram
    class EventBus {
        +subscribe(EventSubscriber)
        +unsubscribe(EventSubscriber)
        +subscriberCount() int
        +publish(TelemetryEvent)
    }
    class EventSubscriber {
        <<interface>>
        +onEvent(TelemetryEvent)
    }
    class InMemoryEventRepository {
        +onEvent(TelemetryEvent)
    }
    class TelemetryRecorder
    EventBus o-- EventSubscriber : notifies
    EventSubscriber <|.. InMemoryEventRepository
    TelemetryRecorder --> EventBus : publishes to
```

**Where applied:** observer interface [[#13](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#13-ihsan-contributed-this-code-added-the-event-subscriber-contract)](Code-Contribution-Log#13-ihsan-contributed-this-code-added-the-event-subscriber-contract) ([`EventSubscriber` L6-10](../src/main/java/com/team/telemetry/core/bus/EventSubscriber.java)); subject registration [[#14](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#14-ihsan-contributed-this-code-added-subscriber-registration-on-the-event-bus)](Code-Contribution-Log#14-ihsan-contributed-this-code-added-subscriber-registration-on-the-event-bus); notification [[#15](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#15-ihsan-contributed-this-code-added-fault-isolated-event-publishing)](Code-Contribution-Log#15-ihsan-contributed-this-code-added-fault-isolated-event-publishing); concrete subscriber [[#17](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#17-jibril-contributed-this-code-added-thread-safe-in-memory-event-storage)](Code-Contribution-Log#17-jibril-contributed-this-code-added-thread-safe-in-memory-event-storage); wiring (`bus.subscribe(repository)`) [[#109](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#109-ihsan-contributed-this-code-added-the-telemetry-service-facade-wiring)](Code-Contribution-Log#109-ihsan-contributed-this-code-added-the-telemetry-service-facade-wiring).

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

**Benefits:** loose coupling between recording and storage; new consumers need no changes to the recorder; failures are isolated (proved by [[#19](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#19-jibril-contributed-this-code-added-unit-tests-for-event-bus-delivery-fault-isolation-and-unsubscribing)](Code-Contribution-Log#19-jibril-contributed-this-code-added-unit-tests-for-event-bus-delivery-fault-isolation-and-unsubscribing)).

### 2. Factory: `TelemetryEventFactory`

**Intent here:** every event needs a unique, increasing id and a trustworthy timestamp. Centralising creation guarantees both, and because the `Clock` is injected, tests can control time exactly.

```mermaid
classDiagram
    class TelemetryEventFactory {
        +create(EventType, Map) TelemetryEvent
        +of(EventType, Object...) TelemetryEvent
        +data(Object...) Map$
    }
    class TelemetryEvent
    class Clock {
        <<JDK>>
    }
    TelemetryEventFactory --> Clock : stamps time
    TelemetryEventFactory ..> TelemetryEvent : creates
    TelemetryRecorder --> TelemetryEventFactory
```

**Where applied:** [[#7](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#7-gabriella-contributed-this-code-added-the-sequential-time-stamped-event-factory)](Code-Contribution-Log#7-gabriella-contributed-this-code-added-the-sequential-time-stamped-event-factory) (sequence and clock), [[#8](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#8-gabriella-contributed-this-code-added-the-keyvalue-shorthand-for-building-event-data)](Code-Contribution-Log#8-gabriella-contributed-this-code-added-the-keyvalue-shorthand-for-building-event-data) (`of` and `data`); used by `TelemetryRecorder.emit` [[#35](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#35-ihsan-contributed-this-code-added-the-recorder-entry-point-that-publishes-events-onto-the-bus)](Code-Contribution-Log#35-ihsan-contributed-this-code-added-the-recorder-entry-point-that-publishes-events-onto-the-bus).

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

**Benefits:** one place to change id/timestamp policy; deterministic tests ([[#9](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#9-jibril-contributed-this-code-added-a-manually-advanceable-test-clock)](Code-Contribution-Log#9-jibril-contributed-this-code-added-a-manually-advanceable-test-clock)); callers never construct events by hand.

### 3. Builder: `SessionMetadata.Builder` and `ReportData.Builder`

**Intent here:** both objects are immutable and have many fields, several optional. Builders give readable construction without telescoping constructors.

```mermaid
classDiagram
    class SessionMetadata {
        +builder() Builder$
        +getDurationSeconds() long
    }
    class SessionMetadataBuilder {
        +studentId(String)
        +projectName(String)
        +startTime(Instant)
        +endTime(Instant)
        +build() SessionMetadata
    }
    class ReportData {
        +builder() Builder$
    }
    class ReportDataBuilder {
        +build() ReportData
    }
    SessionMetadata ..> SessionMetadataBuilder : created by
    ReportData ..> ReportDataBuilder : created by
    SessionManager --> SessionMetadataBuilder : pre-populates
    ReportDataAssembler --> ReportDataBuilder : assembles with
```

**Where applied:** [[#23](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#23-gabriella-contributed-this-code-added-the-session-metadata-builder)](Code-Contribution-Log#23-gabriella-contributed-this-code-added-the-session-metadata-builder) and [[#82](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#82-ihsan-contributed-this-code-added-the-report-data-builder)](Code-Contribution-Log#82-ihsan-contributed-this-code-added-the-report-data-builder); the pre-filled builder from [[#25](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#25-ihsan-contributed-this-code-added-a-pre-populated-session-metadata-builder)](Code-Contribution-Log#25-ihsan-contributed-this-code-added-a-pre-populated-session-metadata-builder) is completed in [[#84](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#84-jibril-contributed-this-code-added-session-metadata-assembly)](Code-Contribution-Log#84-jibril-contributed-this-code-added-session-metadata-assembly).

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

**Benefits:** readable call sites (see `ReportDataAssembler.assemble`), safe immutability, and validation in one place ([[#26](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#26-jibril-contributed-this-code-added-unit-tests-for-session-metadata-and-its-builder)](Code-Contribution-Log#26-jibril-contributed-this-code-added-unit-tests-for-session-metadata-and-its-builder)).

### 4. Strategy: `IdleDetectionStrategy` and `Exporter`

**Intent here:** two behaviours need to be swappable. *What counts as idle* varies by instructor, and *which output format* is produced varies by need. Each is an interface with interchangeable implementations.

```mermaid
classDiagram
    class IdleDetectionStrategy {
        <<interface>>
        +isIdle(Duration) boolean
    }
    class ThresholdIdleStrategy {
        +isIdle(Duration) boolean
    }
    class ActivityAnalyzer {
        +analyze(List, Instant, Instant) ActivitySummary
    }
    class Exporter {
        <<interface>>
        +fileExtension() String
        +export(ReportData, Path)
    }
    class JsonExporter
    class PdfExporter
    IdleDetectionStrategy <|.. ThresholdIdleStrategy
    ActivityAnalyzer --> IdleDetectionStrategy : context
    Exporter <|.. JsonExporter
    Exporter <|.. PdfExporter
    TelemetryService --> Exporter : uses
```

**Where applied:** idle: [[#57](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#57-ihsan-contributed-this-code-added-the-idle-detection-strategy-contract)](Code-Contribution-Log#57-ihsan-contributed-this-code-added-the-idle-detection-strategy-contract), [[#59](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#59-ihsan-contributed-this-code-added-the-threshold-idle-rule)](Code-Contribution-Log#59-ihsan-contributed-this-code-added-the-threshold-idle-rule), context [[#61](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#61-jibril-contributed-this-code-added-the-activity-analyzer-with-an-injectable-idle-strategy)](Code-Contribution-Log#61-jibril-contributed-this-code-added-the-activity-analyzer-with-an-injectable-idle-strategy); export: [[#86](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#86-jibril-contributed-this-code-added-the-exporter-strategy-interface)](Code-Contribution-Log#86-jibril-contributed-this-code-added-the-exporter-strategy-interface), [[#87](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#87-gabriella-contributed-this-code-added-json-file-export)](Code-Contribution-Log#87-gabriella-contributed-this-code-added-json-file-export), [[#97](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#97-gabriella-contributed-this-code-added-pdf-file-export)](Code-Contribution-Log#97-gabriella-contributed-this-code-added-pdf-file-export).

```java
@Override
public boolean isIdle(Duration gap) {
    return gap.compareTo(threshold) > 0;
}
```

**Annotated:** `ActivityAnalyzer` never mentions a number of seconds; it asks the strategy whether a gap is idle. `ThresholdIdleStrategy` implements the default rule (gap strictly longer than the threshold, 30 s unless `idleSeconds` is set). Likewise `JsonExporter` and `PdfExporter` both honour the `Exporter` contract.

**Benefits:** a new rule (for example "idle only if no compile or edit for N seconds") or a new format (CSV) is a new class, not an edit to the analyzers or the facade ([[#67](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#67-jibril-contributed-this-code-added-activity-analyzer-boundary-and-degenerate-session-tests)](Code-Contribution-Log#67-jibril-contributed-this-code-added-activity-analyzer-boundary-and-degenerate-session-tests)).

### 5. Adapter: the `BlueJ*Adapter` classes

**Intent here:** BlueJ's listener interfaces are fixed by the Extensions API. The adapters convert those callbacks into calls on our own, BlueJ-independent `TelemetryRecorder`/`TelemetryService`, so the rest of the system never imports a BlueJ class.

```mermaid
classDiagram
    class CompileListener {
        <<BlueJ_API>>
    }
    class ClassListener {
        <<BlueJ_API>>
    }
    class PackageListener {
        <<BlueJ_API>>
    }
    class InvocationFinishedListener {
        <<BlueJ_API>>
    }
    class BlueJCompileAdapter
    class BlueJClassAdapter
    class BlueJPackageAdapter
    class BlueJInvocationAdapter
    class TelemetryRecorder
    class TelemetryService
    CompileListener <|.. BlueJCompileAdapter
    ClassListener <|.. BlueJClassAdapter
    PackageListener <|.. BlueJPackageAdapter
    InvocationFinishedListener <|.. BlueJInvocationAdapter
    BlueJCompileAdapter --> TelemetryRecorder
    BlueJInvocationAdapter --> TelemetryRecorder
    BlueJClassAdapter --> TelemetryService
    BlueJPackageAdapter --> TelemetryService
```

**Where applied:** compile [[#125](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#125-gabriella-contributed-this-code-added-compile-event-translation)](Code-Contribution-Log#125-gabriella-contributed-this-code-added-compile-event-translation); class [[#126](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#126-ihsan-contributed-this-code-added-class-adapter-setup-and-class-state-change-translation)](Code-Contribution-Log#126-ihsan-contributed-this-code-added-class-adapter-setup-and-class-state-change-translation), [[#127](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#127-ihsan-contributed-this-code-added-class-rename-translation)](Code-Contribution-Log#127-ihsan-contributed-this-code-added-class-rename-translation), [[#128](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#128-ihsan-contributed-this-code-added-class-removal-translation)](Code-Contribution-Log#128-ihsan-contributed-this-code-added-class-removal-translation); invocation [[#129](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#129-jibril-contributed-this-code-added-method-invocation-result-translation)](Code-Contribution-Log#129-jibril-contributed-this-code-added-method-invocation-result-translation); package [[#131](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#131-jibril-contributed-this-code-added-project-open-handling)](Code-Contribution-Log#131-jibril-contributed-this-code-added-project-open-handling), [[#132](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#132-jibril-contributed-this-code-added-project-close-handling-and-last-package-export-trigger)](Code-Contribution-Log#132-jibril-contributed-this-code-added-project-close-handling-and-last-package-export-trigger).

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

```mermaid
classDiagram
    class TelemetryService {
        +start()
        +end()
        +recorder() TelemetryRecorder
        +editTracker() EditTracker
        +setProjectName(String)
        +buildReport() ReportData
        +export(Path) ExportResult
    }
    class TelemetryExtension
    class BlueJPackageAdapter
    class EditorPoller
    TelemetryExtension --> TelemetryService
    BlueJPackageAdapter --> TelemetryService
    EditorPoller --> EditTracker
    TelemetryService --> TelemetryRecorder
    TelemetryService --> EditTracker
    TelemetryService --> ReportDataAssembler
    TelemetryService --> JsonExporter
    TelemetryService --> PdfExporter
```

**Where applied:** wiring [[#109](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#109-ihsan-contributed-this-code-added-the-telemetry-service-facade-wiring)](Code-Contribution-Log#109-ihsan-contributed-this-code-added-the-telemetry-service-facade-wiring), one-call export [[#112](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#112-ihsan-contributed-this-code-added-combined-json-and-pdf-export)](Code-Contribution-Log#112-ihsan-contributed-this-code-added-combined-json-and-pdf-export); used by [[#139](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#139-ihsan-contributed-this-code-added-extension-startup-configuration-and-service-creation)](Code-Contribution-Log#139-ihsan-contributed-this-code-added-extension-startup-configuration-and-service-creation).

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

**Benefits:** callers need only `start`, `end`, `recorder`, `editTracker` and `export`; the whole pipeline can be tested end to end without BlueJ ([[#114](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#114-jibril-contributed-this-code-added-an-end-to-end-export-test-through-the-facade)](Code-Contribution-Log#114-jibril-contributed-this-code-added-an-end-to-end-export-test-through-the-facade)).

## SOLID principles

| Principle | How it is followed | Honest limitations |
|---|---|---|
| **S**ingle Responsibility | `JsonSerialiser` only builds JSON while `JsonExporter` only writes files; each analyzer produces one summary; `EventBus` only dispatches; `SessionManager` only holds session facts ([[#88](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#88-ihsan-contributed-this-code-added-the-json-serialiser-configuration)](Code-Contribution-Log#88-ihsan-contributed-this-code-added-the-json-serialiser-configuration), [[#87](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#87-gabriella-contributed-this-code-added-json-file-export)](Code-Contribution-Log#87-gabriella-contributed-this-code-added-json-file-export)). | `PdfExporter` combines layout and rendering in one large class; `TelemetryRecorder` has one method per event type. |
| **O**pen/Closed | New idle rules, exporters or subscribers are new classes ([[#57](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#57-ihsan-contributed-this-code-added-the-idle-detection-strategy-contract)](Code-Contribution-Log#57-ihsan-contributed-this-code-added-the-idle-detection-strategy-contract), [[#86](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#86-jibril-contributed-this-code-added-the-exporter-strategy-interface)](Code-Contribution-Log#86-jibril-contributed-this-code-added-the-exporter-strategy-interface), [[#13](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#13-ihsan-contributed-this-code-added-the-event-subscriber-contract)](Code-Contribution-Log#13-ihsan-contributed-this-code-added-the-event-subscriber-contract)). | Adding an `EventType` can require editing the `switch` in `CompilationAnalyzer`; `TelemetryService` hard-wires JSON and PDF. |
| **L**iskov Substitution | `JsonExporter` and `PdfExporter` are interchangeable as `Exporter`; `InMemoryEventRepository` can replace any `EventRepository`; `ThresholdIdleStrategy` honours `IdleDetectionStrategy`. | None found. |
| **I**nterface Segregation | `EventSubscriber` and `IdleDetectionStrategy` have one method, `Exporter` two ([[#13](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#13-ihsan-contributed-this-code-added-the-event-subscriber-contract)](Code-Contribution-Log#13-ihsan-contributed-this-code-added-the-event-subscriber-contract)). | `EventRepository` has five methods, though its only client (`ReportDataAssembler`) uses a subset. |
| **D**ependency Inversion | `ReportDataAssembler` depends on `EventRepository`, `ActivityAnalyzer` on `IdleDetectionStrategy`, factories on `Clock`; collaborators arrive through constructors ([[#16](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#16-jibril-contributed-this-code-added-the-event-repository-contract)](Code-Contribution-Log#16-jibril-contributed-this-code-added-the-event-repository-contract), [[#84](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Code-Contribution-Log#84-jibril-contributed-this-code-added-session-metadata-assembly)](Code-Contribution-Log#84-jibril-contributed-this-code-added-session-metadata-assembly)). | `TelemetryService` (the composition root) and `TelemetryRecorder` construct or accept concrete classes rather than interfaces. |

## Other design decisions

- **Immutability:** events, session metadata, report data and the summaries are immutable, so they can be shared across threads safely.
- **Dependency injection of time:** every class that needs the time takes a `Clock`, which makes all time-based behaviour exactly testable.
- **Fault isolation:** `EventBus` logs and isolates subscriber runtime exceptions. The class, package, and invocation adapters log callback exceptions; the compile adapter forwards events directly, and export failures are logged by the extension.
- **Thread safety:** state shared by asynchronous export or editor polling uses synchronised methods, concurrent collections, atomics, or `volatile` where appropriate.

## Known limitations

See *The team will not* on the [[Home](https://github.com/Clockwork-Studios-Technologies-Limited/BirdWatch/wiki/Home)](Home) page. The most important: typing is polled, not event-driven; error codes are derived from messages; execution events do not include console output.