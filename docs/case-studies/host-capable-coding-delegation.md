# Host-capable coding delegation from a messaging assistant

The owner wanted coding requests in an existing messaging conversation to run on a local specialist, while the conversational model remained available. The specialist needed real host files and commands rather than the assistant container's limited mounts. Existing interactive and image-monitoring workloads had to retain their serving processes.

## Design and authority

A pinned public abliterated checkpoint was downloaded directly to local storage and verified against its publisher digest. A separate GPU owner retained memory, thermal and process-identity checks. The host coding worker used an isolated assistant profile, local inference only, native file and terminal tools, and automatic backups before file-tool edits. Routine coding needed no per-file approval prompts. The main assistant's model, terminal and approval settings remained unchanged.

A messaging-only hook classified coding intent, submitted an immutable task and returned an acknowledgement without waiting for the implementation. Normal conversation and other platforms passed through. A required output guard used the verified worker result and prevented a silent primary-model coding fallback. Native memory-review behavior was kept separate from owner-requested coding. The worker operated with the host owner's filesystem permissions, while network-mounted source storage remained read-only.

## Recovery and completion semantics

Tasks persisted before execution and ran in separate host service units. Repeated submissions reused the same task identity; a changed body conflicted rather than becoming another mutation. Queued work waited for the owned model's readiness. Restart recovery attached to an already-running worker instead of executing it again. Cancellation checked the complete worker command before stopping its unit, and a completed or cancelled task was not replayed.

Completion records distinguished pending, scheduled and consumed states. Scheduling a gateway turn was never labelled as message delivery. A signature bound each completion to its original session. Replayed results were suppressed; a closed session's result stayed private instead of being disclosed into a new conversation. Temporary transport failures remained recorded for retry. The design preserved task outputs and partial files rather than restoring an old application database.

## Evidence

Eighty-three focused owner, routing, recovery and attribution controls passed, plus eight local intent-classification cases covering coding, follow-ups and ordinary discussion. Two actual host fixtures were read, backed up, edited and tested by the specialist; eight independent checks verified their results. Their execution took a few minutes, so this is basic tool-compatibility evidence rather than a claim of fast or broadly superior coding.

The automatic route acknowledged one fixture in about five-hundredths of a second. While the specialist was actively processing it, the retained primary returned the expected image decision in about 2.6 seconds. Queued and running worker recovery, authenticated access rejection and live cancellation passed. The installed assistant's hook and response guard passed a transport fixture; a separate actual-host test checked the worker and signed completion handler. The deployed gateway loaded the exact tested source and exposed its completion injector. External messaging was deliberately not exercised by a test send; the first real post-activation completion remained an owner-driven observation.

The dashboard's previously unknown GPU allocation moved into the secondary role through exact container/process identity, without changing the total. Desktop and phone layouts passed loading, stale-result rejection, failure retention, retry, duplicate-read suppression and refresh checks. Original serving and monitoring processes remained unchanged; only the messaging gateway child and dashboard were restarted.

## Failures and limits

A copied owner test initially expected the retired model's context and listener; those assertions were updated to the new explicit contract. An isolated routing fixture exposed a missing parent directory, which was corrected before live use. A tiny reasoning budget and the wrong context-cleanup helper affected the installed-hook fixture; the failures were retained, and the same output-guard assertion passed after correcting the fixture. A restart probe initially ran before its listener was ready, then resumed against the same durable task after a bounded readiness wait.

Source review added complete worker-command ownership checks, truthful queued wording, readiness admission, background-review compatibility and stale-session closure. An existing main-assistant checkpoint-store error and unrelated desktop telemetry outage were recorded without repair. No cloud fallback, private content, production credentials or deployable configuration was published. Full-window quality, large application projects, long-run endurance, attachment-based coding and actual external completion delivery were not certified.

The main lesson is that a second model alone does not provide host access or a reliable handoff. Execution authority, durable task identity, truthful completion states and the tested route between them are separate requirements.
