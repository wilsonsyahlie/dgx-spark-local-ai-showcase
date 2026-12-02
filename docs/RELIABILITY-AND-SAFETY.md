# Reliability and safety

## Why reliability became a product feature

Early iterations exposed a recurring pattern: a process could exit successfully while
the user-facing outcome was stale, incomplete, or never delivered. A model endpoint could
return health while failing real generation. A schedule could claim success after only
starting a child task. A rebuilt container could exist without becoming the running
artifact.

The project therefore adopted an evidence hierarchy:

1. Measure the current failure or baseline.
2. Back up the exact artifact and define rollback.
3. Test the smallest responsible component.
4. Test the integration boundary.
5. Activate deliberately.
6. Exercise the live user path.
7. Record what passed, what was not tested, and what remains limited.

Voice interaction adds a useful instance of this hierarchy. Verify capture,
transcription, protected model output, synthesis, playback and interruption
separately, then exercise their actual browser path. A failure while closing
one transport must not skip cancellation of another active stage. Fixture
audio proves protocol behavior; physical acoustics and listening quality
require their own observations. Conversation does not grant command authority.

## Structural controls

### Workload admission

Every heavy workflow checks the same admission state before allocating a transient model
or starting a render. Operating modes express owner intent; a cross-service lock prevents
overlap; memory floors protect the resident assistant. Low-priority ingestion also checks
for foreground activity at safe checkpoints and returns to a recoverable waiting state.
Fail-closed reservations remain blocking until downstream absence is independently
proved. A profile-specific debt ceiling ensures those reservations cannot consume the
background reserve belonging to another workflow.
Protected chat requests also receive proxy-owned backend identities. The proxy observes
client liveness while blocked on upstream I/O and can request private, authenticated,
exact cancellation. It releases only after verified backend absence; a failed or unknown
abort remains quarantined.

### Scope isolation

Personal and work documents use separate retrieval scopes and vector collections. Source
storage is mounted read-only. Generated private media is not silently moved to shared
storage. Missing pause markers are treated as drift, not permission to resume work.

### Bounded side effects

Operator actions use allowlisted operations, opaque one-use proposals, explicit
confirmation, and narrow writable paths. Scheduled delivery distinguishes accepted,
completed, delivered, failed, suppressed, and unknown. Unknown delivery is never blindly
replayed.

Text transformation follows the same boundary. Asking for an email body or chat-ready
summary authorises an inline draft, not a document, task, post, or send. Meeting records
also preserve source certainty: sparse evidence stays sparse, owners are never inferred,
and relative dates are verified rather than guessed.

### Safe model changes

Candidate models are evaluated against context handling, coding, tool selection,
protocols, recovery from correction, latency, and memory. Promotion is a reversible
transaction. A later behavioural failure can invalidate an earlier technical pass, and
rollback is treated as a successful engineering outcome when it restores the stronger
user contract.

## Verification layers

| Layer | Evidence sought |
|---|---|
| Source | Syntax, schema, privacy rules, and explicit configuration intent |
| Unit | State transitions, parsers, admission decisions, and negative paths |
| Integration | Real service boundaries, durable artifacts, and dependency behaviour |
| Activation | Running process/image fingerprint and preserved safety controls |
| User path | Actual response, UI state, retry behaviour, and restart recovery |
| Scheduled | Natural execution, next-run truth, terminal child state, artifact, delivery receipt |

## Lessons retained
- A monitoring page fails safest when an unmeasurable value is carried as *unknown* from
  the probe all the way to the pixel. Both a fabricated zero and a blank panel read to a
  human as an all-clear, so both are prohibited rather than discouraged.
- Positional parsing of human-oriented command output is a standing liability: variable
  width fields silently shift every later column. Match a shape or request a
  machine-readable format, and assert a non-empty result against a host known to be
  non-empty.
- A render pass must isolate per-item failures. One section that cannot format its data
  must not be able to suppress the sections after it while the transport still reports
  success.


- A build is not an activation.
- An HTTP success is not a completed workflow.
- A queue receipt is not delivery.
- An empty command result is not proof that nothing happened.
- Model throughput does not predict multi-turn agent behaviour.
- A rollback with preserved evidence is better than a fragile promotion.
- Stale UI responses require request identity, not faster polling.
- Private defaults must cover both existing state and newly created files.
- Reproduction and negative tests prevent the next agent from rediscovering the same failure.
- A downstream timeout and missing clients do not prove backend work stopped; require
  running/waiting and forward-progress evidence before recovery.
