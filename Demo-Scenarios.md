# Demo Scenarios

| | Scenario 1: high activity | Scenario 2: medium activity | Scenario 3: low activity |
|---|---|---|---|
| Student story | Confident student building a `Calculator` class steadily | Student building `Zoo`/`Animal` who stops to think and hits several errors | Student who opens the project, writes little and gets stuck |
| What you do | Create `Calculator`; type `add`, `subtract`, `multiply` without long pauses; compile (one `;` missing, fix at once); compile again; run `add` and `multiply` from the object bench | Create `Animal`; type part of a method; pause about 20 s; introduce `cannot find symbol` and a missing return; compile (fails); pause; fix one error; compile (fails); fix the last; compile (succeeds) | Create `Helper`; type one short method; wait about 30 s with no activity; compile with a syntax error (fails); wait again; end the session without fixing it |
| Report should show | Mostly active time, many edits and characters added, 2-3 compile attempts with a quick success, a rich timeline, successful runs | Roughly even active and idle time, several errors in the frequency table, more attempts, eventual success | Mostly idle time, very few edits, no successful compile, a single error type, short timeline |

## Steps for each scenario

1. Start BlueJ (extension installed) and open or create the project.
2. Perform the actions in the table.
3. Choose **Tools > Export BirdWatch Report** (or close the project).
4. Open the generated `telemetry-<timestamp>.pdf` and `.json` from the `bluej` directory under your home folder
