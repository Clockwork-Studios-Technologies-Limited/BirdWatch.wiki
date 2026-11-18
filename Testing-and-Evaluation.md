# Testing and Evaluation

## Strategy

- **Unit tests** for each production class in the BlueJ-independent core, using JUnit 5. Time is controlled with `MutableClock`, so results are exact.
- **Integration tests** drive real objects together (recorder + bus + repository; the whole `TelemetryService`) rather than mocks.
- **Boundary and error tests** cover input guards such as null/blank values, negative thresholds, empty inputs, odd argument counts, and over-long results.
- **Schema tests** parse the generated JSON and assert the documented schema; **PDF tests** check the output is a real, non-trivial PDF.
- The BlueJ adapter package is excluded from the JaCoCo coverage calculation. The adapters are not exercised by the core unit-test suite; most event mapping and analytics behavior is tested in the BlueJ-independent core.

## Test data supplied

- `MutableClock`: a hand-advanced clock ([#9](Code-Contribution-Log#9-jibril-contributed-this-code-added-a-manually-advanceable-test-clock)).
- `Events`: builds events at exact offsets ([#10](Code-Contribution-Log#10-jibril-contributed-this-code-added-an-exact-timestamp-event-builder-for-analyzer-tests)).
- `ExportTestData.populatedService`: a deterministic 90-second session (project `Zoo`, student `s42`, two compile errors, a 60-second idle stretch, one success) ([#113](Code-Contribution-Log#113-jibril-contributed-this-code-added-a-realistic-session-fixture-for-exporter-tests)).

## Test classes (17 files, 63 test methods)

| Test file | Test methods | Contribution wiki entries |
|---|---|---|
| `TelemetryServiceTest.java` | 3 | [#114](Code-Contribution-Log#114-jibril-contributed-this-code-added-an-end-to-end-export-test-through-the-facade), [#115](Code-Contribution-Log#115-jibril-contributed-this-code-added-facade-tests-for-idempotent-end-and-edit-reporting) |
| `analytics/ActivityAnalyzerTest.java` | 8 | [#66](Code-Contribution-Log#66-jibril-contributed-this-code-added-an-activity-analyzer-test-for-exact-active-and-idle-sums), [#67](Code-Contribution-Log#67-jibril-contributed-this-code-added-activity-analyzer-boundary-and-degenerate-session-tests), [#68](Code-Contribution-Log#68-jibril-contributed-this-code-added-activity-analyzer-filtering-tests), [#69](Code-Contribution-Log#69-jibril-contributed-this-code-added-a-threshold-validation-test) |
| `analytics/CompilationAnalyzerTest.java` | 5 | [#74](Code-Contribution-Log#74-jibril-contributed-this-code-added-a-compilation-analyzer-test-for-counts-rates-and-error-ranking), [#75](Code-Contribution-Log#75-jibril-contributed-this-code-added-compilation-analyzer-edge-case-tests) |
| `analytics/TimelineAnalyzerTest.java` | 3 | [#79](Code-Contribution-Log#79-jibril-contributed-this-code-added-timeline-analyzer-tests) |
| `core/CompileErrorClassifierTest.java` | 2 | [#32](Code-Contribution-Log#32-jibril-contributed-this-code-added-parameterised-tests-for-compile-error-classification) |
| `core/EditTrackerTest.java` | 7 | [#54](Code-Contribution-Log#54-jibril-contributed-this-code-added-edit-tracker-tests-for-baseline-snapshots), [#55](Code-Contribution-Log#55-jibril-contributed-this-code-added-edit-tracker-tests-for-insertions-deletions-and-replacements), [#56](Code-Contribution-Log#56-jibril-contributed-this-code-added-edit-tracker-tests-for-existing-methods-and-state-reset) |
| `core/EventBusAndRepositoryTest.java` | 5 | [#19](Code-Contribution-Log#19-jibril-contributed-this-code-added-unit-tests-for-event-bus-delivery-fault-isolation-and-unsubscribing), [#20](Code-Contribution-Log#20-jibril-contributed-this-code-added-an-integration-test-of-event-storage-through-the-bus) |
| `core/SessionTest.java` | 4 | [#26](Code-Contribution-Log#26-jibril-contributed-this-code-added-unit-tests-for-session-metadata-and-its-builder), [#27](Code-Contribution-Log#27-jibril-contributed-this-code-added-a-unit-test-for-the-session-manager) |
| `core/SourceScannerTest.java` | 3 | [#33](Code-Contribution-Log#33-jibril-contributed-this-code-added-a-scanner-test-for-bluej-style-method-declarations), [#34](Code-Contribution-Log#34-jibril-contributed-this-code-added-scanner-tests-for-comments-strings-control-flow-and-empty-input) |
| `core/TelemetryEventFactoryTest.java` | 5 | [#11](Code-Contribution-Log#11-jibril-contributed-this-code-added-unit-tests-for-event-numbering-clock-stamping-and-data-immutability), [#12](Code-Contribution-Log#12-jibril-contributed-this-code-added-unit-tests-for-event-data-validation-typed-accessors-and-equality) |
| `core/TelemetryRecorderTest.java` | 8 | [#42](Code-Contribution-Log#42-jibril-contributed-this-code-added-the-recorder-test-fixture), [#43](Code-Contribution-Log#43-jibril-contributed-this-code-added-recorder-tests-for-compile-events), [#44](Code-Contribution-Log#44-jibril-contributed-this-code-added-recorder-tests-for-class-lifecycle-inference), [#45](Code-Contribution-Log#45-jibril-contributed-this-code-added-recorder-tests-for-execution-results-and-truncation), [#46](Code-Contribution-Log#46-jibril-contributed-this-code-added-a-recorder-test-for-session-project-edit-and-method-events) |
| `export/ExportTestData.java` | helper | [#113](Code-Contribution-Log#113-jibril-contributed-this-code-added-a-realistic-session-fixture-for-exporter-tests) |
| `export/JsonSerialiserTest.java` | 3 | [#117](Code-Contribution-Log#117-jibril-contributed-this-code-added-a-json-schema-conformance-test), [#118](Code-Contribution-Log#118-jibril-contributed-this-code-added-a-json-event-integrity-test), [#119](Code-Contribution-Log#119-jibril-contributed-this-code-added-a-json-file-export-test) |
| `export/PdfExporterTest.java` | 5 | [#120](Code-Contribution-Log#120-jibril-contributed-this-code-added-pdf-rendering-tests-for-populated-and-empty-sessions), [#121](Code-Contribution-Log#121-jibril-contributed-this-code-added-pdf-tests-for-timeline-truncation-and-file-export), [#122](Code-Contribution-Log#122-jibril-contributed-this-code-added-a-duration-formatter-test) |
| `export/ReportDataAssemblerTest.java` | 2 | [#116](Code-Contribution-Log#116-jibril-contributed-this-code-added-report-assembler-tests) |
| `support/Events.java` | helper | [#10](Code-Contribution-Log#10-jibril-contributed-this-code-added-an-exact-timestamp-event-builder-for-analyzer-tests) |
| `support/MutableClock.java` | helper | [#9](Code-Contribution-Log#9-jibril-contributed-this-code-added-a-manually-advanceable-test-clock) |

`CompileErrorClassifierTest` has one parameterised test that runs seven cases.

## Coverage

JaCoCo is configured in `pom.xml` to report coverage and to **fail `mvn verify` if line coverage of the core falls below 75%** (`jacoco.minimum.line.coverage` = 0.75). The `com.team.telemetry.bluej` package is excluded because it cannot run without BlueJ. CI runs the same check and uploads the HTML report as a build artefact.

To measure line coverage, run `mvn clean verify` and open `target/site/jacoco/index.html`. The configured gate checks that line coverage for the measured bundle is at least 75%; the BlueJ integration package is excluded.