- Quarantine needs cross-profile capacity isolation so correct failure containment does
  not become indefinite starvation elsewhere.
- Health displays must read the same live policy as their authority and distinguish
  additional feasibility from a lease that is already admitted.
- Client EOF is a cancellation trigger, not completion proof. Bind cancellation to an
  exact backend identity and require verified absence before releasing admission.
- Establish the upstream transport before acquiring protected inference admission, and
  exempt metadata only by exact method-and-path identity. Otherwise connection failures
  and prefix lookalikes can create debt or bypass the intended boundary.
- A controller must consume the admission authority's live policy rather than inventing
  a second capacity interpretation. Keep debt visible under operator-managed policy, but
  fail closed when the policy itself cannot be verified.
- Fluent meeting prose is not evidence fidelity. Map each substantive sentence to the
  source, avoid padding, separate decisions from assigned actions, and keep human review
  for important client-facing output.
- Mutually dependent lanes need a fresh stopped-preflight receipt, not an assumed button
  order. Capture progress only after accelerator commit, require observed useful work,
  and make master Pause re-wall both lanes before verified shutdown.
- An aggregate interface does not inherit ownership of every record it displays. Keep source
  systems authoritative, isolate failures, and use explicit handoffs. New local actions need
  durable receipts and optimistic revisions; UI busy state alone cannot guarantee idempotency.
- Source-derived action status must bind stable semantic identity so an edited source item
  cannot silently inherit an earlier completion or deferral.
- Public egress makes all readable workspace data potentially exportable. Preserve empty private
  runtime/state views, private/local denial before public allowance, runner-owned inbound denial, stable firewall
  anchors, and counter-independent verification. Prompt and package settings are policy, not a substitute
  for operating-system containment.
- Treat preview coding agents as untrusted workspace occupants: separate their identity and project area,
  deny unrelated files and public egress, disable optional telemetry, record residual access on allowed
  local addresses, and verify that a real generated artifact is accessible to only the isolated harness
  and intended operator.
- Public internet access alone does not authorize hosted inference. A separately owner-authorized hosted task workspace is a narrow exception, with unrelated private and metadata destinations denied. Verify actual permitted traffic and negative route probes. Treat every agent-readable workspace file as potentially exportable.
- Unified-memory dashboards must distinguish system availability, reusable cache, service footprints, and
  accelerator allocations. Never add overlapping service/GPU readings or turn failed attribution into zero;
  show both sources, use one explicit estimate, and verify it during a real memory-heavy workload.
- Model availability in a user interface should be derived from the same compatibility contract as the
  serving controller. Compare complete identifier sets across discovery layers, avoid using provenance as
  an eligibility shortcut, and keep selector visibility separate from actual load and tool-use qualification.
- Generated data-root controls are an ordered safety set. Restore access-denial and index protections
  before an availability marker, publish without overwrite, probe direct data routes for byte exposure,
  and observe a natural scheduled run. Availability alone does not prove protection, and file absence
  does not prove its deletion mechanism. Also test an authenticated page: generated cache indexes may
  outlive their files. Back up the database, use the service's supported consistency scan, regenerate
  rather than copy stale cache, and verify active user-file counts and bytes remain unchanged.

### Human control and uncertain external actions

- A moving image does not prove that a check completed or that the viewer owns input.
  Give each fact its own evidence and state.
- Grant human control only after durable pause and awaited cancellation. Complete old
  input cleanup before admitting another owner; disconnect and verification never
  imply permission to resume automation.
- Framework-generated focus can be a false signal. Test real tab changes, reject
  ambiguous selection and allow cancelled setup to recover.
- Independent account limits need durable accounting. Commit uncertainty before an
  external action, preserve it across interruption, and never recreate a used allowance
  from missing history. A notification receipt follows the same rule: attempted and
  acknowledged are different outcomes.
- Connection and first paint do not acknowledge a completed native focus action. Wait
  for an observed transition under the same owner and browser state; preserve unsent
  text on failure and keep Stop available.
- Record fixture validation separately from deployed usability and real external
  outcomes. A labelled notification receipt does not prove owner viewing or provider
  detection. Unsupported clipboard behavior should remain unavailable, not look ready.

### Revocation must outlive a blocked cleanup task

- Authenticate both directions of a long-lived stream, and enforce expiry independently of
  potentially slow cleanup. A pending cleanup result never extends a revoked capability.
- Bind a person permanently to their saved workspace. Retrying a code-issuance operation
  must preserve its outcome without redisclosing the secret or allocating another identity.
- A safe Start needs the complete approved configuration; a safe Stop needs the exact owned
  resource. Reusing every startup check for shutdown can prevent containment after drift.
- Check the full network attachment set and the actual service identity's directory traversal.
  Restore only wholly missing owned protections; reject partial or changed controls without
  silently repairing them. Keep private qualification distinct from public exposure and real
  external-action proof.

- Reject insecure mutations before consuming their bodies, trust transport claims only at the
  intended ingress boundary and preserve redirect path semantics under a fixed authority.
  Local encrypted fixtures with relaxed certificate checks do not prove public certificate trust.
- Composite evidence can establish a bounded result without turning a failed full-run closeout
  into a pass. Identify the later cleanup and restart checks, preserve fixture failures, and
  distinguish an observed diagnostic race from an application repair.

### Verify the result of exposure and publication

- Keep administrative authorization separate from the runtime's scoped credential. Activate
  application transport enforcement before its public connector and reject destinations outside
  the intended boundary. Authorization success is not evidence of public usability.
- Test actual public certificates, authenticated streams and unauthenticated denial separately
  from private fixtures. Preserve saved identities and uncertain actions during recovery.
- Inspect actual commit identity, parent and diff after creation and rerun checks before push.
  Support valid privacy-preserving identity formats without accepting a different account;
  a configuration setting alone does not prove the resulting commit's identity.

### Do not give chosen credentials a faster guessing path

- Protect secondary lookup, retry and rate-limit identifiers with the same slow-derivation
  principle as the verifier. Apply durable client limits before expensive work.
- Keep an uncertain submission and its request identity together. Confirm an already-applied
  chosen value without revealing it again or implying that replacement is required.
- Preserve credential-reader compatibility during recovery; an unchanged schema does not mean
  an older release can authenticate newly supported credentials.

### Measurements need visible evidence states

- Preserve source units and observation time. Reject superseded responses, distinguish stale
  last-known readings from current data, and keep missing sensors distinct from measured zeroes.
- Bound upstream work across clients; cancelling a browser request does not prove that work
  stopped. Authenticate the reader before accessing measurements with a bridge's authority.
- Keep shared views, open details and keyboard focus consistent during refresh. New observations
  can prove automatic refresh even when the measured number remains stable.
- Label sample usage and cost examples explicitly, and preserve the limits of overlapping memory
  estimates. Hardware telemetry does not establish billing or control authority.
- A failed identity guard must stop dependent activation steps. Verify the exact served artifact
  after recovery and retain earlier failures rather than promoting them to successful runs.

### Quiet refresh is a presentation contract

Keep healthy background updates unobtrusive while retaining observation identity and clear
stale/error recovery. Pause hidden work and schedule only future deadlines. Distinguish cached
response cost from source collection and rendering; concurrent process activity is not an
incremental benchmark.

Render caches must follow every clear/reset path. Require restored content after identical-data
recovery and positive content counts before accepting responsive geometry. Test visible keyboard
continuation across native focus timing, rather than one exact destination, and keep fixture
failures distinct from product defects and final evidence.

### A healthy backend does not prove client compatibility

Bound cache allocation explicitly on shared-memory systems instead of trusting a percentage default.
Preserve intentional per-model budgets. Then test the real client's structured message and tool
history, because a plain-text health probe exercises a smaller contract. Adapt only the incompatible
runtime, fail closed on unsupported content, and require durable assistant output before calling the
selector usable. Record service persistence and reboot qualification separately.

### A new provider needs a new client identity

When the requested outcome is an additional local instance, do not install its provider into the
ordinary user's canonical configuration. Preserve that identity from an exact backup and give the
new lane its own configuration, catalog, application data, and launcher. Acceptance must prove both
sides: the canonical identity is unchanged and the isolated identity completes a real request.

Treat remote activation as one fail-fast unit. Streaming mutation commands line by line can continue
after a preflight exception and leave partial state. Remeasure after any failed activation, repair
from the recorded backup, and retain interactive launch or restart checks as limits until a user can
observe them.

### Remote control is not remote inference

Use an authenticated private SSH control channel to start an agent on the machine that owns its
files and model. Do not forward or expose the model listener merely to make the agent reachable.
Reuse established key authority where appropriate instead of adding a credential, and prove that
server authorization, firewall, and listener bindings remain unchanged.

An isolated user configuration can still collide with project-local discovery when the process
starts in the user's home. Qualify the real login working directory as well as the environment.
Move only the ambiguous home-start case to a neutral project; preserve explicit project choices
and other starting directories. Require a real remote agent turn and app-server discovery, then
record desktop connection discovery separately until it is observed interactively.
## Offline large-model discipline

Repository identity, architecture, quantization and indexed serving artifacts are checked as
one contract. Nested alternate exports do not become serving inputs merely because they share
a file extension. Memory, concurrency, filesystem privileges and network reach remain bounded.
First inference is exercised with offline parser assets, and the final claim depends on a real
client turn—including a harmless tool call—not health status alone.

### Publish the artifact and its provenance together

Validate request identity before constructing any path. Persist intent before an
external submission and preserve uncertainty when response ownership is lost; never
turn a polling error into permission to repeat work. Coordinate local accelerator users
with one lock and fail closed when process ownership cannot be proved.

Expected hashes become evidence only after reading the actual files. Check unresolved
path components before canonicalization, retrieve only an owned output, and make the
artifact and manifest visible through one atomic boundary. A cooperative lock still
cannot govern unrelated software that ignores it, so document that scheduling limit.

### Sampling effort is not a quality claim

Record the exact fixed profile used, verify only its selected model inputs, and preserve
legacy request meaning. More steps justify calling a run higher effort; call it better
only after inspecting the artifact, and keep subject accuracy and production readiness as
separate judgments.


### A voice interruption needs an explicit owner

The worker producing a spoken final answer and the agent performing a task have
different responsibilities. Stopping one must not accidentally cancel the other.
A call generation also belongs to the task that heard the request; reconnecting
a client cannot make an old answer valid for a new call. Test late replies,
producer drain and admission release separately from ordinary audio completion.


## Automatic writes still need independent evidence

In the [supervision exercise](SUPERVISED-LOCAL-TASKS.md), scoped standing authorization removed routine file prompts while backups and final-file checks remained mandatory. Delayed actions needed generation identity, cancellation needed exact owned receipts, and uncertain acceptance stayed fenced. A worker report and advertised tools were insufficient proof of actual effects.


### Recovery must preserve uncertainty

The [phone conversation retrospective](PHONE-CONVERSATION-APP.md) found that a
valid login did not establish authority over every session, and a late native
acknowledgement could invalidate an earlier idle observation. Exact ownership,
retired control identities and newly requested state proof closed those races.
Missing runtime state required saved-history viewing rather than automatic task
continuation. Synthetic microphone capture and scheduled audio established a
browser path; they did not establish physical iPhone permissions or hearing.


### Existing entry, exact intent and truthful completion

The [routing case](CHAT-ROUTING-RETROSPECTIVE.md) illustrates reusing authenticated
identity without imposing an unrequested second password. Actions remained bound
to owner, exact intent and generation; rejected outcomes permitted correction,
while uncertain effects retained durable fences and required positive owned proof.
Stop signalling could not depend on journal success. A terminal notice advanced
only its own proven state and preserved newer errors. Backups, independent review
and preserved original work were distinct from functional game acceptance.


### Precise diagnostics without broader authority

Preserve bounded terminal evidence rather than arbitrary backend messages. Cleanup and uncertainty retain precedence over diagnostics, while persistence faults remain visible. Repeated teardown failures need assumption review and new evidence, not weaker checks. A runtime binding is prospective; it must not rewrite negative historical trials. See the [retrospective](LOCAL-RESPONSE-DIAGNOSTICS.md).


### Durable outcomes and precise limits

Reject missing APIs before crediting input-rejection cases. Treat incomplete student execution as unverified, and trusted checker faults as a hold. Recover repeated-failure pauses from durable evidence without replay. Preserve preceding backups for every source edit; later exact recovery does not erase a timing gap. See [the retrospective](LOCAL-WORKER-COMPLETION-DIAGNOSIS.md).


## Isolate workflow experiments and freeze acceptance before inference

Own-check success does not establish independent correctness or clean finish. Compile trusted checker inputs outside behavior catches, preserve distinct value types, count tool occurrences and require completed validated producers before consumers sharing lifecycle state. Preserve failed freezes and never tune the candidate after inspecting trial output. See [the retrospective](MATCHED-WORKER-WORKFLOW-COMPARISON.md).


## Safe reversal must not depend on a passing upgrade

Keep original failed scores intact. Request identity, terminal settlement, fresh process absence and durable suppression each prove different facts; none should be substituted for efficacy or complete capture. See [the record](REJECTED-THINKING-DEFAULT.md).


## Preserve a failed trial while improving cleanup

A wrapper can exit while a child remains alive. Check exact captured ownership, bound each wait, defer repeated signals through cleanup and preserve initial failures after corrected checks pass. Source correctness and safe reversal do not override failed adoption. See [the trial record](MEMORY-PUBLICATION-BOUNDARY-TRIAL.md).


## Check after a reboot and widen the monitor

Verify mounts, failed services and scheduled jobs after a reboot, and make a monitor re-alert while red. Read a recovery tool's limits first, and retry a transient probe without weakening drift checks. See [the record](SILENT-FAILURES-AFTER-A-REBOOT.md).


### Supervision does not expand worker authority

Only explicitly submitted task content, its files and worker results were eligible for the dedicated supervisor exception. Workers remained local with bounded task-file/check capabilities and no general fallback. Infrastructure, budget, cancellation and incomplete-output failures did not establish intrinsic difficulty. Existing measured marked-section intervention controls remained conservative. Generated scripts received opaque origin and task-scoped assets; lost acknowledgements and unknown settlement retained durable fences rather than optimistic retries. All predecessor artifacts and failed observations remained recoverable.


### Recovery authority must match the deployed credential

Credential fixtures must reproduce production least privilege. Exact owned physical closure plus an existing saved token is distinct from privileged tokenless orphan reconciliation. Missing credentials, uncertain acknowledgements and incomplete stream termination remain fences, not reasons to expand authority or replay effects. Initialization evidence must belong to the actual launch incarnation. Tests must preserve failed observations, immutable task history and predecessor backups. Infrastructure or context failures do not prove intrinsic model difficulty or authorize immediate supervisor takeover.


### Video ownership extends through model release

An empty queue does not prove authority to unload global model residency. Qualification begins with a clean cached-model inventory and carries exact owned operation identity through terminal completion and release. An uncertain submission or asynchronous release retains cooperative exclusion while the saved operation is inspected, without repeating the request. A retained lease file cannot replace a live operating-system lock. Diagnostic cleanup also requires exact process identity and measured memory recovery rather than a broad process-name kill.


### Preserve guards while changing candidate memory behavior

An unloaded model inventory is not exclusion from demand loading or supervisor restart. A bounded candidate needs exact process ownership, atomic descendant containment and continued cooperative exclusion until device release and original-service recovery are observed. A memory-floor stop can occur during mapped cache filling before the engine trims pages; it is not automatically an out-of-memory crash. Supported bounded residency and effective file-read behavior can be tested without relaxing the external floor. Allocation headroom guides sizing and is not a continuous free-memory guarantee. Abrupt owner death retains an exclusion gap that primitive controls do not prove away.


### Durable device admission and truthful lifecycle receipts

A mutex released by process death is insufficient when another controller retains a live inference job. A separate durable ownership record can block admission until job closure, resource release and exact service recovery are proved. Check the record around lock acquisition and fail closed on uncertain state. A launcher identifier may differ from the real operation owner; bind fault tests to the observed ownership contract. A saved request is not proof of effect acceptance, and an unread rejected HTTP body must never become a second request.


### Queued work requires recipient evidence

A queued acknowledgement does not prove delivery. Test the actual asynchronous shell, persist recipient replies and normal exit notifications, and require the sender to relay the result. Role guidance is not filesystem isolation. Private passwordless convenience retains authentication; stop only an exact owned process and verify its absence rather than inferring closure from a supervisor exit. Preserve failed attempts and do not replay uncertain submissions.


### Automatic release is an ownership transition

When an idle model owns a shared device, engine unload alone is insufficient: verify owned processes close, memory returns, original service identities resume and the recovery hold retires. Measure the full natural interval after request completion with browser polling still active. Keep admission fencing and active/queued protection; make timer error handling survive both observation and diagnostic failures. Fixture clock tests establish boundaries, but do not substitute for a natural deployed timeout.


### Actual capacity and warm residency

Match model discovery metadata to measured live server capacity before agent activation; preserve framework minimum assertions. Load acknowledgements require readiness evidence. Change supported saved-session routes alongside defaults. Check warm GPU residency after request completion before admitting video. Make protection a code dependency of mutation, and preserve a failed backup as an exception. An explicitly cancelled review is waived, never an independent pass.


### Serving-host fidelity and shared capacity

Confirm the intended serving host before reusing installed desktop weights. Require explicit authority and native idle-state evidence before releasing another backend. Measure running sequences and shared token capacity separately. Preserve failure-time state and do not replay an uncertain unload. Validate source-built client signatures before activation and use native encrypted enrollment. An owner-cancelled review remains waived, not a passing review.


### Native compatibility and image artifact proof

Match the adapter base and encoder explicitly before downloading alternatives. Protect source, environment and consistent database state before required compatibility activation. Distinguish ephemeral database locks from durable data. Remote-child lifetime and shell error output require actual state checks. Confirm native patch attachment and saved image metadata before calling a request successful; prove owned native cache release. Record sampled memory and owner review waivers truthfully.


### Register before preparation; acknowledge only after native unwind

Preserve exact work ownership when integrating a new engine, include preparatory and translated requests in busy state, and treat unknown cancellation as uncertainty. Inspect the actual runtime cgroup before claiming a swap limit. Preserve watchdog failures and distinguish capacity mitigation from a proven root-cause repair. Scope adjacent findings without silently repairing them.


### Real pixels, immutable receipts and typed generation settings
Mocked graphics checks cannot establish visual correctness. Independent review added nonblocking file handling, queue progress, crash recovery, durable publication and isolated receipt-failure checks. Actual request serialization established sampling zeros after configuration merges. [Boundaries and limits](case-studies/playable-preview-generation-defaults.md).


### Consecutive edits and restart completeness

A per-turn backup does not protect every intermediate version. The consecutive-edit case verified distinct durable predecessors and retained receipts through post-write faults. It also required checking independently supervised application entrypoints after a main restart; the first unsent acceptance failure stayed visible. Terminal/move/delete coverage and a historical test-cache gap remain explicit. [Evidence and limits](case-studies/durable-local-edits.md).


### 2026-10-17 — Failed qualification is a retained outcome

The creative model experiment recorded a timed-out incumbent and a candidate that never reached readiness. A revised experimental resource policy was explicit; it did not rescore earlier failures. Focused negative controls, an isolated real cross-process accounting protocol and actual restoration evidence qualified the recovery-check repair. Existing message rows and profile settings were preserved. Comparative performance, full capacity and causal swap attribution remain unproven. [Case study](case-studies/creative-model-qualification.md).


## Specialist inspection and evidence boundaries

An analysis capability should identify the selected target, preserve source identity and distinguish static observations from runtime claims. Keep optional engine requirements explicit. Qualify actual agent use separately from installation, and bind watchdog disarm to positive lifecycle closure. [Inspection exercise](case-studies/local-software-inspection.md).


### Never replay an uncertain investigation

A missing acknowledgement is an uncertain outcome. Preserve the original request identity, avoid automatic replay and require positive evidence before declaring cancellation or completion. Failure in persistence, process observation or signalling must not bypass cleanup. Apply approval restrictions at the receiving service as well as the page. Preserve clarification drafts while background status checks run.


## Keep a verdict narrower than its evidence

In one publishing case, typed observations of control state, repeated actions and refresh replaced broad visual approval. Missing coverage stayed unresolved. Independent review and broken fixtures tested the checker itself; neither successful interaction nor an image opinion certified full product quality.


## Preserve the distinction between requests and outcomes

A requested stop is not observed stopped state, a successful search is not a completed transfer, and a caption track's presence is not its selection or synchronization. Historical recovery should preserve exact provenance and existing data. A late review is a recorded procedural gap even when later checks verify the resulting state.


## Superseding recovery-scope correction

An approved request is not necessarily pending. Previously available or deleted content requires separate authorization before restoration. A mistaken expansion was reversed through original-state monitoring and positively owned transfer holds, preserving all data and history. Caption comparison supports release consistency only. The revised case study records both corrected assumptions and the remaining fulfillment limits.


### Progress and provenance before automated recovery

The earlier stopped-transfer data-preservation statement was limited to that checkpoint. Later legacy cleanup removed the client jobs; retained partial data is unproved, and excluded previously available items were not restored. Progress resets, native import verification and local authentication support distinct bounded repairs. Future defaults, automatic track selection and wider fulfillment require separate live proof. See the [recovery retrospective](RECURRING-MEDIA-FAILURES.md).


### Current content and current playback state are separate checks

A stable subtitle identifier can serve changed bytes. Validate content, bind it to the intended artifact, and check playback state again before accepting preservation. Distinguish a proved failure from insufficient evidence. Preserve unknown-write authority across retries instead of assuming silence permits another action.

Test the runtime boundary beside the work: prove entry into delayed methods, bounded exit and absence of leftover workers. Check final file identity after slow dependencies and verify backup copies against their actual preimages. Test-runner lifecycle names must not become ordinary helper names. A passing fixture, deployed code, a natural observation and human playback remain distinct levels of evidence.


### Stable targets, fresh authority

Rotate recurring work by immutable target identity, while each change receives fresh linked authority. A new generation must not bypass an uncertain write. Preserve evidence of unchanged outcomes separately from changes.

Concurrency can append legitimate history even while an activation lock is held. Admit only the observed narrow schema, retain its hash and fail if it later changes. Preserve every earlier record. Backup durability includes both file state and the directory entries that make the backup discoverable.


### Preserve uncertainty at a completion boundary

Labels and exit codes are evidence inputs, not completion authority. Validate actual bodies, bind installed bytes and selected streams, and never retry an uncertain mutation merely because its command history expired. A compatibility path must preserve stronger evidence and existing reservations. This is an engineering lesson, not a publication of configuration, access details or deployment instructions.


A stale cleanup plan can justify reducing capabilities rather than widening eligibility. Preserve actual approval provenance, keep conditional recovery separately owned, and distinguish prevention, available capacity, executed work and delivered results. [Retrospective](SESSION-ACCOUNTING-RETROSPECTIVE.md).


### Fulfillment evidence and a narrower transfer boundary

An accepted quality label did not establish a full-length physical asset. A bounded repair qualified source content, retained the original and reused a supported importing service. Intent bytes were sealed before publication; database snapshot sidecars and directory durability were treated explicitly. Unknown writes retained their history and were not replayed. A custom transfer prototype remained unactivated. Complete source checks, installed equality and playback delivery were separate evidence stages, with human checks left unclaimed. [Retrospective](SHORT-ASSET-REPLACEMENT.md).


### Owner-selected thermal policy

Treat a configured software shutdown threshold as a policy, not a hardware specification. Qualify a requested replacement at boundary values, retain independent resource guards, activate the actual supervisor, and distinguish ordinary health evidence from an unperformed thermal stress test. Capture active workload state before service replacement.


### Decision guidance and resource authority

Owner-written instructions can guide a local model without granting it arbitrary execution authority. Offer typed candidates, derive costs outside the model, seal observations across asynchronous reads, reserve before effects, and preserve spending totals across resume. Unknown effects need an explicit conservative resolution path, never automatic replay. Test legacy automation ownership until acknowledgement, not only until input release. Keep isolated model/browser evidence distinct from a consuming production cycle.


### Inventory relevance and cache context

A picker should group choices by the owner's task concepts and filter them for the current location. A cached inventory's origin is not proof of the current context. Test explicit irrelevant examples and invalidate stale choices on missing or changed context; preserving layout alone does not establish usefulness. Warn before an explicit save removes previously selected items.


### Native contracts and safe retirement

A test double that implements an assumed native action cannot qualify that assumption. Keep production controls unavailable until the actual contract and postcondition are established. Validate missing budgets before any setup change. During rollback, inspect shutdown hooks: an inactive task may still issue cleanup effects. Preserve current state and unresolved/reviewed receipts, archive retired source, and verify the previous user workflow rather than replaying old state.


## Host coding work and completion authority

A model endpoint, host tool access and a messaging completion are separate authorities. [The delegation case](case-studies/host-capable-coding-delegation.md) uses immutable jobs, identity-bound worker control, automatic preimages, local inference and a required result guard. Accepted scheduling is never recorded as sent; stale or duplicate completion events never replay file mutations. Broader host permissions require explicit owner scope and do not authorize unrelated changes.


## Separate worker progress without another agent

A delegated coding workflow gained a separate owner-only messaging progress feed. An independent reporter observed existing durable job states and completed tool records; it did not run another model, repeat tasks or restart active workers. One message per job was updated with state, completed-action count and safe file names. Raw commands, tool results, task text and credential-like names were excluded. An explicit status command provided a fresh snapshot.

Private-chat pairing checked both sender and chat against the existing owner allowlist. Delivery records distinguished confirmed message identifiers from ambiguous initial sends; a restart did not blindly resend an uncertain message. Message edits could retry without creating new job messages, and old completed jobs were excluded from the initial feed. Nine focused controls covered pairing, redaction, progress edits, historical suppression, restart recovery and transport uncertainty. The owner started the separate bot; the messaging API confirmed the welcome and first real-job progress message. That confirms API acceptance, not that the owner read the message. The feed reported worker activity, not proof that an application was correct.


### Live activity rather than completed-actions only

Owner feedback showed that completed-action counts appeared frozen during a slow command. The reporter now reads unmatched tool-call records from the worker session and uses local inference activity to distinguish a running tool from model generation. Safe fixed labels describe file inspection, edits, tests and network checks; commands and outputs stay private. An elapsed-time heartbeat updates the same job message while work continues. Thirteen focused checks passed, including pending network requests, test classification, heartbeat changes and stable completed-job messages. This is observed execution status rather than model reasoning or a promise that an external source will respond.


### Useful progress comments alongside activity

A timestamped activity label still did not explain what the worker had found. The feed was extended to forward ordinary assistant progress comments from the task session, with code-block omission and credential redaction; private reasoning columns and tool outputs are never selected. Attachment starts with the latest comment, then follows new comments without historical flooding. Durable comment cursors distinguish confirmed and uncertain sends. Status commands refresh the existing live message instead of creating stale snapshot replies. Fifteen focused checks passed, including comment order, deduplication and redaction; the messaging API accepted an actual worker comment. These are attributed worker reports rather than independently verified conclusions.


### Automatic flowing activity, without status requests

A further owner clarification rejected an edited dashboard-style message as the main interaction. The reporter now appends automatic chat messages for observed action and phase changes, ordinary worker progress comments, long-step keepalives and terminal outcomes. No status command is required. Several actions completed between polls are summarized together, and a slow unchanged step produces a bounded keepalive rather than constant repeated notices. Per-event send intents are durable before the external call; uncertain sends are not blindly replayed, while later distinct events can still progress. Eighteen focused checks passed, including automatic new messages, restart deduplication, no-input keepalive, later events after uncertainty and exactly one final-state message. The messaging API accepted a new live activity message without an owner status request.


## Coaching a delegated worker at an evidence checkpoint

A local coding worker spent too long exploring unreliable public search sources. Instead of replacing it after a failed attempt, the supervisor reproduced concrete draft defects and supplied four independent acceptance checks plus a bounded repair plan. Source availability, collector correctness and scheduled delivery were treated as separate gates. Existing scheduled jobs were preserved; no schedule was to be promoted before positive live-source evidence.

The original runner lacked a guidance channel. A controlled same-job continuation preserved its files and coherent conversation snapshot, verified the exact worker identity, and resumed implementation locally. Later guidance used the assistant runtime’s native safe-boundary steering rather than restarting tools. Guidance requests were authenticated and content-idempotent; a pending directive could not be overwritten before acceptance. Five guidance controls, seventeen handoff regression checks and eighteen progress controls passed. A live continuation and subsequent native steering receipt were observed. The independent collector checks initially exposed two assertion failures and two error-handling errors; these failures were retained as the repair target, not weakened to obtain success. The worker’s resulting collector and source access still required their own review; guidance acceptance alone was never labelled task completion.

The same interaction also removed repeated role headings and job identifiers from owner-facing progress messages. Plain progress text continued to flow automatically. The lesson is that delegation requires a feedback path, preserved work, bounded checkpoints and truthful evidence, rather than simply starting another model and waiting.


### Collector review: repaired code, unfinished activation

Independent reruns passed four unchanged acceptance checks and six worker-authored collector tests. Review rejected an initial state-safety test that had mocked out persistence; its replacement exercised a real positive-result dry run and contrasted it with the genuine commit path. A malformed regex introduced during repair was fixed after an actual import contradicted a stale-cache explanation. The local worker made the implementation changes; the supervisor supplied failures, guidance and review.

The live source produced indexed candidates, including older posts. The worker exceeded the requested probe bound and removed its newly created discovery state without a recorded preimage; later preservation of an absent file was not called a backup. Existing scheduled-job definitions remained unchanged. Default collection still committed discoveries before notification delivery, so the monitor was not activated as a qualified scheduled service. The worker’s completed run returned a partial outcome. This case demonstrates useful coached repair and continuing limits in autonomous boundary adherence; tests passing did not erase the unsafe cleanup or qualify freshness, scheduling or natural delivery.


## Co-resident load observability

[A successful first load](case-studies/faster-local-decoding-and-coexistence-recovery.md) does not qualify reload safety. A telemetry timeout can trigger a protected service’s own shutdown even without a sampled memory or temperature trip. Preserve failed invariants after recovery, inspect terminal work queues, and obtain explicit authorization before material requeue or permanent cleanup. Do not weaken a safety check to obtain a passing trial.


## Repeated workload gates before model replacement

A candidate can repair code faster while repeatedly missing one important image class. Retain per-case decisions and compare both repeat passes through the installed pipeline; do not average away a persistent regression or omit the baseline’s own errors. A stopped service owner and a failed unit are not equivalent states: require positive closure of the owned GPU process before release or recovery. [Observed trial and limitations](case-studies/warm-coding-speed-and-image-regression.md).
