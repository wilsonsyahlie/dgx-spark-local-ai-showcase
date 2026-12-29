# Troubleshooting case studies

These cases are retrospective and intentionally omit production identifiers, endpoints,
paths, and current private state. Each follows the same structure: symptom, competing
hypotheses, measurement, decision, verification, and reusable lesson.

## Evidence-bound generation for a high-consequence document

**Problem.** A job-specific CV needs persuasive emphasis, but a general language model
can silently broaden scope, add years, or turn preferred qualifications into implied
experience.

**Decision.** Separate selection from truth. Keep an approved fact catalogue with stable
identifiers, treat the job page as untrusted input, and require every generated claim to
cite evidence. Validate identity, role ownership, and numbers deterministically, then use
a second local entailment check. If generative drafts repeatedly fail, use exact approved
language rather than weakening the gate. Target employer and role labels are separately
grounded in the supplied job or replaced with neutral wording.

**Verification.** Focused tests covered prompt-control text, malformed or mismatched
evidence, unsupported numbers, unsafe filenames and file types, session tampering,
restart recovery, and exact two-page output. The real encrypted workflow processed an
injection-bearing description, surfaced unsupported qualifications as gaps, preserved
the employment chronology, and produced the PDF, editable source, and evidence report.
Responsive intake and result views were inspected separately.

**Lesson.** For consequential writing, the model should choose and explain evidence—not
become the source of truth. A safe fallback is less eloquent but more valuable than an
unverifiable success.

## 1. A healthy local model was not receiving conversations

**Symptom.** The local inference service was loaded and responsive, yet interactive
messages produced no local request activity.

**Initial hypotheses.** The likely causes appeared to be a stale gateway, network
namespace mismatch, or an incompatible model API.

**Measurement.** Gateway configuration inspection showed that an installer default had
selected a cloud provider. Local health checks were therefore irrelevant: the working
local service was simply not on the conversation path.

**Decision.** Restore an explicitly local base URL, remove cloud fallback, and make the
effective route part of reinstall and restart verification.

**Verification.** A real interactive turn reached the local endpoint, used the expected
logical model identity, and produced a user-visible reply. A configuration check was added
so a future reinstall cannot silently repeat the mistake.

**Lesson.** Verify the path actually used by the product, not the component you expected
it to use.

## 2. Two individually safe models failed when their lifetimes overlapped

**Symptom.** A scheduled media workflow intermittently failed during transitions between
vision analysis, text selection, and hardware rendering. Each model fit in memory when
tested alone.

**Competing hypotheses.** The first suspicion was a driver fault or an undersized memory
floor. Process and kernel evidence instead showed that the outgoing model remained
resident while the next model began loading.

**Root cause.** Keep-alive behaviour crossed phase boundaries. The pipeline was sequential
at the application level but concurrent at the memory-residency level.

**Decision.** Add explicit unload boundaries before every incompatible phase and keep the
shared workload lock until final cleanup completes.

**Verification.** A bounded vision-to-text-to-render run showed only the intended model at
each phase, ended with transient inference empty, preserved the resident assistant, and
produced no new allocation warning.

**Lesson.** On shared-memory systems, phase order is insufficient; model lifetime is part
of the workflow contract.

## 3. A scheduled job said success while its children had failed

**Symptom.** The scheduler reported success because it had queued work, but the resulting
artifacts were missing.

**Competing hypotheses.** The launcher exit code suggested success. Resource metrics did
not show an out-of-memory event. Child receipts revealed that processing failed later at a
shared-lock access boundary.

**Root cause.** The scheduler tracked acceptance, not outcome, and the unprivileged worker
could not reach the lock through a private parent directory.

**Decision.** Expose the same lock inode at a non-secret runtime path, fail the guard with
an actionable error, and persist separate launcher, child, artifact, and delivery states.

**Verification.** Focused lock-access tests passed; the worker failed closed when the lock
was unavailable; later natural execution produced terminal child receipts and artifacts.

**Lesson.** `Queued` is a transport fact. Completion requires terminal work, an inspected
artifact, and a truthful delivery outcome.

## 4. A technically strong candidate model failed the actual agent contract

**Symptom.** A larger candidate passed throughput, long-context, coding, tool-selection,
and one-shot live checks. After promotion it mishandled a corrected multi-turn request and
ignored a safety-sensitive instruction.

**Decision point.** Keeping the candidate would have optimized benchmark results while
weakening the owner-facing contract. The correct action was rollback, not another prompt
patch.

**Action.** Restore the prior qualified model behind the unchanged logical identity,
remove candidate-only configuration through supported controls, and retain the failed
promotion as evidence.

**Verification.** Protected API checks, a local deployed-agent canary, and user-path tests
passed after restoration. The evaluation suite was expanded to include corrections across
multiple turns.

**Lesson.** Promotion criteria must model how the system is used. A rollback can be the
most evidence-driven release decision.

## 5. Retrieval looked grounded but could still cite invalid evidence

**Symptom.** A generated answer could include citation-shaped labels even when the labels
did not correspond to the selected evidence.

**Decision.** Treat model citations as untrusted output. Retrieve evidence first, number it
outside the prompt, range-check every returned citation, and refuse to present an answer
when the evidence set or labels are invalid.

**Verification.** Valid synthetic evidence returned a grounded answer; empty retrieval and
out-of-range labels produced safe review responses; test records were then removed from all
memory layers.

**Lesson.** Grounding is a pipeline property, not a tone of voice.

## 6. A powerful accelerator was busy in bursts but the pipeline stayed slow

**Symptom.** Thousands of selected files remained, yet the optional local accelerator
alternated between sharp utilization peaks and idle gaps. A dashboard also compared files
in the whole pipeline with instantaneous GPU requests, making the mismatch harder to
interpret.

**Competing hypotheses.** The obvious explanation was too few workers. Other candidates
included storage latency, model reloads, insufficient request parallelism, and a local
stage serializing otherwise independent workers.

**Measurement.** Adding two workers produced only a 2.6% average completed-file gain
across two fixed windows, so the prior topology was restored.
Stage traces then showed Personal workers converging on local embedding during final
index preparation.

**Decision.** Offload only Personal embedding batches to the accelerator. Keep file
orchestration, non-Personal private work, admission, pause controls, and semantic-index
mutation on the primary workstation. Require both resolved Personal scope and dedicated-worker
identity, validate the complete vector set before any index change, pin compatible local
model identities, and never fall back silently after remote failure.

**Verification.** A matched two-minute window improved from 22 to 64 completed files.
A separate hardware window averaged 74.4% utilization and peaked at 99%. Representative
local and remote embeddings had the expected dimension, cosine agreement of 1.0, and
identical rankings. Alternating language and embedding calls proved both models remained
resident. Pause drained active work within ten seconds with no orphan admission state.
Negative tests covered count, dimension, numeric type, non-finite values, zero norm,
endpoint failure, model identity, scope, and literal folder boundaries.

**Limit.** The utilization sample was separate from the throughput comparison, and both
results were workload-specific. They demonstrate a measured bottleneck removal, not a
promise of constant GPU utilization or universal speedup.

**Lesson.** Optimize completed useful work, not worker count or a single utilization
graph. Move the measured bottleneck while leaving trust and mutation boundaries intact.

## 7. Correct quarantine made an unrelated accelerator look broken

**Symptom.** A status interface said the optional accelerator might be healthy but the
Knowledge worker was not consuming its results. The background pipeline repeatedly
retried instead of completing files.

**Competing hypotheses.** The accelerator itself could have been offline, the worker
could have lost its remote route, or admission could have blocked a primary-machine
phase. Endpoint checks alone could not distinguish these cases.

**Measurement.** Interactive model front doors had reached their upstream read deadline
and correctly quarantined ambiguous reservations. After the front doors stopped accepting
new work, detached backend requests still appeared running with no clients and no token
progress. Repeated quarantined reservations had consumed enough shared capacity to prevent
the Knowledge background profile from entering.

**Recovery.** Both ingest lanes were paused and drained. An explicitly approved local
backend restart was performed only after frozen-work evidence was established. The
admission authority then used its own idle probe to reconcile exact quarantined leases;
the persistent state layer was never edited directly.

**Prevention.** Interactive requests now consume a second, narrower capacity whose cap
preserves the Knowledge reserve and a safety margin in the shared pool. The status
component reads the authority's live policy and distinguishes “another phase can
admit” from “the required phase is already admitted.” Quarantine, probe-gated release,
and intentionally exclusive workloads remain unchanged.

**Verification.** A contract simulation filled the interactive-only pool with quarantined
leases, refused the next interactive request, and still admitted Knowledge. Admission,
front-door, controller, guard, and responsive-layout suites passed. The deployed workflow then
showed terminal file progress, successful local accelerator language and embedding
results, an active user-facing state, and zero quarantine debt.

**Follow-up.** The model front door now gives each protected chat an exact backend
identity and observes downstream EOF while waiting for headers or stream chunks. A
private authenticated control aborts only that request; the lease is released only when
the backend proves that it existed and is now absent. Live streaming and pre-header
disconnects both returned engine and admission state to idle without restart, followed
by a normal agent canary. Failed, unknown, or ineffective abort still quarantines.

**Limit.** A fully quarantined interactive pool can still deny new chats when the engine
cannot confirm cancellation. That is the residual fail-closed tradeoff; unattended
backend restart or unproven lease deletion was not introduced. The reserve prevents
starvation by this failure class; it does not guarantee zero background latency under
unrelated intentional contention.

**Lesson.** Quarantine correctness is not enough. Bound one profile's failure debt so it
cannot starve an unrelated profile, make operational UI read the same live policy as
the authority it explains, and treat cancellation as a transaction whose commit is
verified backend absence.

## 8. A delivered briefing was not yet a trustworthy briefing

**Symptom.** A recurring local web scout completed and delivered its first professional-
opportunity report. The saved output included useful leads, but also stale or blocked
listings and one clearly low-fit role from an unrelated project domain.

**Competing hypotheses.** The search might simply have found a thin market, the fit score
might have been too generous, or the prompt's verification language might not have been
structural enough. Opening the artifact showed the last two were both true: search
snippets had been treated as verification and weak results had been used as padding.

**Decision.** Treat the delivered report as qualification evidence, not a verified
baseline. Classify each candidate into exactly one state. Verified matches must clear a
fit threshold, readable authoritative-page check, requirements-evidence check, and
recency/open-status check. Unverified leads are separate, unscored, and capped. Low-fit,
stale, closed, or domain-mismatched candidates are excluded entirely.

**Verification.** The direct run reached terminal completion and had a durable delivered
receipt. The artifact was opened and privacy-checked. An independent review rejected the
first correction because state separation remained advisory; the mutually exclusive
rewrite passed. Scheduler state, local inference, duplicate continuity, next-run state,
and preservation of an unrelated active workload were checked. No second external test
was sent.

**Limit.** The direct run proves the agent and delivery path. The first natural trigger
and the corrected prompt's next live report remain unobserved by explicit owner waiver.

**Rollback.** Remove the isolated schedule and restore the backed-up scheduler state;
unrelated briefings and active Knowledge work remain outside that rollback.

**Lesson.** Transport success is not content quality. Verify the artifact, make evidence
states mutually exclusive, and prefer an empty verified section to padded recommendations.

## 9. A polished meeting summary was less trustworthy than a sparse one

**Symptom.** A local agent produced well-structured meeting notes and senior summaries,
but live tests showed that polish could hide unsupported recommendations, inferred risks,
an invented action owner, and one wrong absolute date. It also created a document when
the request asked only for text suitable for pasting into chat.

**Competing hypotheses.** The model might simply need a stronger instruction, the skill
could be routing under an action-extraction name, or the requested bullet count might be
encouraging filler. Repeated synthetic tests showed all three contributed: natural skill
selection was probabilistic, ambiguous guidance invited inference, and sparse topics were
being padded to satisfy a presentation target.

**Decision.** Split the workflow into detailed-record and senior-summary modes. Require
every substantive sentence to map to supplied evidence; preserve uncertainty and speaker
attribution; never turn a decision into an assigned action; and verify relative dates with
a deterministic calendar utility. Use fewer bullets when the source is sparse. Treat
inline text, file creation, task creation, and external delivery as distinct permission
boundaries.

**Verification.** The skill schema and routing index passed. Synthetic requests exercised
both modes, missing deadlines, attributed claims, relative dates, and the inline-only
boundary. Unrequested test artifacts were removed from the live data area and retained
only in private rollback evidence; no external message was sent. The refreshed agent was
healthy and an independent review accepted the final instruction and evidence record.

**Limit.** A skill is prompt guidance rather than a deterministic factual validator. The
local model can still occasionally embellish or compress a relationship incorrectly, so
important client output requires human review before sending.

**Lesson.** Summarisation quality is bounded by evidence fidelity, not fluency. Prefer a
sparse truthful draft to a complete-looking one, and never let a formatting request imply
permission to create or deliver an artifact.

## 10. Two safe Resume controls deadlocked each other

**Symptom.** A large Knowledge backlog remained while both the primary queue and an
optional accelerator showed blocked Resume states. Demand existed, but neither lane
could produce the evidence required by the other.

**Root cause.** The controllers formed a circular dependency across two structural pause
walls. The UI added ambiguity by treating control-response success as proof of activation
even when the returned state was blocked.

**Decision.** Accelerator Resume now performs a stopped, request-bound preflight while
both walls remain. Queue Resume accepts only that fresh receipt, verifies worker topology,
commits the accelerator, and then requires terminal queue progress plus observed relay
work. Master Pause recreates both walls before verified remote shutdown.

**Verification.** Focused negative contracts rejected stale, future, mismatched, and
wrong-phase evidence. Independent review found keeper and rollback races. A periodic
keeper collision during live deployment failed closed and led to holding the keeper only
after stopped preflight. Two live activations, an immediate pause/recovery cycle,
responsive browser checks, and a subsequent natural keeper run passed.

**Limit.** Foreground work may still delay background Resume by design. The supported
recovery is to wait and retry through the control plane, never to delete a wall manually.

**Lesson.** Cross-controller readiness is a transaction, not a button order. Preserve
walls through preflight and claim success only after the requested hardware path performs
useful work.

## 11. A modular selector was not yet a safe model manager

**Symptom.** A separate creative-writing inference lane could switch allowlisted models,
but adding one still required manual operational work. A generic repository field would
have been convenient while also creating a path from browser input to a high-privilege
model runtime.

**Root cause.** The immutable built-in manifest was correctly read-only and loaded only
at controller startup. There was no separate authority for inspection, download,
verification, durable progress, or safe registry publication.

**Decision.** Keep the built-ins immutable and introduce an unprivileged manager with a
separate atomic registry. Accept only a narrow reviewed public safetensors class; freeze
the exact immutable proposal before explicit expiring confirmation; enforce disk reserve,
resumption, cancellation, and available artifact hashes; and map eligible models to a
fixed serving profile rather than repository- or browser-supplied arguments.

**Verification.** Verification covered malformed input, registry collision, interrupted-state
recovery, cancellation, expired confirmation, and a publisher changing repository head
between inspection and confirmation. Independent review found the head-drift and repeated
polling-confirmation defects before completion; both received dedicated regressions. Live
inspection and cancellation exercised the user path without downloading a new model, and
both isolated inference lanes generated afterward.

The first completion claim was subsequently falsified by the real chat UI. Its middleware
attached automatic tool choice to a plain greeting, which the writing runtime correctly
rejected because no tool parser had been qualified. The proxy made diagnosis worse by
discarding the upstream reason. The repaired boundary preserves structured errors and
removes implicit tool/provider fields for this text-only lane. The exact full middleware
payload then streamed successfully, while the primary agent remained unchanged.

**Limit.** Metadata and artifact checks do not prove runtime compatibility. A newly
registered model becomes proven only after a real load and generation; failure restores
the prior secondary model. Private repositories, remote code, adapters, unsafe weight
formats, and automatic deletion remain deliberately unsupported.

**Lesson.** Model modularity requires separate authorities. Freeze what the owner
approved, keep data from becoming commands, distinguish registration from promotion,
and prove the actual GUI payload rather than a simplified proxy canary.

## When enabled search was only presentation state

**Symptom.** A secondary local model claimed it could not browse even though the chat
interface showed search enabled. After being told a search engine was connected, it
merely agreed; no search request occurred.

**Root cause.** A prior compatibility boundary discarded native tool declarations, and
the model-server launch had not enabled its checkpoint-compatible parser. The search
backend also depended on public engines that were temporarily rate-limited.

**Repair and proof.** Tool behavior was enabled only for the matching checkpoint. A
continuation test exposed and then eliminated protocol-marker leakage. Repeated
structured calls, abstention, streaming, parallel calls, provider observation, and a
grounded cited response passed. The primary agent remained isolated and unchanged.

**Lesson.** Treat user-interface state and model self-report as hypotheses. Prove the
entire chain from tool injection to external retrieval to clean grounded continuation.

## A startup-ordering bug that consumed capacity after every restart

A local inference service repeatedly left stale resource reservations behind. The
authority required an exact absence proof, but the endpoint providing that proof was
not available until after reconciliation—the classic circular startup dependency.
The fix exposed only the narrow boolean proof endpoint during initialization, held all
ordinary traffic behind readiness, and failed closed if reconciliation did not finish.
Tests exercised ordering and cleanup, and a repeated live restart demonstrated that
no new stale reservation appeared. The broader lesson: safety probes must be available
at the lifecycle phase in which the authority needs them, without prematurely making
the application ready.

## Resource boundaries should follow where work actually executes

A remote acceleration pipeline appeared healthy but made no progress whenever a local
interactive model consumed substantial unified memory. Its workers were still blocked
by a safety floor designed for local heavy computation before they could even dispatch
remote work. The fix moved that boundary: remote queue admission may proceed, while any
fallback into local heavy processing must reapply the original floor. Tests pinned both
sides of the boundary, and a live run proved completed files plus remote inference before
the natural supervisor safely stopped the remote lane at zero backlog.

## A meeting-notes application should ask before it assumes

A disciplined summary prompt was extended into a durable private workflow for transcripts
and recordings. Evidence extraction and final writing are separated by an explicit
clarification stage, so unclear ownership, dates, terminology, speaker identity, or
decision status can be answered—or deliberately left unresolved—before the notes exist.

Synthetic live tests found that generation alone could still overwrite an explicit title,
confuse an action deadline with the meeting date, omit references, or drop a human answer.
Deterministic preservation rules close those gaps. Restart-safe history, bounded inputs,
retryable local transcription, cancellation, stale and duplicate action protection,
exports, negative request tests, and phone layouts were exercised as part of the product.
The published lesson is not that ambiguity can be eliminated; it is that ambiguity should
be represented, routed to a person, and retained when unanswered.

The workflow was finally surfaced through a dedicated category in the existing private
launchpad. The integration reused its established navigation state rather than adding a
second router or proxy, preserved the original app collection, and changed no backend.
Focused pairing, target, deep-link, refresh, and responsive checks proved that the new
entry remained visible on a phone and still opened the private application. The result is
a useful reminder: discoverability can be improved with a small reversible interface
change, without turning a launch card into a new trust boundary.

## Narrow reuse after a failed model promotion

**Problem.** A coding-oriented model was valuable on isolated engineering tasks but did
not meet the behavioural bar for the personal agent. Direct editor reuse risked coupling
developer traffic to personal context and agent authority.

**Boundary.** The retained model became an explicitly started editor-only lane with its
own authentication, logical identity, resource accounting, and exact-owned lifecycle.
It receives no personal memory or retrieval mounts and cannot automatically stop another
workload.

**What testing found.** A shared accounting-service restart invalidated the assumptions
of a dependent secondary-model controller, which safely unloaded its backend; the prior
state was restored and reloads now require zero active leases. A browser test also found
a synchronous duplicate-click race that ordinary rendered busy state did not prevent.

**Honest result.** Authentication, unloaded behavior, refusal gates, recovery, and real
responsive UI states passed first. When an owner-approved window later enabled a real
load, it exposed canonical identity, internal routing, and loading-floor assumptions that
unloaded tests could not see. Each failure cleaned up or remained quarantined rather than
guessing. After repair, a smaller compatible model passed fresh start, authenticated
generation through two clients, and supported stop with memory return. A delayed check
then disproved restart adoption because the lease belonged to the old controller process.
The corrected restart safely unloads the exact idle backend, releases that lease, returns
Stopped, and requires a fresh owner start; this canary also passed. The larger model's
full lifecycle remains explicitly untested.

The first selector also exposed a familiar product gap: it could choose only a built-in
entry even though a compatible coding checkpoint was already stored locally, and it had
no safe self-service path for adding another model. The follow-up reused the creative
lane's authority split: an unprivileged manager freezes an immutable public proposal,
requires explicit confirmation, verifies a bounded cancellable download, and publishes
an atomic registry without accepting serving arguments from the browser.

Local inventory remained a different trust path. It performs no network request or
registry write and admits only one unambiguous immutable snapshot whose coding identity,
runtime family, quantization, tokenizer, contained weight set, context, and size all pass.
Built-in and registered entries take precedence, and the interface labels provenance.
Live browser evidence showed the compatible existing option while unrelated cache entries
stayed absent; the model remained unloaded because its resource floor was not available.

The next expectation exposed another distinction: a standard endpoint is not automatically
present in every harness. One web client persisted its provider catalog after first launch,
so an asserted, backed-up configuration transaction added the Coding lane with a distinct
prefix and preserved the existing secondary provider. Authenticated refresh, restart,
desktop/phone selection, and unloaded-error behavior passed. Other clients can reuse the
same standard contract when they support custom providers; closed clients cannot be made
compatible by relabeling the server.

The activation lesson was sharper than “add an integration test.” Runtime identity must
be compared with the container engine's inspected canonical values, and an internal-only
network must not be paired with an assumed host mapping. Initial recovery from quarantine
also required three independent facts: exact process identity, an authenticated backend
response, and a refreshed matching lease. But those facts cannot transfer a process-owned
lease after restart; safe recovery must unload, release, and return Stopped. Finally, a selector's computed start
gate did not prove that a separate fixed loading floor fit the same model. The full fresh
cycle caught that mismatch, preserved the hard resource ceiling, and turned measured
headroom into an explicit guarded policy.

## When a technically valid CV was still the wrong CV

The first real output from a private CV tool passed evidence validation and had exactly
two pages, yet it failed the user's actual requirement. A generic PDF renderer had lost
the established typography, hierarchy, date-column structure, bullets, editable format,
and descriptive naming convention.

The fix promoted the approved editable template into a frozen application contract.
Every generated field is escaped, local compilation is resource-bounded with shell
execution disabled, and page size/count, embedded fonts, layout diagnostics, links, and
source pairing are checked before release. PDF and editable source now share a persisted
safe company/role name automatically. The rejected real artifact was rebuilt in staging
and visually inspected before activation. A real narrow browser pass then caught stale
missing frontend assets after the build; a targeted web restart restored the bundle, and
the repeated authenticated result view passed tap-target and overflow checks.

The useful lesson is that document fidelity is not cosmetic. Output format and filename
are part of the user workflow, and a test suite must compare against the real established
artifact rather than a developer's interpretation of “similar.”

## When true evidence still told the wrong story

A follow-up review found a second failure mode: a CV can contain only supported facts and
still be weakly tailored. The system had selected nearly every employment bullet and every
personal AI project, then used a fixed heading that implied those projects were industry
programs.

The correction kept the established format byte-identical while separating provenance and
relevance from presentation. Employment evidence now has a strict selection budget. Personal
projects are metadata-marked, use a truthful heading, and must pass an alias-aware concept gate
wherever they appear. Requirement-match strength receives entailment review, scoring is derived,
and fallback obeys the same limits. Generic project-management vocabulary cannot make a personal
project relevant by itself.

Boundary, synonym, acronym, false-positive, leakage and two-page tests passed, followed by an
opened real artifact. The owner chose direct agent drafting for that artifact, so future live-
model behavior remains explicitly unqualified. Evidence truth, job relevance and provenance
need separate enforcement.

## An action dashboard is an ownership boundary

A request for one place to see and act on current work sounded like a presentation task.
The harder problem was avoiding a second source of truth. Letting an aggregate page directly
edit goals, inbox records, intelligence decisions, health state, and meeting notes would have
mixed unrelated consistency and retry contracts.

The retained workspace owns only personal commitments and overlays on finalized meeting
actions. Other records remain in their authoritative systems and use explicit handoffs. The
new action surface is a fixed create/complete/defer/reopen vocabulary with optimistic revisions
and durable idempotency receipts. Exact retries replay; stale tabs and request-ID reuse fail.

Meeting-action identity binds exact source fields, so later editing produces a new item rather
than inheriting an old status. Source failures are independent. Concurrency, partial failure,
restart persistence, real browser actions, duplicate clicks, desktop overflow, and phone layout
were tested. A real finalized meeting action was unavailable during qualification and remains
truthfully fixture-proven. The useful lesson is that a calm executive interface depends on
precise authority and transaction semantics underneath it.

## Recover only work that cannot have acted

A later factory run exposed incomplete JSON in a model-generated tool call after the inference endpoint
had accepted the stream. Replaying the full agent could have repeated earlier actions. The repair instead
withholds one bounded model response and regenerates only that undelivered response, once, after a
terminal structured classifier and fresh checks of the live run, client, exact model, stateless request,
and local-only tool shape. Every other failure remains visible, and resource and telemetry limits stay
explicit.

The same run exposed wasted package-index retries inside an intentional network wall. That wall was not
weakened. The agent now receives a read-only inventory of available versions, while package installation
is no-index, noninteractive, and zero-retry; unavailable essentials are reported rather than disguised.
No package repository or dependency was added. A harmless live canary proved the real shell inherited
the policy. Recover only work that cannot yet have produced side effects, and make immutable environment
constraints discoverable before an agent acts.

## When the factory was deliberately brought online

After the owner explicitly accepted public-Internet exfiltration risk, the factory gained public-address
egress without gaining private-system access or inbound exposure. The runner sees private empty runtime
and state roots with only its workspace and required local channels exposed. Private and local routes are
rejected before public traffic is allowed, and new inbound connections to runner-owned listeners are
blocked. A natural job verified public retrieval and exact artifact creation; separate probes verified
the negative boundaries and unchanged local-model identity. Environment variables and prompt rules guide
package behavior, but the operating system—not agent compliance—carries the containment claim.

## When a nonexistent tool looked like success

A local model emitted a well-formed call to a function the harness had never offered. The harness logged a
router failure but exited zero, and the factory inherited that false success. The corrected response
boundary validates exact flat and namespaced function pairs before delivering any buffered output. It may
regenerate one undelivered response, but repeated defects and mixed valid/invalid calls release nothing and
return a generic failure. Online search declarations remain supported, while a response that has actually
performed a hosted search is never regenerated.

A runner-level backstop also waits for complete output and turns the exact router diagnostic into failure.
Review-driven tests covered real schema shape, mixed call order, delayed errors, retention limits, and
bounded retry construction; a harmless natural build then verified the normal path. A successful process
status is evidence, not authority, when the surrounding protocol has already proved failure.


## Recoverability behind an orbital sandbox

A plausible animation can hide incorrect state ownership. In an orbital sandbox, a database write request could succeed before commit, a delayed calculation could belong to a previous universe, and a hovered editor could retain coordinates from an older instant.

The implementation waited for transaction completion, compared revisions inside the write, rejected late work by its owning generation, and fetched current body values when editing began. Removed universes stayed recoverable and rejected late saves. Complete recorded snapshots made rewind independent of reverse integration.

Tests connected these boundaries to visible recovery: aborted and failed writes retained committed state, competing tabs could not silently overwrite it, removal did not create an unsolicited replacement, and a name-only edit preserved current coordinates. The lesson was to verify the user's recoverable state after an action or failure, rather than infer durability from the rendered scene.

## Recognizable pixels cannot prove a saved world

A classic game could look correct while a released attack remained active, a click
missed its visible control or a skill effect produced no authoritative damage.
Conversely, an authenticated map-entry event could arrive before the first visible
world frame. Small reproductions and real screenshots separated these claims.
Original music required matched content and actual output; focus muting required
measured gains and uninterrupted source continuity.

Recovery required the same discipline. A trade needed conserved inventory after
reconnect, and service restart needed comparison with saved state captured before
the stop. A successful create command could still leave a failed validation step.
Retaining exact partial state allowed a narrow continuation without pretending the
earlier action had succeeded. Checking optional metadata across all selected images
prevented repeating an initially missed sibling case. Fidelity, authority, visible
readiness and recoverability each needed their own evidence.

## Simpler presentation, stronger observation boundaries

A dashboard could look finished while still showing sample usage or turning a missing sensor
into a believable zero. Replacing those examples required bounded read-only collection, source
observation identity and explicit partial coverage. An old action receipt exposed another
problem: successful replay proved a prior outcome, not present hardware state. Only a subsequent
observation could restore the measured view.

Presentation optimizations needed equal scrutiny. Empty-data recovery had to leave its loading
state, refresh could not replace a focused pricing link, and long real content had to fit a phone.
Independent review and final activated checks connected these failures to specific corrections.
The lesson was to simplify the interface while preserving evidence about authority, freshness
and what remained unknown.

## A healthy local model could still be unusable from the editor

**Symptom.** A selected local model first failed during shared-memory loading. After the memory
failure was corrected, the backend returned healthy responses to a plain-text probe but the editor
still could not continue a real task.

**Cause.** Percentage-based cache sizing expanded against shared system memory, and the serving
runtime's Responses endpoint accepted a string but not the editor's structured conversation and
tool-history input.

**Fix.** Apply a bounded cache default only when the model profile has no explicit budget, then
adapt supported structured history only at the incompatible runtime boundary. Keep native handling
native and reject unsupported content.

**Proof.** Focused compatibility tests, the complete controller suite, a cold selected-model load,
and durable assistant output from the actual editor path. A reboot and exhaustive model-by-model
qualification were recorded as limits.
## From healthy endpoint to usable local coding model

An official 120B checkpoint looked too large because repository-level counting included a
second weight export that was not part of serving. Its root index provided a safer authority:
select only referenced root shards and reject ambiguity. Exact identity checks kept this
special format from weakening the broader model gate.

A successful load still was not success. Offline first inference revealed a missing parser
asset, and the actual editor revealed tool-schema types unsupported by the serving runtime.
Pinned local parser data and a model-specific standard-function compatibility boundary fixed
those failures without cloud fallback. The final evidence joined artifact integrity, memory
containment, streaming, reasoning, function calling and a real editor tool turn.


### Extending a browser game while preserving progress

A second-town expansion became a useful exercise in separating content already present from server behavior still missing. Reusing existing visual and audio assets avoided an unnecessary client rebuild. The implementation expanded only the admitted region and its travel choices, with unavailable paid routes refusing before currency changed.

Verification followed the player journey: enter the town, visit each interior, transact with a shop, reconnect with saved progress and return through the paid route. Exact original audio inputs and a running browser loop supported the music claim. Failed automated jumps were treated as limitations of the test route; adjusting input timing preserved the original map.

The release kept the saved world intact. A before-and-after comparison covered permanent character state, while deployment checks verified the running artifact. Review improved the release procedure by binding inputs to reviewed hashes before downtime. Corresponding source was carried forward from the current release so an earlier access fix was not accidentally discarded. This is a retrospective engineering account, not a deployment recipe or a general correctness guarantee.


### Map compatibility includes runtime types

A sequential game expansion found thousands of differences between original client geometry and server map data. Replacing only collision, portals, ladders, occupants and map information preserved the original presentation. Numeric equality was necessary but insufficient: the server expected a floating-point wrapper type different from the first serialization. Independent review identified that boundary; a real parser assertion verified the correction without refactoring the map loader.

The corrected release treated map data as a first-class artifact: frozen input hashes before downtime, exact copies, checks inside the running process's container, and a source recipe with input/output hashes. The earlier build launch also failed because a command was copied without its custom entrypoint; the corrected build used the same reviewed source. Neither failure was concealed by the later success.


## 2026-09-13 — Preserve original data across another town expansion

The next browser-game town required two original gameplay-data projections and a narrow portal-coordinate correction. A validated optional section selector preserved exact regeneration of earlier projections, and the corresponding source retained the cumulative recipe. Actual typed parsing checked the new maps instead of relying on numeric equality.

Private browser evidence covered all eight admitted maps, three vendors, a potion purchase, saved progress and paid return travel. The original town and station recordings matched their source bytes and produced finite nonzero looping audio. Unavailable paid routes refused before taking currency or tickets. The expansion preserved the existing character system and original geometry. Physical-speaker listening was not claimed.

The deployed artifact and corresponding source matched the prepared release, and permanent player tables were unchanged across activation. An ordinary saved public character verified the added destination and insufficient-funds refusal without a currency grant. Full travel was qualified privately on the identical artifact; public arrival in the added town was deliberately not claimed. The phone-width shell retained its desktop-play notice without overflow.


## 2026-09-13 — Extend a town without losing prior map compatibility

A further town expansion admitted nine original town and interior maps. Two maps needed gameplay-data projection from the original client; the other seven already matched. The cumulative source recipe retained the earlier projection recipes. Actual typed parsing and frozen-script checks covered admission, original cab fares, cancellation, insufficient funds and unavailable ticket routes. A mistaken coupon test assumption was corrected in the fixture after inspecting the actual original script; production coupon behavior was unchanged.

Private browser coverage entered and exited every added map, checked shops, bought one potion, reconnected with identical saved progress and returned by paid cab. Both original town and subway recordings matched their source payloads and produced looping nonzero browser audio. One initial browser session closed unexpectedly; its unfinished action was excluded, its completed evidence retained, and two subsequent sessions completed on the same artifact. The cause of that closure remains unresolved. Physical-speaker listening was not claimed. Initial public attempts disconnected before map rendering. Normal reconnect exposed audit-driver reload and packet-observer limitations, which were corrected in the test harness. Incomplete attempts are retained separately, with no production fix claimed.

The deployed artifact and corresponding source matched the reviewed release, and seven durable character tables were identical across activation. An ordinary public saved character verified the new cab destination and insufficient-funds refusal without a currency grant. Full new-town travel was qualified privately on the identical artifact; public arrival was not claimed. The phone-width shell retained its desktop-play notice without overflow.

Normal reconnect within the same browser restored rendered gameplay and the destination/refusal check. This qualifies recovery; it does not establish or fix the initial disconnect cause.


## 2026-09-13 — Preserve original rooms while fixing a browser menu boundary

The next town expansion admitted four original town, hotel and sauna maps without changing their gameplay geometry. An existing Dimensional Mirror NPC provides an explicitly labelled free shortcut between the starting town and the new destination. Original room fees and shop behavior are retained.

Browser testing exposed an original hotel menu whose selection delimiter was consumed as a color macro. A narrowly scoped separator in web-player labels restored clickable options while preserving native labels, selection IDs and fees. The derived release changed only this script; the compiled game and all other frozen inputs stayed identical. The existing Java evidence was inherited explicitly, while actual script checks were rerun.

Private browser play selected both rooms, paid their exact original fees, bought a potion, returned through the hotel and free shortcut, and rejoined with identical saved progress. The original music payload decoded and produced looping nonzero audio. An earlier private browser closure remains unexplained and is retained separately; the menu correction does not claim to fix that closure. Physical-speaker listening and automatic sauna recovery were not qualified.

The deployed artifact and corresponding source matched the reviewed release, and seven saved-character tables were unchanged. An ordinary public saved character logged in and moved in the existing town without reconnecting in this run; the phone-width shell had no overflow. Full new-town travel was qualified privately on the identical artifact; no public new-town arrival is claimed. No character funding or database reset was used.


## 2026-09-13 — Extend original ship interiors with reproducible map data

The final planned harbor expansion admitted twelve original harbor, ship-deck and room maps. Eleven already matched the original client gameplay data; one ranking room required projection of platforms, portals and NPC placements. The cumulative recipe retained earlier projections, and actual server parsing verified the numeric types and both original music assignments. Existing Mirror NPCs provide explicitly labelled free town shortcuts while preserving earlier destinations and native behavior.

Private browser travel entered and exited every added map, opened the three ship shops, bought one potion, rejoined the saved harbor with identical stats, inventory and quest state, and returned to the starting town. Both original outdoor and interior recordings matched source payloads and produced looping nonzero browser audio. One attempted rope approach could not attach from the sea floor; the original nearby rope and two jumps reached the destination, and the same route worked again after rejoin. No geometry or client change was made for that navigation attempt. Physical-speaker listening was not claimed. A test-adaptation variable error was corrected only in the test fixture before rerunning the actual script suite.

The deployed artifact and corresponding source matched the reviewed release, and seven saved-character tables were unchanged. An ordinary public saved character logged in and moved in the existing town; the phone-width shell had no overflow. Full new-town travel was qualified privately on the identical artifact; no public new-town arrival is claimed. No character funding or database reset was used.


## 2026-09-13 — Original market rooms and durable player commerce

The requested town expansion concluded with the original market entrance and all twenty-two rooms, online player stalls and direct trading. The original shop artwork now presents listings, bundle quantities, prices, visitor purchases and shop chat. Four original music groups matched their source payloads and produced finite, looping, nonzero browser audio. Every room entrance and exit, including the return to the saved town, was exercised on the private deployment.

A two-browser purchase transferred the listed potion and its price once, preserved item metadata and survived fresh logins. A separate direct exchange conserved both measured inventories and balances. Real database tests covered replay, failure of the second character save, a lost application response after a real commit, and competing buyers for the last bundle. A controlled idle restart retained inventories, balances and committed receipts; an unsold listing did not duplicate its stock. Same-cookie browser refresh reopened the owner interface, and shop chat rendered correctly.

The original interface exposed overlapping role controls, wrapped status text and a modal callback lifetime problem. Role-specific controls, measured text layout and deferred follow-up prompts corrected those defects, with focused parser and state tests. A timed-out trade invitation also exposed a test mistake: dragging after its window closed dropped an item. That loss remains separate from the successful transaction baseline; no restoration or character funding was used. Two long-running headless contexts closed unexpectedly, with cause unestablished. Subsequent fresh sessions passed, but no browser-stability fix is claimed. Physical speakers and physical transport-loss injection were not tested; the database response-loss case used an application-level fault after commit.

The public deployment retained its existing saved data and serving components. All seven character-state tables matched before and after activation. Reviewed release and corresponding-source hashes, trusted public login and movement, and the phone-width login shell passed. The full market journey and two-player commerce were qualified privately on the identical deployed game and client artifacts; no public two-player purchase is claimed. Offline merchants, auctions and additional quest systems remain outside this change.


## 2026-09-13 — Original administrator appearance and inward portraits

A requested follow-up corrected outward-facing trade and shop portraits and added a private new-administrator creation workflow. Public registration cannot request privileges, and the operator command refuses existing accounts. A fresh identity receives the highest supported administrative rank only through an authoritative account flag checked inside the existing character-creation transaction. The original administrator job, level, skills, white hat and animated overhead mark are retained. Native command execution keeps the settlement barrier, including commands that can target another player.

Qualification exposed two concrete compatibility details: equipment animation had to advance independently of character stance, and the high character level had to be read as an unsigned protocol byte. Fixed-step effect updates and two explicit unsigned reads corrected those defects. Actual private browser evidence showed the mark disappearing with the removed hat and returning when equipped, correct level display, harmless native command execution, saved rejoin, and inward portraits in both direct trade and a visited player stall. Existing accounts kept their privileges and economies. Focused server and provisioning tests passed; early compilation and test-fixture failures remain documented as superseded attempts.

The public update preserved its existing serving components and all seven saved-character tables. Public saved login and movement, release/source fingerprints and the narrow login shell passed. Full privileged gameplay was qualified privately on the identical artifacts; no public test administrator was created. The native destructive command catalogue was not individually exercised, and physical speaker listening remains untested. A generic preexisting rank-setter defect was recorded without expanding the requested change; the fixed provisioning rank is tested. Program rollback preserves used player data and provisioned identities, while any later account revocation remains a separate explicit action.


## 2026-09-13 — Administrator registration in the game page

The owner explicitly replaced the command-only creation workflow with a checkbox on the normal registration page and a separate short administrator passcode. The server verifies the protected secret before creating a new privileged identity; it is absent from client assets and corresponding source. Ordinary registrations remain ordinary, existing accounts cannot be promoted by replaying a registration, and successful administrators later use normal login. The already-qualified original administrator appearance and game behavior are retained.

Durable attempt limits bound guesses across names and addresses. A locked account-role check binds retries to their original privilege intent; the gateway received only the two column-read privileges that check needs. Incorrect or unavailable administrator configuration leaves ordinary authentication available. Real database tests covered rejection without partial state, concurrent requests, rollback, and recovery after a committed response was lost. Browser tests covered conditional fields, duplicate submission, corrected-code retry, secret clearing, refresh and narrow layouts. Actual private page registration and saved rejoin passed. Public rejection created no account, and normal saved login and movement remained intact; no public test administrator was created.

Deployment preserved the game and database while replacing the verified gateway. Preflight caught an image-reference syntax mistake and a mismatch between a changed future-setup recipe and the existing sealed lifecycle. The corrected operation used the verified local image and installed lifecycle code with bytecode generation disabled, preserving the distinction between bootstrap recipes and live operating procedures. Saved-character tables stayed identical, and the prior gateway and exact rollback records were retained. This entry explicitly supersedes the preceding command-only registration boundary in response to the owner's new request.


## 2026-09-13 — Reserved staff name across registration and character creation

The new administrator signup workflow rejected a legitimate reserved staff name even after its separate authorization passed. The name matched two blocked terms, and the native name-check and character-creation paths applied the same ordinary-player rule. The correction permits only the exact reserved name, case-insensitively, for a newly authorized administrator. Ordinary accounts and other blocked names remain rejected; ASCII length rules and uniqueness still apply.

The gateway verifies administrator intent before the exception. Native advisory checks require a matching authenticated web identity and authoritative provisioned role. The final character transaction repeats the decision with the locked account flag used by administrator initialization, preventing a stale advisory success from authorizing creation. Focused validation passed fifty-four Java cases and sixteen real database cases, including denial and duplicate-name behavior. Actual private browser signup with the formerly rejected name and a fresh normal login preserved the original administrator appearance and saved state.

Activation used the existing sealed lifecycle and retained the prior programs for rollback, changing the gateway and server while preserving client assets, credentials and database grants. Seven saved-character tables remained byte-identical across activation, and public ordinary login and movement were checked. No public test administrator was created, leaving the owner's chosen identity available. An initial disposable-database test run raced service startup; an authenticated readiness probe preceded the successful rerun. The prevention rule is to test a reserved-name exception across every creation gate and retain final transactional authorization rather than relying on a form-level check.


## 2026-09-13 — Administrator skill behavior and ticket-machine qualification

Administrator skills were visible but several browser actions were incomplete: an area attack used the generic buff route, administrator teleport was absent from the movement handler, and the healing packet omitted a suffix expected by the existing server. A further live skill-window check found duplicate display identifiers that showed unlearned despite their canonical skills being granted. The client now routes the attack and teleport correctly, emits the required healing suffix, and resolves only those two display aliases before the existing learned-skill, job, cost and cooldown checks. Original names, icons, effects and authoritative grants remain intact.

Focused compiled checks exercised the actual routing and packet-construction bodies, canonical skill reads, missing-skill denial and unchanged ordinary packet shapes. Private browser qualification covered healing depleted health and mana, teleport movement, resurrection of a regular player, buffs and authoritative monster kills. The final skill-window actions were tested on the frozen build, with delivered client hashes verified. Existing server damage-estimate warnings for administrator attacks were recorded without changing anti-cheat or damage formulas; attacks succeeded and administrator accounts are already excluded from automatic penalty points.

The ticket machine's existing reward flow already worked. The owner chose administrator-issued tickets only, so the change corrects its ticket-source instructions while preserving native loot pools and odds. A regular player picked up administrator-issued tickets, cancelled without consumption, redeemed one ticket for one item, and retained the reward and remaining ticket after reconnecting. Controlled script checks also covered missing tickets, full inventory and repeated responses. An audit browser guard stopped the first controlled death test; a dedicated resurrection observer enabled the intended test. Another browser closed after a successful reward, and a fresh login confirmed saved recovery; the closure cause was not inferred.

Activation preserved the server program, all original assets, credentials, grants and existing character data while replacing the client and ticket instructions. Program backups, sealed lifecycle checks, byte-identical saved-character exports and normal public login/movement provide the deployment evidence. No public administrator account or tickets were created for qualification. An immediate post-start readiness check ran before database authority was acquired; a later bounded readiness check verified the same running processes without another activation. The lesson is to test both hotkeys and the skill window, and verify actual recipient delivery and saved recovery rather than mistaking a visible skill or reward prompt for working behavior.


## 2026-09-13 — Reconstructing towns with a real round-trip journey

A browser game expansion connected two original towns through their tower and airship routes. The shorter schedule retained direction-specific tickets, boarding gates, original interiors and music. Unsupported onward travel was refused before charging. A narrowly scoped map-data projection corrected one shop without replacing original artwork or audio.

The engineering challenge was the journey lifecycle: old timer callbacks and delayed boarding confirmations must not act on a new departure. Captured generations, consistent lock ordering and authoritative boarding checks addressed those cases. Private browser qualification observed both natural flights, shop purchases, saved town recovery and a safe return after disconnecting in a cabin. Focused server, script and typed-data checks complemented the browser evidence.

The complete tower traversal and one reverse cabin approach were not manually qualified; original geometry and portal connectivity were checked instead. Some positioning used a private administrator fixture. Physical listening and a randomized encounter were also outside the evidence. Public saved login and delivered artifacts were verified separately, while existing player data was preserved. The retrospective lesson is to test where a journey ends and how it recovers, and to label automated navigation limits honestly.


## 2026-09-13 — Original towns, scheduled travel and readable windows

A browser game expansion added toy-themed and underwater towns, original interiors and a short round-trip train. The work retained original artwork and music, validated typed map geometry and prevented unsupported travel from charging a fare.

A shared text-rendering correction removed extra leading before the first glyph baseline, bringing inventory, shop, statistics and skill text back into alignment with the original window artwork. Focused tests also covered newline handling and cleared text. Real menu testing then exposed a formatting-token collision in a new destination label that script-only payment tests could not detect; the established option-markup convention fixed it.

The train reused authoritative boarding checks and generation-bound scheduling. Server, script and typed-data tests were complemented by native browser purchases and travel, with public delivery and saved login checked separately. Existing saved data was preserved. Full wilderness traversal, physical-speaker listening and every possible text window were not claimed. The engineering lesson is to validate the user's click and the journey's destination, not only the intermediate function call.

## 2026-09-15 — Qualifying a bounded local coding agent

A local model endpoint and valid structured call were necessary but insufficient evidence for autonomous coding. The first real task delegated a trivial edit; after delegation was removed, the next attempt claimed success without a registered write tool.

The corrected isolated profile declared its project tools explicitly, excluded delegation, pinned local inference and enforced finite resource and directory boundaries. A real recovery task then searched, read, wrote and verified the requested file. A deliberate write outside the project was declined and produced no artifact. Negative checks covered provider overrides, unsafe roots, missing profile state, session overlap and a forced low tool budget. Interactive terminal behavior and reboot persistence were left unqualified.

The lesson is simple: judge an agent by observed tool use and final state, not by endpoint health or a persuasive completion message.

## Baking the art instead of drawing it, twice

A browser game whose art had to look drawn rather than generated, delivered as
pre-baked atlases plus a retained procedural path for every image. The harness
that deleted the atlases found a fallback branch that had never executed; the
assertion on the formatted colour string found a `NaN` that no data assertion
could see. Full write-up:
[case-studies/generated-asset-abyss-diver.md](case-studies/generated-asset-abyss-diver.md).

## The browser that was already installed

The limits section of a shipped game said it had never run in a browser because
none existed. One was cached on disk, and a raw DevTools WebSocket was enough to
drive the delivered page at the address a player uses. That pass also exposed a
measurement-ordering error no headless layer could see: the probe sampled the
canvas while the title screen was still a document overlay, so a correct read came
back black. Full write-up:
[case-studies/the-browser-that-was-already-installed.md](case-studies/the-browser-that-was-already-installed.md).

## Pixel-level visual QA without eyes

Two visual defects survived an all-green suite in a locally generated browser game, and the
fix was a census test that reads pixels instead of opinions. The root causes were a canvas
measured in the wrong coordinate space under a scale transform, a greyscale mask that a
browser decodes as fully opaque, additive colour stops whose blue channel defeated their own
amber hue, and a visual test that started a run by matching a timer the idle menu already
satisfied. Full write-up:
[case-studies/pixel-level-visual-qa.md](case-studies/pixel-level-visual-qa.md).

## A wrong canvas scale that no argument check could see

A visual-polish pass on a browser game introduced a regression that every suite reported green: the renderer's scale transform was derived from the frame size that the scale itself computes, so it degenerated to exactly 1, painting a fraction of a high-resolution backing store and putting the player off-canvas on a phone. The fix is a geometric assertion - the device-space extent of frame-sized paints at desktop, high-DPR and phone sizes - in both a validating stub and a real browser, each mutation-tested against the original bug. Full write-up:
[case-studies/canvas-scale-invisible-to-validation.md](case-studies/canvas-scale-invisible-to-validation.md).

## 2026-09-20 — A second game in one turn, and the assertions that were lying

A second tailnet-only browser game arrived from an approved concept inside a single
autonomous turn. The rules carried over from the first game paid for themselves
immediately — the backing-store transform scale was already written down, so that bug
class never appeared. What did appear was new: a device-pixel-ratio change that fires no
`resize` event and left a stale backing store behind a page reporting ratio 2; a high-DPI
assertion that measured the ratio the test requested instead of the ratio the page had, so
it could not tell an emulated high-DPI page from an ordinary one; touch controls armed by a
load-time pointer query that an emulated phone answers as "fine"; and an asset pipeline
with an unstated 700-character revision-prompt budget whose only visible symptom was a 404
for a missing PNG. Each was fixed at the cause with an assertion that fails when the fix is
reverted.

Full write-up: [case-studies/a-second-game-in-one-turn.md](case-studies/a-second-game-in-one-turn.md).

## Service readiness and receipts that survive reopening

A reachable dashboard concealed unavailable dependencies. The restoration verified
real samples and local inference, while a separate recovery investigation exposed
network-lab gaps and process-owned SQLite lock semantics.
[Read the case study](case-studies/service-truth-and-durable-recovery.md).

## Request acceptance without a transfer

An upstream request reached its destination, but the downstream language policy
rejected matching original-language candidates. The useful diagnostic boundary was
between a listed source and a transfer that actually moved bytes.
[Read the case study](case-studies/request-acceptance-and-source-eligibility.md).

## A dramatic dashboard can still feel out of place

**Symptom.** A new command view had visual energy, but its first styling and motion felt
unlike the existing operator Home. The owner rejected it as inconsistent and insufficiently
compelling.

**Measurement.** The first live capture showed a generic orbit panel beside Home's light
design. Later browser checks found that one Overview action changed the address but left
the Deck visible, and that missing sensor values could appear fully current when their
response envelope was fresh.

**Decision.** Use the established Home as the design source. Keep the command view in the
same navigation and access boundary, anchor it with a local hardware image, and allow
status pulses only after a verified current health refresh. Validate individual readings
as well as response age. The first release read selected status and had no service controls.

**Verification and limit.** After a service restart, the served assets matched the
reviewed source and 16 browser checks passed. They covered navigation, late responses,
failure and retry, partial and stale data, missing sensors, direct reload, keyboard use,
dark appearance, reduced motion, and simulated phone widths without overflow or page
errors. A physical phone and long-duration availability were not tested. Whether the
result is compelling enough remains the owner's visual judgment.

**Lesson.** Visual impact earns its place when the motion explains real state and the
interface still feels like part of the product people already use.

## When health animation was mistaken for job activity

**Symptom.** A Home-native command view passed status and browser checks, yet it still
could not show the real jobs the owner had expected to watch. Connection pulses proved
fresh health observations, not work in progress.

**Correction.** Add a read-only activity stage sourced from existing local coding and
research histories. Derive progress, failure and attention from observed run state.
Label dated replay explicitly, expose selected evidence, and allow a larger full-screen
view without inventing activity or adding controls.

**Verification boundary.** No new job appeared in the two tracked feeds during the build
window. Real dated history proves the source path, while simulated transitions exercise
live-state visuals and failure handling. This does not qualify every future live
workload. The lesson is to name what an animation represents and test the user's
promised experience, not only the health of the services around it.

## A voice interface is a chain of owned stages

A private voice experience required more than a working speech model. The
browser, transcription, protected local inference, incremental synthesis and
playback each needed separate proof and a shared interruption boundary. An
injected transcription-close failure exposed skipped cancellation; the
corrected cleanup and a real browser fixture then passed. Physical acoustics
and long-duration use remain outside the evidence. See
[the case study](case-studies/local-voice-interruption.md).

## When captions slowed seeking

**Symptom.** Seeking became slow because image captions required video
conversion. Other locally available episodes lacked English captions.

**Correction.** Supply text captions where needed and verify the player's
selected English text track across the affected library, retaining the
original video files.

**Verification boundary.** A library-wide metadata audit and file manifest
established track selection and video integrity. They cannot prove that every
subtitle line is synchronized in human playback. The prevention rule is to
check caption format and the actual player decision, not only language or a
successful subtitle download.

## 2026-09-25 — Browser-view handoff without a second controller

A persistent private browser moved from manual first-view disconnection to an automatic, input-safe handoff to the newest view. A real-browser fixture found close-event ordering defects; activation restored the live browser, but a second live viewer was not attached. The result is portable *single-view control*, not simultaneous multi-view interaction. Full retrospective: [making a private browser usable from another view](BROWSER-VIEW-HANDOFF.md).


## Native voice transport needs separate ownership boundaries

Incremental audio improves delivery only when conversation completion, speaker
identity, task execution and resource cleanup remain independently controlled.
A native-channel change tested those boundaries and corrected a disconnect
cleanup race before scoped activation. [Read the retrospective](case-studies/native-channel-speech.md).

## Native ARM64 audio-studio qualification

[Separate audio-studio qualification](case-studies/native-arm-audio-studio.md) traces
the choice of a native CPU installation, a build-tool correction, and an offline
watermark-cache failure. It distinguishes tested preset and reference-conditioned synthesis, browser
playback and restart recovery from unqualified GPU support and subjective quality.

## Local project coordination

[Coordinating local agents without duplicating their work](case-studies/local-project-coordination.md) examines exact consent, cancellation and durable worker/reviewer handoff, including the failures that shaped the design.

- [Project repair without clock cutoffs](case-studies/project-repair-without-clock-cutoffs.md) — elapsed-work cancellation, retained cause and local agent correction.


## Visual fidelity requires the right source material

[Case study](case-studies/visual-fidelity-beyond-placeholder-art.md): native geometry replaced visually rejected placeholders, with explicit boundaries between interactive prototype checks and final game acceptance.

## Native editor prerequisites and honest asset acceptance

[Preparation retrospective](case-studies/native-editor-preparation.md): executable tools and genuine rendered drafts, with clear limits around animation, entitlement and playable-game acceptance.


## Exercised tools and retained ownership

The [supervised task retrospective](SUPERVISED-LOCAL-TASKS.md) follows advertised-but-unavailable tools, a real failed draft and repair, exact Stop, restart context and a corrected inert preview.


## Phone conversations without accidental task replay

[Retrospective](PHONE-CONVERSATION-APP.md): a mobile text/voice experience,
native session ownership, recovery without repeated effects, and the difference
between browser audio evidence and physical-device acceptance.


### Native build and readiness previews

The [extended encounter retrospective](case-studies/native-editor-preparation.md#follow-up-cross-the-build-import-and-rendering-boundaries-separately) follows real compilation, partial-import recovery, material compatibility, readable frame captures and verified process closure, while retaining the unfinished art and gameplay outcome.


### Licensed art studies and a failed fidelity gate

The [art follow-up](case-studies/native-editor-preparation.md#follow-up-test-the-art-against-the-visual-brief) explains why geometry validity, rendered previews and process closure did not establish the requested polish. Derived assets, preserved authoring failures and remaining art/game limits are explicit.


## Supervision from the conversation the owner used

[Retrospective](CHAT-ROUTING-RETROSPECTIVE.md): an entry mismatch and extra password
gate, exact identity and settlement receipts, semantic output checks, preserved
failed evidence and recovery without automatic replay.


## Reasoning choice and truthful state

[Visible reasoning effort](REASONING-EFFORT-RETROSPECTIVE.md) records the gap
between a UI choice and proof of the accepted setting, the value of retained
migration failures, and recovery that preserves the original request.


## Assessing difficulty after coaching

[Measured implementation help](COACHING-ROLE-RETROSPECTIVE.md) retains the evolution
from immediate recovery to a blanket teaching rule and then a bounded assessment.
Its evidence distinguishes operational limits, genuine code progress and authorship.

- [A single-city native prototype](SINGLE-CITY-NATIVE-PROTOTYPE.md): system behavior and visual fidelity as separate deliverables.

- [Reusable controllers need a transfer test](TESTED-SKILL-REUSE.md): measured paired assistance, failure-informed validation and bounded claims.


## Useful local-response failure evidence

Fixed classifications and bounded terminal fields made diagnostics useful while preserving exact ownership, cancellation and persistence boundaries. The [retrospective](LOCAL-RESPONSE-DIAGNOSTICS.md) explains qualification, retained failures, live acceptance and untested behavior.


## Local-worker completion evidence

A fresh coding pilot measured saved behavior separately from worker status and retained failures, ownership proof and preparation limits. See [the retrospective](LOCAL-WORKER-COMPLETION-DIAGNOSIS.md).


## Matched worker workflow comparison

Baseline clean completion was 2/10 versus 0/10 for the candidate; frozen-suite acceptance was 7/10 versus 6/10. The candidate did not meet the predeclared gates. The experiment provides no basis for adoption or a capability-gain claim. See [the matched comparison](MATCHED-WORKER-WORKFLOW-COMPARISON.md).


## Capped worker step-budget pilot

Eight-step jobs finished cleanly 0/3; twelve-step jobs 2/3, with 16 paired case regressions. The pilot did not demonstrate a completion gain that justified expanding the experiment. Production limits remained unchanged. See [the capped pilot](CAPPED-WORKER-STEP-BUDGET-PILOT.md).


## Supplied acceptance-check pilot

Current workflow: 0/1 clean finish; supplied checker plus directions: 1/1. A preliminary finish signal was observed in this single pair. No production workflow changed. See [the supplied-check pilot](TRUSTED-ACCEPTANCE-CHECK-PILOT.md).


## Trusted-check repeatability trial

Current workflow: 1/4 clean. Supplied checker plus directions: 3/4 ordinary clean and 3/4 checker-qualified. 0 paired case regressions. The predefined frozen-suite repeatability gate passed on this selected four-pair sample. Independent source review nevertheless found an uncovered candidate ordering violation; full-contract correctness and rollout acceptance remain unestablished. See [the repeatability record](TRUSTED-CHECK-REPEATABILITY.md).


### Independent review limit

Source inspection found an unresolved contract violation in the dependency-wave candidate: later waves follow dependency-release order rather than original input order when those orders conflict. For inputs ordered a, b, c, d, where c depends on b and d depends on a, the code trace produces a first wave of a, b and then d, c; the contract requires c, d in the second wave. This counterexample was inferred from the saved source, not executed as an additional case. Both frozen acceptance suites missed that boundary. The reported three candidate finishes are therefore qualified by the frozen suites, not proof of three fully correct implementations. The original scores and test gate are retained without rescoring. Practical correctness and rollout acceptance remain unestablished; the defect was recorded without repair, replay or test expansion.


## Focused ordering-check pair

A focused ordering-check continuation reproduced an old acceptance gap without changing the original implementation or scores. Current workflow 0/1 ordinary clean; supplied checker plus directions 1/1 final-checker-qualified. The supplied-checker candidate passed the predefined focused boundary rule. This one pair also recorded an additional clean candidate finish; it does not establish a general gain. See [the focused record](ORDERING-CHECK-PAIR.md).


## Snapshot-auditor repository pair

A bounded library task behind a supplied read-only driver compared current workflow with trusted checks. Current workflow 1/1 ordinary clean; candidate 0/1 final-checker-qualified. The supplied-checker candidate did not meet the predefined focused task rule. A comparative finishing benefit was not established. The candidate regressed on 27 selected cases; this bundle is not promoted. The artifact checks snapshot consistency, not live authenticity. See [the auditor pair record](SNAPSHOT-AUDITOR-PAIR.md).


## Guarded small-edit comparison

The candidate met the frozen focused repair rule. Both arms finished correctly; no comparative completion gain was observed. Among these two correct finishes, reported generated output fell from 3455 to 1330 tokens (61.5%). No rollout or automatic further trial. See [the guarded small-edit pair](GUARDED-SMALL-EDIT-PAIR.md).


## Rejected acceleration candidate

The acceleration candidate was rejected after its first measured task ended without a tool call or required artifact. The retained serving artifact and original operating policy were recovered and verified. No completed-task speed gain was established. See [the retrospective](REJECTED-NATIVE-ACCELERATION.md).


## Rejected native sampling recommendation

Publisher guidance was tested against exact output, strict JSON and file repair. The candidate failed the frozen retention gates; no upgrade was claimed. See [the comparison record](REJECTED-NATIVE-SAMPLING.md).


## Rejected thinking-default adoption

An encouraging small sample did not qualify an everyday upgrade. The retrospective separates failed acceptance, incomplete capture and safe reversal. See [the record](REJECTED-THINKING-DEFAULT.md).


## Memory publication-boundary trial

A retrospective on separating memory correctness, model acceptance and recovery safety. See [the trial record](MEMORY-PUBLICATION-BOUNDARY-TRIAL.md).


## Silent failures after a reboot

A retrospective on failures a health check could not see, and a repair that needed two fixes. See [the record](SILENT-FAILURES-AFTER-A-REBOOT.md).


## Independent language admission

[Language admission as two requirements](case-studies/LANGUAGE-ADMISSION.md) examines unsafe import ordering, privileged routing bypasses, durable uncertain outcomes and bounded verification.


## Existing-content caption repair

[Caption repair while preserving media](case-studies/CAPTION-REPAIR.md) covers scoped source recovery, retained failures, interval-aware verification and player-visible acceptance.


- [Mixed-quant runtime qualification](case-studies/mixed-quant-runtime-qualification.md): package, numerical, execution and recovery evidence kept separate; deployment not yet qualified.


- [Practical coding model comparison](case-studies/practical-model-qualification.md): fixed independent jobs, measured cache capacity, retained infrastructure failures and exact recovery.


- [Local video workflow qualification](case-studies/local-video-workflow-qualification.md): native graph proof, measured memory, fully decoded outputs and owned release.

- [Generated game repair](case-studies/generated-game-repair.md): dependency wiring, unchanged behavior assertions, bounded local correction and real playable output.


- [Limited-memory local model trial](case-studies/limited-memory-model-trial.md): preserved guards, effective residency, actual output and exact recovery.


- [Persistent private model access](case-studies/persistent-private-model-access.md): native chat, ownership boundaries, truthful receipts and tested recovery.


- [Local specialist-team qualification](case-studies/local-specialist-team-qualification.md): actual handoffs, background shell contracts, durable groups and private Desktop recovery.


- [Specialist-team model capacity](case-studies/local-team-model-capacity.md): real capacity, asynchronous handoffs, warm residency, protection failures and truthful review waiver.


- [Concurrent specialists and remote clients](case-studies/concurrent-specialists-remote-clients.md): corrected serving location, measured concurrency, retirement and remote display boundaries.


- [Native anime workflow qualification](case-studies/native-anime-workflow-qualification.md): matching model components, protected compatibility activation and real artifact proof.


- [Shared runtime ownership qualification](case-studies/shared-runtime-ownership-qualification.md): preserving conversation state, native cancellation and truthful memory evidence across a runtime migration.


- [Reviewer empty tool boundary](case-studies/reviewer-empty-tool-boundary.md): tracing literal tool output through sanitization and qualifying a scoped role-guidance mitigation.


- [Playable previews and generation defaults](case-studies/playable-preview-generation-defaults.md): real pixel verification, durable static receipts and measured specialist request parameters.

- [Creator-owned motion repair and actual support qualification](case-studies/creator-owned-motion-qualification.md): preserve implementation ownership, reject false contact and separate complete capture coverage from individual PASS labels.

- [Guarded recovery and native telemetry qualification](case-studies/guarded-recovery-native-telemetry.md): separate backend readiness from panel selectors, preserve guard authority and record browser failures honestly.

## 2026-10-12 — Capability-aware research completion

A researcher-only workflow correction preserves permissions and local model settings while distinguishing available search from unavailable extraction, limiting retries, and requiring cited normal-text results. Preserved activation failures and the separate unmodified finalization edge remain explicit. [Evidence and limits](case-studies/research-capability-completion.md).


- [Bounded desktop connection recovery](case-studies/desktop-connection-recovery.md): serialized ownership checks and measured recovery without restarting the app.


- [Removing an explicit coding-turn cap](case-studies/coding-turn-cap-removal.md): supported unlimited configuration, shared-budget proof and interruption controls.


## 2026-10-12 — Backup-filesystem warning and connection recovery

A narrow warning classifier plus independent TCP-listener corroboration repairs the existing recovery path without dropping ownership checks. Unknown or conflicting inspection results still fail closed. Independent review corrected a native dual-stack parser omission before activation. [Engineering record](case-studies/backup-warning-reconnection.md).


- [Durable predecessors for consecutive local edits](case-studies/durable-local-edits.md): enforce per-write recoverability and verify the actual application path.


- [Creative model qualification and recovery boundaries](case-studies/creative-model-qualification.md): preserve failed loading evidence, test real recovery authority and avoid unsupported performance claims.


- [Evidence-based software inspection](case-studies/local-software-inspection.md): add a specialist analysis workflow and verify actual agent invocation without changing the reasoning model.


- [What a local model trial actually proved](case-studies/fp4-trial-boundaries.md): separate useful coding results, stream settlement, resource-policy phases and assisted workflow acceptance.

- [Native workload memory attribution](case-studies/native-workload-memory-attribution.md): correct a zero reading through owned process identity, preserving allocation totals and the inference process.

- [Local image companion and memory qualification](case-studies/local-vision-companion.md): separate image work, preserve failed experiments, and terminate resource breaches before optional diagnostics.


- [A scene that rendered was still not ready](case-studies/rendered-scene-verification.md): combine real pixels, bounded motion evidence and fallible image critique without erasing failed attempts.

- [More correct details did not justify a model switch](case-studies/vision-candidate-without-promotion.md): retain material errors alongside selected improvements.

- [Fitting in memory did not make the model a better reviewer](case-studies/vision-reserve-qualification.md): distinguish a successful resource experiment from model usefulness.

- [A smaller model still had to earn the switch](case-studies/small-vision-candidate-gate.md): use a fixed decision gate and preserve negative evidence.

- [Visual review at publication](case-studies/automatic-publish-visual-review.md): make evidence and repair limits part of the ordinary workflow.

## Observed behavior before handoff

[This retrospective](case-studies/deterministic-browser-handoff.md) explains why a working interface and good visual design require different evidence.

- [Bounded patch proposals](case-studies/bounded-patch-proposals.md): narrow generation, independent checks and the distinction between a working mechanism and a measured speed upgrade.

- [Whole-task non-thinking](case-studies/whole-task-nonthinking.md): complete-task timing and a below-target result that was not promoted.

- [Batched edit verification](case-studies/batched-edit-verification.md): reviewed mutation safeguards and truthful reporting when the efficiency goal is missed.

- [Reusable 3D foundation](case-studies/local-3d-starter.md): real loading-boundary qualification, an unclosed request gate and an unevaluated speed target.


- [Bounded expert-model trial](case-studies/bounded-expert-model-trial.md): preparation, verified recovery and an unqualified loading trial without a performance claim.

- [Media completion evidence](MEDIA-COMPLETION-EVIDENCE.md): distinguish headers, body integrity, installed outcome and selected tracks without erasing uncertainty.


## When silence looked like the wrong language

A bounded sampling correction preserved strict language checks and historical evidence meaning. A partially observed activation was reconciled without replay, and candidate tests were kept separate from natural execution and delivery claims. [Read the case](QUIET-SPEECH-EVIDENCE.md).


- [Session-accounting prevention](SESSION-ACCOUNTING-RETROSPECTIVE.md): a stale cleanup plan led to a smaller repair, explicit recovery authority and separate allocation and delivery evidence.


- [Short asset replacement](SHORT-ASSET-REPLACEMENT.md): physical fulfillment, retained original bytes and supported transfer with distinct source, installed and delivery evidence.


- [Initial automatic supervision](AUTOMATIC-SUPERVISION-RETROSPECTIVE.md): parser context, bounded recovery authority, real sandbox integration and truthful quiet delivery.

- [Simplifying missing-download recovery](SIMPLIFYING-MEDIA-RECOVERY.md) — bounded native retries and explicit incomplete work.

- [A simpler quality choice](SIMPLIFIED-MEDIA-QUALITY.md): reducing product decisions while preserving policy and ownership checks.

- [Showing the part that is available](PARTIAL-EPISODE-AVAILABILITY.md): preserving useful verified evidence without overstating completion.


- [Strict seek recovery](STRICT-SEEK-RECOVERY.md): controlled decoder experiments, narrow retry eligibility and separate acquisition/import evidence.


- [Native image restoration and bounded qualification](case-studies/native-vision-restoration.md): known-runtime restoration, daemon representation, immutable failure evidence and caption-first routing boundaries.


- [Caption-first live listing alerts](case-studies/live-listing-events.md) — owner scope corrections, event durability, edited-photo invalidation and provider acceptance with phone and natural-arrival limits.


- [Protecting a working assistant while adding a secondary](case-studies/co-resident-secondary.md) — separate ownership, context/output budgets, immutable readiness and bounded availability evidence.


- [Hosted coding model with local application delivery](case-studies/hosted-model-local-application-workspace.md): scoped tools, protected credentials, hybrid-client compatibility and actual browser verification.


## Simple controls, durable intent

The user wanted to select products and start a monitor. Repeated setup panels, stale failure messages and separate browser-control gates made that basic intent difficult to express. Simplifying the visible controls required more than hiding settings: choices, Start, Stop and action receipts needed one durable authority. Temporary browser loss could then preserve an explicit Start, while a later Stop could invalidate delayed work without relying on a still-open page. An old request acknowledgement could not create a fresh run.

Purchasing introduced a separate boundary. A selected saved payment instrument, a submitted order and a paid receipt are different observations. Native fixtures checked exact item identity, quantity, currency, totals and submission-bound order identity. A pending bank step remained pending, and an uncertain submission was preserved rather than retried. A fresh explicit run could buy an item again without weakening protection against repeating an uncertain charge.

The paid challenge-service adapter applied the same distinction: a recorded task is not a solved challenge, and a solver answer is not merchant acceptance. Durable intent before submission and known-task polling preserved uncertain acknowledgements without creating another paid request. Only a bounded recognized challenge surface was eligible; credentials and payment verification stayed outside that path.

Verification also exposed the deployment boundary. A built artifact initially lacked a runtime dependency at its installed launch location. A service restart then left an existing dependent ingress stopped. Explicit runtime and dependency checks corrected those activation failures. Browser tests caught an empty initial selector, an error that survived successful reconnection and historical rows presented as current results. Each failure remained part of the evidence rather than being removed from the acceptance criteria.

The retrospective lesson is that fewer controls require clearer state ownership, not optimistic status text. A native fixture proves the tested interaction; a reachable deployed page proves delivery. Neither establishes an authenticated merchant purchase or acceptance of an unseen real challenge.


## Observation, challenge and recovery boundaries

Opening an automation viewer had acquired input ownership and paused the work the owner wanted to watch. Observation now selects an existing item-page image without focus, navigation or changes to durable run authority. Frames carry item identity, so delayed images from the previous choice are rejected. Real pointer and keyboard input still uses exclusive ownership. An unopened item reports that condition instead of showing another item's image. A current-browser choice keeps sign-in reachable even after selecting an item preview. An obsolete visitor entry route was also retired while management entry stayed protected.

The actual challenge differed from the original slider adapter. Inspection identified an enterprise token widget with one matching callback and connected container. The repair binds each answer to the current widget, document and run, uses it once, and requires a fresh merchant product read before reporting acceptance. An internal SDK object had initially been mistaken for a documented provider parameter; that assumption was corrected without exporting private SDK state. A provider result or disappearing overlay alone is not acceptance.

A later network restriction exposed a separate boundary. Repeated verified exit changes did not establish usable merchant access. Headful copies of the same profile, on the same exit, differed only by a targeted verification-cookie reset: the unchanged copy stayed blocked, while the reset copy received a solvable challenge. The recovery path now backs up the cold cookie store, removes only that demonstrated stale proof after a verified exit change, and checks that other cookie rows, profile files and financial history remain exact. It does not wipe authentication or restore an old database.

Live operation then exposed callback-driven navigation destroying the JavaScript evaluation context. The answer had already been consumed, so replaying it would have been unsafe. The correction keeps the operation active through a guarded merchant check and handles only the measured navigation errors. An expired consumed answer whose challenge context was replaced was retained with its original unknown history, rather than being relabelled successful. Durable task identity prevents uncertain acknowledgements from creating duplicate paid submissions. One real challenge was accepted after the recovery repair, but subsequent answers were still rejected often enough that unattended reliability could not be claimed.

Speed required a different correction from shorter sleeps. The old stock check returned unavailable before a delayed purchase control appeared. The account check likewise looked for the real account header once, then waited on unrelated selectors and missed the header when it arrived. Native reproductions showed both false results. Event-based stock readiness and repeated positive account detection now distinguish loading from unavailability while retaining the requested fast interval between completed checks. Unrelated recommendation text and wishlist controls no longer determine the selected item's stock result.

Verification caught its own mistakes as well: a viewer test forgot to reopen the panel after reload, and an activation helper counted a trailing newline twice while checking an otherwise matching routing policy. The checks were corrected without repeating the host mutation or weakening the original assertions. The completion boundary remains successful merchant work and durable state preservation, rather than a green build, an active tunnel or a fast retry loop.


A further challenge fallback keeps picture selection inside the existing browser connection. Only a tightly cropped verification image reaches the recognition service; returned points are mapped to validated tile centers rather than forwarded as arbitrary clicks. Changed documents, instructions, images, run authority or input ownership reject the answer. Replacement pictures require another bounded round. Partial image rounds are recorded separately from merchant acceptance, and unknown acknowledgements still block duplicate submissions. Nine- and sixteen-tile native fixtures, stale-answer and Stop cases, and a real bounded capture passed; the deployed image method still needs sustained merchant acceptance evidence.


A live picture-selection attempt exposed an expired outer checkbox covering an inner tile. The inner grid remained visible in its own document, so local hit testing had missed the obstruction. The corrected path checks every iframe ancestor before capture and input, reopens an expired checkbox, and rejects a stale answer before acting. A partial selection never proceeds to submission after a native input timeout. An expired consumed picture answer may be retired only after a different current challenge and image are observed; its original uncertain outcome is retained. Unknown provider submission remains blocked. The relevant native obstruction and expiry regressions passed, along with the existing delivered-artifact suites. Three real image rounds had progressed, but final merchant acceptance and sustained shopping remained unqualified.


The follow-up also distinguishes an interrupted tile-selection phase from uncertain final verification. If the challenge changes before Verify can be dispatched, the bot records a bounded partial result and retries; it does not wait on an unknown final submission. A native late-overlay fixture reproduces that boundary. The original Stop-during-read assertion caught a missing authority check during development; the correction rechecks authority after the browser read and retains the same negative assertion. A later live unknown lacked a saved error detail, so its exact cause remains unproven and its original history is preserved.


A small bounded local diagnostic record separated tile input, final verification and replacement images without recording pictures or account data. Live evidence showed larger grids reaching verification, followed by an interruption after the first click in a smaller dynamic grid. A controlled regression reproduced rejection when unchanged tiles moved after native input. The correction keeps strict initial capture geometry, then follows the same document, target and unchanged tile identities through controlled reflow, rechecking actual hit targets. Loading is permitted only for replacement images already clicked; an unrelated changed image still invalidates the answer. Delayed replacement and reflow fixtures pass. Successful merchant endurance is still an open requirement.

The owner also encountered a misleading failure page during a cold worker update. Its item-unavailable wording looked like a stock result, and a stronger anchor-colour rule made the retry label match its background. The deployed assets now explain a temporary bot connection outage, show a readable reconnect action and probe readiness without changing monitoring intent. Only one read is in flight; delayed responses after navigation and expired authentication cannot reopen an old page. Tests used the actual gateway fallback markup and deployed public assets with a client-only outage fixture, including phone layout, duplicates, stale navigation and unauthorized responses. The asset repair did not require a service restart. No stock availability is inferred from connection readiness.


A later owner correction changed the desired check cadence to a bounded random pause with finer precision. The old setting label concealed a wider interval and coarser sampling. A real timed wait, boundary tests and immediate Stop cancellation qualified the revised behavior; activation retained the owner's stopped request.

The next owner screenshot exposed a more consequential authentication error. A generic account-menu label had been accepted as proof of sign-in, while temporary authentication cookies disappeared when the persistent browser directory reopened. The earlier signed-in claim was withdrawn. Native browser controls reproduced both failures. A narrowly scoped, permission-checked first-party session snapshot now carries temporary sign-in state across routine browser relaunches. Explicit merchant logout invalidates it, newer account state takes precedence, and restored state opens no previous checkout or payment tabs. Secret values stay inside the local service boundary.

A separate Start regression reproduced a cached anonymous product challenge taking precedence over a successfully signed-in account tab. A fresh request now verifies the signed-in session before retiring only its previous bot product views and owned landing page. Account and financial tabs, drafts with final-order controls, active human input and submitted orders are protected. The same browser context then loads a fresh product view with the authenticated cookies. The native test reaches a stock result without sending an order. Private owner sign-in and live merchant endurance remain required acceptance steps; synthetic tests do not establish a real purchase.


Repeated verification rounds could keep an unattended task waiting indefinitely. A durable pause now prevents another automatic attempt after an unconfirmed answer.


## Verification across several image rounds

A controller intended to prevent uncertain external actions also froze acknowledged intermediate steps. A successful image selection can produce replacement pictures rather than final verification. Treating every nonfinal result as failure made that valid progression impossible. The repair distinguished acknowledged rounds, temporary capture unavailability, definitive rejection and uncertain dispatch. An exact answer rejected before any answer input could be retired with an immutable application preimage and a fresh capture identity; a lost acknowledgement remained fenced.

Live inspection found a second problem that isolated fixtures had missed: challenge content was taller than its embedding frames. A height-only adjustment stayed inside recognized challenge frames and preserved every ancestor hit test. Original picture data and replacement tiles then formed a bounded grid payload, with provider indexes mapped to locally captured tile identities. No-match replies were explicit. Selected pictures could remain in a fading state longer than a fixed timer, and a Verify response could leave the previous grid visible while its replacement loaded. The implementation waited for those transitions without reusing an old answer. A fresh-read timeout fixture also exposed an exception type imported in the wrong scope; its original negative assertion passed after the import was corrected.

Repeated fresh-profile trials eventually produced a temporary no-image restriction. That state did not justify another paid recognition request. Recognition of the specific trusted notice handed it to the existing bounded connection-recovery protocol, preserving run, input and paid-task authority. A live recovery verified a distinct healthy connection while retaining stopped intent and protected state. Bounded paid solve checkpoints subsequently established selected-product acceptance, including an unused-answer recovery followed by a successful fresh read. An additional continuity probe still produced another challenge. The record therefore separates delivered integration fixes from any claim of lasting merchant access or successful purchasing.

Verification itself needed repair: a fixture could import historical application code from its mounted test tree. The final bundle contained tests only, and source fingerprints confirmed the actual delivered artifact. Failed fixture and live attempts were retained. Cold backups, compatible rollback boundaries and unknown receipts remained part of the evidence; a green build alone was never treated as completion.


A later original-picture task still received a confirmed unsolvable response. The repair therefore added a bounded human-worker retry only for that known failure, preserving the exact previous receipt and persisting the new intent before submission. Lost acknowledgements and unrelated provider errors remained blocked. A same-browser solve then passed an initial settled observation and one fresh read before the merchant requested another challenge. A separate partial-selection visibility failure remained under investigation; neither observation justified a lasting-access claim.


Two further failures emerged under longer testing. A guarded selection could stop before submission while its selected pictures prevented another capture. The repair retained the exact owned partial state and permitted one native fresh-round request only after the same authority, document, images, selection set and visibility checks passed. Another race occurred after the verification button had already acknowledged input: the widget disappeared while its observer inspected a frame. The observer now distinguishes that specific teardown from unrelated errors and confirms acceptance through fresh merchant reads, without submitting again. Earlier unknown applications remain unknown. The delivered follow-up accepted 3 complete challenges in one browser; later verification and long-running shopping remain separate qualifications.


## 2026-11-19 — Challenge-only authority and pending evidence

A game verification integration separated permission to answer a challenge from permission to run the game helper. The native form handler bound each answer to its original image, document and preference revision. Manual input invalidated that authority before reaching the browser. Durable provider receipts retained task intent and unknown acknowledgements so interruptions could not silently rebill or replay an answer.

Browser tests covered a disabled Claim control, stale images, manual takeover, duplicate input and unchanged helper Stop. Real viewer testing caught a signed capability-message length that the new activity detector initially rejected; a bounded parser correction restored the connection. Phone layouts, stale preference responses, retry and refresh recovery passed. A real provider read a synthetic code correctly. No live game challenge was available after maintenance, so game acceptance remained unproven and the helper was left stopped.

Continued merchant verification testing also overturned a premature stopping point: three successful challenges did not establish consistency. An expiry-priority repair passed native regression checks, but a longer trial still stalled at a different expired-widget state. The record keeps that investigation open and does not infer a connection-reputation cause from repeated challenges alone.


## Verification tied to a human task and a game request

Longer merchant verification trials exposed repeated recognition rejections despite successful native clicks. A bounded comparison using ordinary human answers completed two challenges. The deployed integration consequently gained explicit human task continuity, while a longer test remained open. That comparison did not establish a connection-reputation cause or lasting merchant access.

Only the latest known applied answer from the same current question can identify a continuation. Fresh questions, stale or unknown outcomes and explicit retries cannot inherit it. Tests exercised the real browser capture and provider serializer together. Rollback retains a compatible receipt reader rather than restoring old paid-task history.

Two capture faults were also reproduced: a stale expiry marker could override a valid grid, and a large source picture could exceed the response budget. Native regression cases preserve the valid grid and retain the original picture whenever it fits, with bounded encoding only when necessary.

The game integration was checked against its own form contract: exactly five characters, a matching submission response, and the refreshed empty form after a rejected answer. An interruption test caught a final authority window before Claim; immediate command guards closed it. Hidden duplicate prompts, persistent rejection limits and restart behavior were tested. A synthetic provider response proved the wiring, while natural game acceptance remained unproven.


## A challenge that never rendered

A longer verification trial completed five full challenges across eighty-five image rounds, then held on an empty challenge container. The next view had no response field or recognition image even after a bounded wait. Sending another paid task would not have addressed that loading failure. Reopening a copy of the closed session restored the ordinary widget, but the cause of the original rendering failure remained unknown.

The repair permits a bounded read-only product refresh only after positive acceptance for that same product. The current owner context must match, the new challenge must remain empty, and pending input or another form prevents recovery. Permission is consumed before navigation, so a lost acknowledgement or ignored refresh cannot silently repeat the action. A cleared page still requires fresh merchant proof.

Native reproduction failed on the earlier version and passed on the repair. Negative cases covered stopped controls, manual takeover, pending answers, changed pages, duplicate roots and input in another form. A delayed local response also exposed a caller deadline that was shorter than the bounded recovery path; the capture wait was aligned without changing ordinary polling. The newer deployed live trial remained open at this checkpoint.


## Retiring an owned expired question

A later deployed trial completed no full challenge across twenty-five image rounds. Expiry arrived immediately after an acknowledged tile click. The grid remained loaded but covered, and the normal checkbox reopening did not restore a usable view. The trial closed with every paid outcome known. This refined the earlier loading diagnosis rather than proving a new recognition or connection-reputation cause.

The repair preserves the working native reopening path and retains context for the expired partial round. Only an ignored opening with explicit expiry, matching owner and widget context, no pending answer or foreign selection, and the exact selected product can authorize a bounded read-only refresh. A consumed marker survives uncertain navigation, preventing a repeated refresh or checkbox toggle. Fresh merchant proof remains separate from paid-solver acceptance.

The final check also rereads widget binding and product identity after awaited observations. A synthetic replacement of the response element now prevents navigation. A caller timing adjustment was narrowed to the intended client after a scope check found that the first shared expression also extended another client's wait. Legacy limits and ordinary polling were preserved.


## Carrying recovery across a loading document

The next deployed trial completed three paid image challenges across fifty-eight rounds, then stopped at an empty verification placeholder after an acknowledged recovery navigation. All paid outcomes were known. The first recovery worked, but the following loading document lacked the context needed for a further bounded retry. Why the remote widget failed to render remained unproved.

The repair grants a short-lived loading permission only when an acknowledged successful read of the same selected product produces a different document under the same owner. A stable empty known loader can use the existing shared refresh allowance; ignored, uncertain and same-document reads grant no permission. Paid capture or positive merchant proof retires it. The change preserves existing input, Stop, manual control and unknown-payment fences.


## Expiry after acknowledged verification

The next trial ended without a complete solve after six paid rounds. An acknowledged native verification had produced a fresh loaded question, but explicit expiry covered it. The result classifier only recognized an uncovered next grid, so it returned a terminal negative rather than continuing recovery. Every paid outcome was reconciled; the loading handoff was not naturally exercised by this trial.

The repair retires only a fresh, fully loaded and unselected question following an acknowledged verification. Owner, product, parent widget, frame and document must still match, and the content must have changed. Existing one-use opening and bounded read-only recovery handle that retired context. Old selections are never transferred to new images, uncertain acknowledgement grants no recovery authority, and merchant proof remains the sole acceptance criterion.


## Independent game controls and observed phase actions

A game companion gained three independent chapter choices: manual control, consistently short chapters, and a conditional balance forecast toward a later unlock. The forecast uses current offers and supplies; it does not guarantee the future unlock. Chapter decisions stay separate from hunting and reward verification. A second preference ignites an owned consumable once when a specific end phase is observed. Already-active fuel is treated as handled, manual extinguishing is respected, and no supplies are purchased.

Both actions bind the current owner and game state to an existing game control. Durable intent precedes a side effect; a lost acknowledgement is preserved across restarts and never automatically replayed. The phase record requires a positively observed departure before another episode can arm. Missing a whole episode while offline remains an explicit limit.

A reported tiny game view exposed a verification gap: checking visible controls and overflow did not establish usable remote-canvas size. Measuring the genuine remote canvas inside its parent embedding led to a width-based game area, compact settings and a content-sized parent. Details and errors no longer squeeze the game.

A separate verification integration continued to solve individual paid challenges but did not retain access across repeated navigation. Two closed trials achieved two and one complete solves respectively before uncertain provider submissions. An operator review resolved only the earlier uncertainty. Later read-only probes observed intermittent name-lookup failure, but the old transport cause was not retained and remains unproved. A bounded retry applies only to failures proved to occur before upload; all ambiguous transport failures still block resubmission.


## Stopping a repeated recognition failure safely

A longer verification trial completed provider requests without transport exceptions, yet no full challenge was accepted across forty-six native result rounds. Explicit retry notices and expired, covered challenges showed that transport health and successful tile input were insufficient evidence of solving reliability. The unchanged paid loop was stopped for reassessment.

Interruption occurred only after a frozen journal proved a positive provider task identity and no answer consumption. The remaining task was polled by its known identity and retired unused, with exact preimages retained. Cleanup exposed two separate operational mistakes: a job-control wrapper mirrored the stopped child, and a draft terminal receipt retained its consumable answer. The original wrapper was verified before resuming it; the strict receipt reader caught the invalid terminal shape, and the preserved draft was corrected and revalidated. No uncertain answer was replayed.

A bounded human-only comparison tested a documented previous-task link across acknowledged next questions under the same owner and widget document. Expiry, reload, explicit rejection, interrupted selection, discarded answers, stale results and unknown effects prevented that link. It completed one full solve across eighteen rounds, then closed at its two-rejection limit. A settled product read and one fresh read succeeded; a later read required another challenge. The narrow continuation was then integrated after artifact qualification. It retains task context across acknowledged questions under the same widget document, declines continuation after explicit rejection and resets its group after expiry or reload. Existing one-use and uncertain-effect barriers remain. A causal improvement and consistent access are not established by the comparison alone.

The activated adapter passed browser and actual native-capture-to-provider serialization checks, followed by deployed fingerprint verification. A longer installed-policy trial is running and has completed its first full solve. Separately, a requested manual comparison was initially unusable because the owner browser was closed. Existing Open controls made it visible; actual first pixels and the passive phone view were verified while shopping stayed stopped. No viewing-policy or site-security change was needed.


## Six accepted challenges with a separate continuity failure

A qualified continuation change was activated and tested without a provider-payload override. It completed six accepted verification challenges across eighty-three image rounds in one finite session. The change preserves a documented previous-task hint after an acknowledged next question within the same widget document; explicit rejection, expiry, reload, discarded input and unknown outcomes still break the link. No old answer was replayed.

Acceptance did not establish lasting access. Every solve cleared the signed-in product page and one fresh product read, while a second fresh read requested verification again. The trial therefore passed its repeated-acceptance target and failed its continuity checks. The evidence does not establish a network-reputation cause or guarantee general reliability.

A separate usability correction exposed an observation error: real remote-browser pixels were available, but the visible session was on a home page while the diagnostic challenge existed in a profile copy. A manual-comparison request was withdrawn until normal native navigation placed an actual product verification checkbox in the visible browser. Control was released afterward and shopping stayed stopped. Session identity and challenge visibility must be proved separately from display transport.


## Modular settings follow the current game location

A fixed location panel kept showing chapter controls after travel. A bounded read of the signed-in game now resolves the current location through a registry, while each supported location owns its own lazily loaded panel and control lifecycle. The initial module retains the existing chapter and end-phase consumable settings. Adding another module does not require changing those rules or the shared dispatcher. Locations without implemented automation show their own name and a clear no-settings message.

Unknown or failed observations hide the former controls. Response ordering, monotonic preference revisions and activation boundaries prevent delayed reads or saves from reopening a traveled-from panel. Inactive modules stop receiving updates, while the global hunting and reward switches remain separate. A second fixture-only module qualifies the extension path without inventing new live game actions.

Activation followed explicit owner approval, a verified hunting stop and a matched current-state backup. Loaded source, served assets, identity, preferences and paid history were checked after restart; hunting was left stopped. A metadata mismatch in the first backup attempt was caught before Stop and corrected using an ownership-preserving copy. The live verifier also needed to wait for lazy controls to exist before checking readiness; the production readiness requirement was retained.

## Ordinary refresh reproduces the verification recurrence

The earlier six-solve test established repeated CAPTCHA acceptance but re-challenged on later product reads. A bounded follow-up accepted another challenge across eight image rounds and still re-challenged after changing direct navigation to reload. More decisively, an owner-authorized test used ordinary refresh commands in the original visible browser with its current profile and normal caching. The first refresh stayed clear; the second, twelve seconds later, showed verification again.

Copying the session, request interception and disabled caching are therefore not necessary causes of the recurrence. Those diagnostic differences remain real, but the earlier cache hypothesis cannot explain the native result by itself. Refresh timing and burst behavior are hypotheses; the exact merchant-side cause and lasting access remain unresolved. No new paid answer was submitted in the native comparison, and shopping stayed stopped.


## Correct recognition can still fail at capture and application

A game reward verifier initially sent a neighboring resource bar because a viewport screenshot captured the wrong rendered region. The first diagnosis blamed short recognition results before checking the uploaded image. The corrected path extracts only the already-loaded first-party image pixels and binds application to those same pixels, without requesting a new challenge.

Recognition then returned the correct five-character answer repeatedly, but the bot still discarded it. A bounded read-only probe found stable image pixels and controls, while the original text matcher found no submit button. Hidden labels for alternate button states were included in that matcher. Application now checks the exact visible button and its visible label; document, identity, image, manual-input and one-use checks remain.

A subsequent native input was followed by the game clearing its reward flag. Confirmation was interrupted, and a retained inactive message also blocked clear-state recovery. The observer now distinguishes active messages from retained inactive markup. Two later positive observations closed the uncertain record while preserving its original unknown acknowledgement. Cleared game state is not rewritten into a fully matched acceptance receipt.

Automatic retries now have durable limits for provider failures and discarded answers. Unknown submissions and uncertain input are never replayed. After the owner requested immediate hunting resumption, a DOM-change observer was added to the existing pause watcher. Verification clearance resumes an active loop promptly; an explicit Stop disconnects recovery and remains stopped.

The investigation also corrected a scope mistake: a candidate for a different bot had been staged under an incorrect assumption. It was never activated and was marked withdrawn when the owner identified the actual target. Verify both the target application and outgoing evidence before making a provider diagnosis.


## A valid automatic action blocked by stale data and its own controls

A location-specific consumable was configured to ignite at a story phase, but automation waited for its game control. The owner ignited it manually. The visible indicator and stock then disagreed with the bot's observation: the observer had selected a stale quest copy ahead of the live environment state used by the game HUD. The repair consistently reads live phase and consumable state, and refuses invalid live data rather than silently reverting to an older valid copy.

Readiness diagnostics exposed a second independent blocker. The bot's own status panel covered the native action. The revised hit-test walks the visible element stack, excluding only the single identified owned helper with its expected controls. The first remaining element must still be the intended game control. A foreign dialog underneath the helper continues to block, and duplicate helper identities fail closed. The panel is neither moved nor hidden.

The owner-handled episode was preserved as fulfilled, including the rule that a later manual switch-off is respected. No consumable was toggled for verification, and no new phase or hunt was forced. Native game-handler dispatch, durable intent and uncertain-outcome safeguards remain. A small observer parameter lets the consumable use its correct source without changing the default chapter-choice behavior.


## Equipment setup once per phase, with manual changes preserved

An owner requested two consumable slots for a story phase, then specified that setup should happen once rather than continuously enforce the choices. A similar item name was corrected before implementation. The new location-owned controls use exact-name resolution against native owned inventory, with an explicit negative test for the similar alternative. Missing stock waits without purchases, crafting or substitution.

The controller records completion independently for each slot. An already-correct item is handled without another request; a fulfilled slot stays handled if the owner later changes it. This also protects a manual change while the other slot waits for stock. Document reload and preference toggles do not create a new episode. A positively observed departure from the phase permits the next setup.

Arming uses the game's first-party inventory and equipment libraries. Intent is durable before input, responses are bound to only the requested components, and native state confirms the result. Unknown input is not replayed. The feature has its own preference and does not restore earlier gear outside the requested phase. Existing unrelated automation and retired experimental controls remain separate.

A live setup left an already-correct slot untouched and acknowledged one requested change. Both slot records persisted as fulfilled without repeat input. Current identity, prior preferences and histories were preserved during activation, and the pre-maintenance hunting intent was restored through its normal control.


## Two phase-specific setups through one equipment controller

A story automation previously set equipment only for its final phase. The owner requested a different cheese and charm during normal writing. The existing exact owned-inventory controller now chooses targets by positively observed phase, retaining independent durable completion for each equipment slot. Both phase setups share the existing equipment preference; chapter selection and other automation remain independent.

Phase changes permit a new setup, while document reloads and preference toggles preserve handled slots. Manual changes after setup remain respected. Existing correct equipment is recorded without rearming, and missing stock waits without purchases or substitution. The native arming contract, account and document checks, dialog guards and unknown-input protections remain in place.


## Tie a live countdown to the scheduled action

A browser helper displayed an approximate delay once when an action became ready, leaving the message unchanged throughout the wait. Its earlier cooldown message also omitted the helper's configured delay, so it did not describe time until the helper would act.

The countdown now includes the observed game cooldown, configured offset, one chosen random delay and any remaining minimum gap. The same random sample is retained across cooldown polling and readiness; drawing again on every render would move the target. Once the delayed action starts, the display is calculated from the same absolute deadline used by the cancellable wait.

Stop, verification and missing readiness still prevent input. Pause clears the pending plan, and nonnumeric game state is shown as waiting rather than a fabricated zero. The helper distinguishes sounding from confirmation instead of leaving an expired countdown on screen.


## Choose writing bait from the whole story mix

An owner asked an existing chapter-balancing mode to vary between two writing baits, then clarified that genre progress alone was insufficient: current page totals and the resulting attraction percentages also matter. A larger contribution can help a missing genre while diluting another missing genre, so a simple below-target rule would be wrong.

The bounded planner compares both current-bait choices with the offered next chapters and their possible bait contributions. It normalizes projected page totals into the future story mix and ranks predicted below-target progress reduction per remaining writing catch. Equal forecast benefit conserves the stronger bait. The final-phase gain is modeled independently of the current writing bait. This is a one-offer lookahead conditional on successful catches, not a global optimality or guaranteed-unlock claim.

A durable record permits one initial bait setup per observed chapter. Manual changes after that setup remain respected across reloads and preference toggles, and subsequent forecasts follow the actual observed gain. Stock fallback stays within the two approved owned items. Missing stock waits without buying or substitution; uncertain input is not replayed. Existing equipment and chapter switches own the feature without adding a new automation mode.


## Pair a dependent charm with the recorded bait choice

An owner extended a writing-bait policy: when the bot chooses the stronger bait, it should also equip a specific charm. The previous controller handled bait per chapter while its charm rule remained per phase. The new behavior binds an independent charm setup to the bot's durable bait choice, preserving the existing weaker-bait pair.

Separate per-slot records allow an already-fulfilled bait decision to receive only the newly requested charm, without replaying the bait change. Setup uses exact owned inventory and native equipment handlers; missing stock waits, rejection and unknown input stop retries, and later manual charm changes remain respected across reloads and preference toggles. A newly observed chapter permits the next pair, while an unresolved earlier input blocks a fresh attempt.


## Remove common-work credit from a bounded game planner

A chapter planner ranked expected progress divided by writing catches. Its baseline preceded the unavoidable completion of the current chapter, so the common benefit was credited to every next choice and divided by different lengths. A shorter option could gain an artificial advantage. The corrected objective ranks joint first-hit unlock probability per next-chapter and Postscript successful catch. Current chapter completion still changes the projected page mix, but its remaining catches do not enter the next-choice cost.

A bounded dynamic program tracks the joint target, floor, cap and decay rather than multiplying marginal probabilities. Identical safe states collapse, complete inputs key the cache, and excessive work stops the decision without inventing an estimate. When every visible plan has zero unlock probability, absolute expected shortfall supplies a declared fallback. Unseen offers and empirical catch rates remain outside the conditional forecast.


## Make a planner explain its choice without crowding the game

A corrected chapter planner still presented its reasoning as a dense status paragraph alongside setup switches and secondary controls. The revised interface leads with the next chapter and bait, conditional unlock probability, additional catch cost, and a concrete comparison with another option. A separate sentence explains how the projected page mix preserves encounters needed for the target.

Comparisons, detailed progress and setup controls use expandable sections, while primary game controls remain visible. Existing component revisions and action identifiers are retained. Attention and retry states remain visible even when setup details were collapsed. The change is limited to presentation and does not change the planner or game automation.


## Reuse an unused answer instead of paying twice

A verification provider returned a correct answer, but the application discarded it after its original browser capture became unavailable or invalid. A fresh capture of the same image then caused another paid request. Receipt inspection established that the first answer was never entered; the exact historical invalidation trigger was not recorded. An isolated browser reproduction confirmed the double-request path after an authority change.

The correction retains a ready answer and validates it against a fresh, visible, empty native form with the same account and image pixels. Document and element identity may change without requiring another solve. Expiry and manual-control checks still apply, and the receipt becomes single-use before any possible game input. Consumed or uncertain answers are never rebound. A provider-side terminal-image fence separately prevents a new capture identity from authorizing another charge for a completed or retired identical challenge.

Changed images or accounts permit a new challenge after retiring the unused answer. An expired answer for the same image waits for a fresh image or manual completion. This preserves uncertainty rather than treating an unacknowledged input as permission to retry. Historical answer archives are never used for recovery.


## Wake equipment setup when the chapter changes

A per-chapter equipment controller relied on periodic polling, leaving the previous setup active briefly after the game reported a new chapter. A timed reproduction measured approximately five seconds before native dispatch. The correction adds read-only game and DOM notifications that wake the existing serialized worker as soon as relevant state is observed. The poll remains a recovery path.

Notifications sample the same canonical state as the guarded equipment actor, including readiness. This matters when an early game event arrives before the chapter controls finish rendering: a later ready-state mutation must also wake the worker. Signals coalesce during input, reconnect across documents and contexts, and reject foreign or child-frame sources. Input authority, manual choices, per-slot completion and unknown-outcome protection remain independent of the signal producer.


## Budget chapter rerolls without pretending the odds are known

After unlocking a target genre, a local game helper can now reroll future chapter offers using the native confirmation controls. Short chapters are preferred; Medium is accepted when the remaining resource stock falls below a whole-run Short reserve. Long is never selected automatically. When another roll is unaffordable, the existing Short choice remains selected and the resource limit is explained. Manual mode and the ordinary Short mode do not spend reroll resources.

Each confirmation validates the current three-unit cost and fresh chapter identity. Intent is durable before input; a successful native response plus an exact resource deduction is required before another roll. Identical new offers can be legitimate, so successful spending is distinguished from changed-looking content. Missing acknowledgements block further spending across restart rather than replaying an uncertain action. Manual authority is checked before input while a later acknowledgement can still be read after manual control resumes.

Actual draw odds are unknown. The displayed reserve explicitly assumes independent one-in-six Short-target draws and excludes future resource drops. Its conditional ninety-percent planning buffer is a budgeting heuristic, not an observed probability or a guarantee. Existing free Short-target offers are accepted without spending.


## Separate unlocked writing equipment from unlock optimization

A chapter helper reused its pre-unlock bait optimizer after the target genre became available. That could leave the expensive high-page bait and its paired charm equipped during a run whose requested writing setup was the ordinary bait and charm. The correction makes unlocked writing choose the ordinary pair once per chapter, while retaining the special pair for the later reward phase. Pre-unlock optimization remains unchanged.

A versioned equipment context corrects an already fulfilled old-policy choice once, without clearing uncertain input records. Later manual changes survive polling, restart and toggles; a new chapter gets a new setup. Missing ordinary bait produces a visible wait instead of falling back to the unwanted expensive bait. The existing native confirmation, stock, account and manual-authority checks remain in force.


## Confirm resource spending from the native outcome

A chapter reroll spent its resources successfully but remained unconfirmed in the controller, which then blocked further spending. The game journal and the exact deduction established that the action had happened. Historical receipts did not retain the precise failed confirmation branch, so response matching, timing and rendering remained hypotheses rather than a claimed root cause.

The corrected actor can confirm a dispatched action from a new owned-game journal entry plus the exact resource deduction under the same account, document and chapter. Existing network acknowledgement remains valid; the bounded observation window also accommodates slower completion. An old journal entry, foreign owner, wrong amount or missing deduction cannot prove a new action. Unknown results still prevent replay. Compact confirmation reasons are now durable without storing network bodies or credentials.

The two observed blocked attempts are each reconciled once against measured game evidence with its original intent and unknown-history preimages preserved. This is operator reconciliation of one observed success, not general automatic clearing of uncertain receipts. Normal authorized automation then resumes from fresh choices.


## Protect later-phase resources and explain overnight actions

A local game helper now separates a reserved resource pool from the amount available for rerolls. Both the planner and the native input guard enforce that boundary, while free target choices remain available. Equipment targets also distinguish ordinary writing, an unlocked reward phase and the ordinary reward phase, retaining existing once-per-phase, manual-choice and uncertain-input protections.

A deterministic private audit records controller decisions, observed equipment and fuel changes, verification status and owned game-journal events during an overnight window. Repeated identical polls are deduplicated; retained evidence can be backfilled but does not invent missing earlier decisions. The canonical populated journal is selected over empty responsive copies. Actual event records persist across application restart and midnight.

A separate morning job renders one readable complete log for a fixed private recipient. Its sandbox reads only the audit and its own delivery state. Intent is durable before transport; accepted, rejected, unconfigured, suppressed and uncertain outcomes remain distinct. Unknown sends never replay; explicit rejections have bounded retries with a pinned payload. A first-window gate avoids sending an old report when the schedule is first enabled.


## Qualify credentials in the real scheduled sender

A morning report was rendered but never delivered. The protected execution environment exposed a root-owned read-only credential through a named-user access-control entry, while application validation required user ownership. Preview and provider reachability had passed without exercising that exact loader. The repair accepts only the measured protected credential shape and effective read permissions, retaining rejection of public, writable or linked files.

Known configuration failures before transport now have bounded retries with the same pinned payload. Accepted and uncertain sends remain terminal; failure exits distinguish retryable rejection from uncertainty. The missed report was recovered through the actual service with a verified recipient and document receipt, while the original failed attempt remained intact. A user correction also narrowed delivered content to decisions and automation actions, omitting routine hunts and idle progress. The underlying local audit remains preserved.


## Acknowledge a phase action from stable game state

A natural phase transition exposed an ignition action that became uncertain while fuel stayed off. The original adapter watched only a legacy route, used a short acknowledgement window and did not verify that a visible control had a bound handler. Retained first-party code showed another current route; a browser reproduction demonstrated an uncertain result followed by delayed actual activation. The exact historical failed-click trace was unavailable, so those measured coverage gaps are not presented as a fully established causal chain.

The repair requires a bound control handler, prefers the current control, accepts the two narrowly validated action contracts and verifies stable enabled state under unchanged account, document and phase identity. Confirmation has a bounded longer window and can survive missed response capture. Uncertain off states never replay; manual changes and once-per-phase ownership remain protected. A real controlled native ignition passed after activation without resetting the game episode, and normal running intent was restored.

A separate sidebar investigation compared exact read-only request shapes in the same authenticated browser. Public reference data was healthy, while the third-party identification header caused a rejected location-data request; removing that header from the comparison returned valid data. The request was diagnosis only, so the third-party extension was left unchanged. Bounded private diagnostics retain safe categories and statuses rather than bodies, account data or raw console text.


## Replace a failed challenge without replaying its answer

A verification provider solved an image correctly, but the game displayed a network error and left its submission control frozen. The client error handler did not restore the ready state, and the automation could only wait for the reward to clear. That combination created an indefinite pause. The original failed request status was unavailable; the observed client state and missing recovery path were measured directly.

The repair preserves the uncertain submission and never reuses its consumed answer. A durable bounded recovery verifies account and input ownership, reloads the frozen view, invokes the native new-code control and proves a stable different image with an empty form. Only then can the protected broker archive the old uncertain receipt and admit a fresh paid recognition task. Manual input, disabled authority, unchanged images and failed refreshes cannot authorize a new task. Persistent recovery and paid-failure limits prevent an unbounded loop.

A real deployment recovered the existing stalled reward with one new native image and one fresh paid task. The game accepted the new answer and normal running resumed without a manual Claim or a post-clear Start. Original uncertain history and older completed receipts remained intact. Compatibility readers must be retained during rollback because new input-ownership hashes extend the receipt schema; restoring an old parser over newer history would break recovery.


## A mode change creates one new equipment decision

A user changed an automation mode, but equipment from the previous optimizer stayed selected. The live mode was correct while a shared phase record still marked the old bot-managed setup fulfilled. Bypassing the optimizer did not retire its ownership, so the old pair was mistakenly preserved as if it were a manual override. A second cache key also omitted policy identity and revision.

The repair treats an explicit mode change as a new equipment decision. Settled bot-owned slots become pending once when leaving the optimizer; policy identity and revision now bind cached balance decisions. Successful optimized setup records ownership even after an earlier standard setup, and a mode change wakes the dependent controller. Duplicate requests do not wake another decision. Uncertain input remains protected, disabled equipment stays disabled and subsequent manual changes remain respected.

Live activation corrected the stale pair in the current chapter while retaining the selected mode, authentication, preferences, paid histories and fuel state. Normal running was restored. The provider process was unchanged, and no scoring or gameplay strategy was altered.


## Separate chapter optimization from writing equipment authority

An earlier mode-boundary fix corrected stale equipment when leaving an optimizer, but the optimizer itself still permitted a premium writing resource. The owner then explicitly changed the policy: optimize chapter choices while using one fixed writing pair in every mode. Treating the prior narrow fix as a universal resource restriction would have misrepresented the active behavior.

The new policy is enforced at three layers. Current and future writing projections use only the permitted bait and its lower page gain; missing stock cannot select the old fallback. A new decision identity invalidates old bot-owned writing choices once. The native input adapter rejects newly dispatched writing equipment outside the fixed pair, while retaining historical target recognition for uncertain-input reconciliation. Later-phase equipment rules and manual or disabled authority stay separate.

Live activation retained the optimizing chapter mode and corrected the actual writing equipment. The displayed forecast also uses only the permitted writing resource. A pre-existing game profile-loading timeout cleared on normal reopen; it was not a lost-login diagnosis or a newly implemented refresh service.


## Add a conservative short-first strategy without replacing existing modes

A user requested a separate strategy that favors shorter work segments while allowing longer ones when their benefit justifies the cost. A new selectable mode compares forecast success probability per additional successful catch, with a ten-percent advantage buffer for longer choices. When all visible success probabilities are zero, it compares marginal expected deficit reduction per catch rather than minimizing the absolute deficit. Ties and no benefit retain the short option. The buffer is an explicit policy choice, not an empirical statistic.

Community reference tables were treated as conditional evidence. Their page-distribution probabilities reproduced under a higher progress gain, which differs from the active equipment rule. A geometric inference from a pinned reroll average informed only the new mode's conservative resource reserve; it distinguishes a free initial offer from a paid retry after an observed miss. Existing modes, fixed writing equipment, later-phase rules, paid-intent reconciliation and manual authority remain. Upgrade and early-exit advice was retained as reference without adding purchase or exit automation.

The new mode was threaded through validation, saved settings, planning, guarded rerolls, equipment ownership and the interface. Activation preserved the existing selected strategy and normal running intent. The installed option and current payload were checked, but the new strategy was deliberately not selected in the real game; future natural choices and spending remain unobserved.


## A mode is not saveable until the front-door relay accepts it

A user reported that a newly added strategy reverted after selection. The prior direct-backend validation and installed-interface fixtures passed, but they bypassed the actual front-door relay. Those results did not establish a working save path. The authenticated front door returned a validation rejection because a second typed allowlist still contained only the original modes. This recurrence supersedes the earlier save-path qualification.

The repair adds the missing value to that single relay allowlist. Identity authorization, same-origin checks, exact schemas, revision validation, framing and route restrictions remain intact. Only the front-door service restarted; the game browser and provider process identities remained unchanged. No planning, equipment or paid-input code was modified.

The user's selected strategy was then observed in durable state and the actual planner. A real relay-backed interface repeat-save succeeded without increasing the revision, desktop and phone reloads retained it, and an older strategy save was rejected as stale. The lesson is to qualify the whole authenticated save path, including every duplicate validator, rather than infer user-facing success from a direct backend or mocked API.


## Scheduled quiet time must preserve intent and fence every action

A user requested a daily quiet interval followed by automatic continuation. A clock hold was kept separate from the existing enabled intent: the scheduler does not turn automation off and then blindly turn it on again. Explicit Stop remains authoritative, while a normal page reload preserves an enabled intent during the hold. Existing verification pauses and independent disabled settings remain separate.

The policy uses one named local zone on the backend and an equivalent explicit clock in the browser. Controller entry checks avoid work during quiet time, and native authority checks fence late dispatch after a delay or paid preparation. The horn checks again before a new press. Already initiated input may finish its acknowledgement; uncertain paid records are never cleared or replayed to resume. The browser remains open and passive server activity remains outside automation control.

A pending external answer can expire during a long hold. Only a known unused answer overlapping a recorded quiet interval may use the existing bounded fresh-challenge recovery afterward. Account, manual-form, fresh-image and attempt-budget checks remain; the expired answer is never consumed. Unrelated expired answers gain no new authority. This handles a pause-induced dependency without redesigning the provider protocol.

The schedule appears in the existing control panel and authenticated state. Live activation retained selected strategy, equipment and normal running intent. Actual periodic clock evaluations and the next boundary were verified; real overnight entry and exit had not yet occurred and remain explicitly unobserved. Full application restart still follows its established stopped default rather than adding a new unattended restart policy.


### Host-capable coding delegation

[Automatic messaging handoff](case-studies/host-capable-coding-delegation.md): host filesystem authority, immutable jobs, readiness admission, recovery, cancellation and signed completion routing, with real edits and explicit transport-test limits.


### Faster local decoding and coexistence recovery

[Performance is one gate](case-studies/faster-local-decoding-and-coexistence-recovery.md): a quicker sparse model failed a constrained repair and a subsequent co-resident reload interrupted an existing service. The retrospective preserves the negative result, recovery evidence and remaining limits.


## Warm coding gains and image regression

[Read the retrospective](case-studies/warm-coding-speed-and-image-regression.md): faster correct repairs, a higher aggregate image score, and a persistent target-specific miss that prevented automatic replacement.


## A resource reserve needs its own guarded action

A strategy retained enough consumables for a later optional extension, but reserving resources did not execute that extension. The owner requested one fixed-price purchase in a particular end phase and clarified that it is available only once per run. A separate deterministic actor now observes the native once flag, eligible phase and story mix, owned stock, exact cost and reward before opening the first-party confirmation dialog. Existing strategy and equipment rules remain independent.

Intent is written before confirmation. A current once flag and exact resource deduction can acknowledge the purchase even when a success callback is lost. Repeated polls, refreshes and restarts cannot replay fulfilled or uncertain intent; later stable positive state can reconcile uncertainty without another click. Already completed manual purchases are recognized. A positively observed departure arms the next run, while unresolved spend remains held across phase changes. Daily quiet time and manual-input leases fence new actions.

A read-only location status explains waiting, purchased and uncertain states. Native-handler fixtures cover duplicate calls, concurrency, new runs, low stock, stale phase, changed terms, manual and time holds, existing purchases, callback loss and durable uncertainty. Activation retains prior running intent after a measured idle restart. The current live run was still writing: the installed observer confirmed actual extension terms without spending. The next natural eligible purchase is explicitly unobserved, with a local read-only observer retaining its eventual outcome.


- [Hardware support and model-serving recovery](case-studies/hardware-aware-model-recipe.md) — exact capability checks, observable recovery and bounded completion claims.


- [Exploration guards and read-only analysis](case-studies/discovery-guard-read-only-analysis.md) — remove arbitrary discovery cutoffs while preserving independent protections.


- [Migrating a customized coding harness](case-studies/custom-harness-version-migration.md) — API adaptation, socket activation, browser authentication and preserved local model ownership.

## 2026-12-04 — A voxel farm whose delivery checks had to prove they could fail

A browser game request (instanced lawn that cuts under a riding mower, spinning
wheels, barn, windmill, chickens, a chasing dog) became a small case study in
evidence discipline. The delivery checklist required, among other things, proof
that the canvas covers device space at desktop, high-DPI, and phone viewports,
and proof that both facing directions of every animated sprite render.

Three traps shaped the tests. First, a drawing-buffer scale check is worthless
if it never reads the page's real pixel ratio; the harness now asserts the
buffer equals the rounded CSS size times the measured ratio and re-fits when
only the ratio changes, because no resize event fires for that. Second, an
"unpainted region" assertion is vacuous unless the detector can fail: the canvas
keeps an alpha channel with an opaque clear, so regions the renderer never
touches stay transparent, and a blank-canvas self-test demonstrates the audit
detects them before the real audit is trusted. Third, comparing a sampled
finite-difference velocity against instantaneous facing produced false failures
during orbit arcs; assertions now compare against the orientation input the code
actually consumed, in both travel directions, plus a rendered-frame difference.

The same pass exposed a HUD that updated only every tenth frame and a steering
test that released the throttle before its measurement window; both were fixed
at the measured cause, not by weakening the check. Final state: thirty-two of
thirty-two checks green across three viewport profiles, screenshot hashes
recorded, and per-file backups with a rollback map. The lesson generalizes: an
evidence assertion must be able to fail for the behavior it names, and a green
build is a hypothesis until a detector that can fail has confirmed it.


## A desktop coding model with constrained host memory

[Memory behavior, actual tool outcomes and retained limits](case-studies/memory-limited-desktop-coding.md).


## 2026-12-04 — A personal voxel-game clone where the last quality gate stayed honestly open

A request for a first-person voxel game "as close to the original as possible,"
scoped to a single desert-biome village with a working inventory and block
breaking/placing, became a case study in two disciplines at once: evidence
tests that can fail, and a quality gate that was reported as blocked instead
of quietly skipped.

The asset request hit a real constraint. The obvious "real assets" would have
been the original game's copyrighted textures, so the clone instead draws
original, style-matched sixteen-pixel tile art procedurally at load time —
project-native art where a pixel grid is better expressed in code than in a
diffusion pipeline. The world, village layout, and scatter are seeded and
deterministic, which turned out to be load-bearing: every integration test
coordinate is stable across runs.

The inherited delivery checklist held, and a sprite-pass canary extended it:
the game must contain no billboard passes, and the canary fails if one is ever
added without proven facing directions. Four defects surfaced under real
input events. An asynchronous lock request resolved after the test's unlock
call and swung the view off-target — a yaw delta that exactly equalled the
absolute cursor coordinate gave it away. An exit-and-verify barrier still
missed it once, because a lock grant that is still pending is invisible
until it resolves; the durable fix was a test seam that disables the
lock-request path in the integration context, plus an assertion that the
expected stack exists so a missing drop fails loudly instead of silently
pressing a no-op key. An input-dispatch acknowledgement
returned before the page processed the event, making a selection assertion
flaky; the fix waits for state, never for the ack. A phone hotbar overflowed
by three pixels from content-box sizing. And an open inventory panel covered
the button that closes it — overlays above persistent touch controls must let
every toggle affordance stay hit-testable.

Fifty-two of fifty-two checks passed three consecutive runs across desktop,
high-DPI, and phone profiles, driven by real keyboard, mouse, and touch
events, with negative paths asserted (placing inside the player refused, an
unsupported crop refused with a message, water never targeted). Then the
vision-review gate met reality: the shared GPU review service required
twenty-four gigabytes of free video memory for a cold model load and measured
two and a half, with no models resident anywhere it could prove — the rest was
held by an unidentified host process. Freeing it is a material action on the
owner's machine, so the admission floor was not bypassed: the in-game
composites and their hashes were preserved, the exact error and measurements
recorded, and the gate reported as an unfinished requirement. The lesson:
a delivery is not complete because its tests are green; it is complete when
every required gate either passed with evidence or is named, measured, and
left honestly open.


## 2026-12-04 — Round two on the voxel clone: the owner's three notes, and the toggle that fought back

The first delivery of the desert-village voxel clone drew three notes from its
owner: the villagers were missing, the houses didn't look like the real game's
houses, and he couldn't see his own hands. Each note turned into a small lesson.

"Look like the real game" was answered with research instead of recall: the public
village page was too large for the research fetcher and a mirror blocked it, so the
house palette came from consistent search snippets — smooth-sandstone roofs, a
one-block parapet, orange-terracotta corners. Rebuilding to canon also exposed a
geometry flaw the notes hinted at: floors stood a block proud of the sand, giving
every doorway a step. Flush floors fixed it.

The hands lesson is about frustums. A viewmodel placed with hand-tuned offsets
rendered entirely outside the camera's visible volume at a 70-degree field of view;
the fix derives the arm's position from the camera aspect every frame so it stays
in the corner on desktop and phone, confirmed with pixel probes rather than
assertions alone. The third-person body and the F5 view cycle came with it.

The best defect came from a flaky test: right-mouse hold repeats the place action
quarter-secondly, so holding the button for a quarter second re-closed a door that
had just opened. Toggles now fire on the press edge only — when an interaction is
a toggle, a held-repeat timer must never trigger it, and the test should hold
right at the repeat period to prove it. Verification grew from fifty-two to
sixty-eight fail-able checks, green twice consecutively. The composite vision
review stayed honestly blocked by the same measured GPU-memory condition as round
one; fresh composites and hashes are preserved for whenever the hardware frees up.


## Automated testing and live progress

[Process separation, retained state and in-progress speed](case-studies/background-tests-and-live-feedback.md).


## Power controls and truthful acknowledgement

[Delayed shutdown, cancellation and retained uncertainty](case-studies/phone-power-acknowledgement.md).


## A quantized assistant through a real terminal

[Resource use, working interfaces and bounded evidence](case-studies/quantized-primary-terminal-qualification.md).


## Wake controls with truthful state

[Separate packet delivery from verified online state](case-studies/truthful-wake-observation.md).


## Historical receipts versus active progress

[Expired power activity and preserved uncertainty](case-studies/receipt-activity-expiry.md).


## Pairing and execution lifetime

[Native phone pairing and honest lifetime boundaries](case-studies/paired-owner-lifetime.md).


## Persistent owner handover

[Background ownership with retained phone pairing](case-studies/persistent-owner-handover.md).


## One seasonal controller across changing locations

A user wanted seasonal progression and continuously working companions, with controls inside an existing game dashboard. Community guides mixed current rules, historical calculators and conditional examples. The implementation first inspected current first-party views and observed each available environment, then kept shared event policy separate from location registration and ordinary hunting.

Three explicit modes distinguish manual control, companion management alone and event progression. Visible reasons explain claims, eligible upgrades, launches, inventory deficits and travel. Owned-resource limits, separate destination choices and optional decorations are saved with revision checks. Early paid recalls and shop purchases remain manual. Existing manual-input leases, daily quiet time and decision-only reporting remain independent.

A durable intent precedes input. Exact typed acknowledgement and stable current effect are checked separately, and an interrupted action is held instead of replayed. Real integration exposed two fixture gaps: normal global request metadata was missing from the matcher, and an inline stylesheet was blocked by the deployed content policy. The narrow fixes retained action validation and moved styles to an ordinary same-origin asset without loosening browser policy.

Local policy, native-handler, relay and interface checks passed. Deployed saves, pauses, reloads, stale-save refusal and responsive computed layout passed; real travel and free control changes were observed. A complete natural companion return and relaunch had not yet occurred, so a bounded read-only observer records that later outcome without forcing activity.


## An unrelated reserve is not proof of ammunition

A seasonal controller had enough launch parts and therefore selected its fallback combat area, even when the separate ammunition supply was empty. The owner caught that idle progression state. The corrected destination rule checks ammunition after existing supply and exposed-boss priorities, farms another useful resource when empty, and reevaluates fresh stock before returning. Its visible reason now explains the missing ammunition.

The exact captured state fails against the predecessor and passes against the correction. Permanent project tests cover empty and replenished stock, no travel oscillation as another resource increases, boss and launch-supply exceptions, alternate-area ammunition and independent manual modes. A live idle activation verified automatic departure to the farming area and retained prior running intent; the future replenishment return remains fixture-qualified until naturally observed.


## Preserve intent across restarts and bound failed UI checks

An unrelated application installation triggered a system service restart and exposed a lifecycle error: browser cleanup persisted the same disabled choice as a manual Stop. The owner's requested policy now preserves explicit enabled intent across ordinary restarts and reopens the owned browser independently of a connected viewer. Explicit Stop stays stopped; explicit Close stays closed until a deliberate reconnect. A one-time measured migration handed off the predecessor's running choice without turning every future startup into a new Start request. Earlier stopped-on-full-restart notes are superseded by this policy.

A natural seasonal workflow then exposed a separate boundary: an installed extension decorated a displayed destination with a count. Exact display-text comparison rejected a valid destination, and the retry loop repeatedly opened its dialog. The action guard now uses the first-party typed destination identity while retaining resource, account, document, slot and receipt checks. An unchanged failed preparation is held durably rather than reopening on every poll; uncertain dispatched input remains separately protected from replay.

The first corrected live launch also exposed a stale global quest cache. The first-party region view had already rendered the successful launch while the global cache still said idle. Reading the current region getter with matching environment identity made acknowledgement reflect the displayed game. The existing unknown action was positively reconciled without clearing or replaying it; subsequent launches completed normally.


## Separate programme identity from import integrity

A mislabeled source passed technical import checks until owner playback exposed a different programme. Reversible containment and actual closed-file title/content checks recovered the complete requested file/player set. Fresh byte identities and settled caption defaults supplied separate evidence; missing upstream episode links still held the catalogue badge. A controller interruption required intent-based reconciliation rather than replay. See [the retrospective and limits](PROGRAMME-IDENTITY-RECOVERY.md).


## Restrict a seasonal resource to its chosen location

The owner narrowed an automatic resource preference to one combat area. The previous smart rule also enabled that resource during productive gathering and crafting. The correction keeps the existing preference schema and supported save path, changes the visible automatic-mode description, and restricts enablement to productive cannon hunts in the chosen area. Existing reserve, exposed-boss, manual and quiet-time protections remain separate.

The transition matters as much as the location test: resource use is turned off before automatic departure, including a parts-refill trip while ammunition remains. Enablement is evaluated only after the final destination is selected, preventing an off-before-travel/on-before-travel loop. Other event areas disable the resource before normal event actions. No new controller or background job was introduced.


The first subsequent unforced hunt depleted ammunition. Live observations then showed resource use disabled in the combat area before automatic travel, followed by disabled resource use in the gathering area. This qualifies the departure branch naturally; a later return and enablement remain unobserved.


## Use a current shared goal to prioritize event locations

The owner requested event travel to favor areas with one or two uncaught treasure-map mice. The feature reads only the current owned map, subtracts catches completed by any map member, and uses the game's mouse-to-location assignments. It ranks only the four already supported seasonal areas, prefers fewer remaining mice and the current area on ties, and returns to ordinary event priorities when a target is caught or the map changes or completes. Essential companion supplies, exposed bosses, area access, ammunition, manual control and quiet periods retain precedence.

The reader is bounded and throttled, refreshes after a new hunt or map identity change, and returns unavailable rather than retaining a failed stale target. Map-driven travel rechecks map identity and remaining-goal content before preparation and again before dispatch. The final browser turn also checks active map identity. The interface shows remaining mice by area and the decision reason without exposing other hunters' identities. No joining, claiming, upgrading, invitations or purchases were added.


## Continue independent work without replaying uncertain spending

A seasonal controller stayed in an empty-ammunition combat area because a rate-limited companion upgrade had an unknown outcome. A global fence also stopped unrelated event decisions. The correction preserves the uncertain spending record and blocks further shard-spending upgrades while allowing existing, independently guarded claims, launches and travel through a separate durable journal. A third, narrowly scoped journal protects resource-off and dry-area exit even if an unrelated launch also becomes uncertain. No original spending input is erased or replayed.

Continuation requires the same account and season, existing event authority, pacing and fresh native checks. Its own unknown input retains a separate fence, and an explicit check rejects every upgrade decision while the original outcome is held. Free exit retains quiet, verification, manual-control, exposed-boss and resource protections. Optional upgrades are deferred while the combat area is dry. A read-only first-party render observer preserves original return values and exceptions while following fresh state, avoiding false uncertainty from a stale global cache.


## Expose a seasonal raid without inventing game controls

A seasonal controller already recognized a newly unlocked raid but lacked a clear inclusion preference and current fleet status. Added an explicit raid switch, ammunition and fleet readiness, and a firing-hunt estimate. The game fires its cannon during ordinary hunts; automation does not invent an extra fire button. Travel uses current unlock and owned ammunition, keeps an exposed boss ahead of a supply trip, and respects the existing map and manual rules.

The owner explicitly expanded automatic consumable use to both combat areas. A new preference adds that behavior while preserving the earlier single-area option, reserve, boss and departure checks. Legacy settings normalize without silently rewriting storage. A supported settings save retains revision checks and duplicate no-op behavior.


## Keep purchase and invitations as separate explicit actions

Added a saved teammate list and two independent controls: one buys and opens a specific game map, the other invites the saved list to the active owned map. Opening does not send invitations. Existing maps block a new purchase; current inventory, ownership, capacity, account and document checks constrain each stage. The server maps the typed public hunter identifier to the game provider identifier rather than treating the numbers as interchangeable.

A confirmed purchase can resume opening without buying twice. Durable intent precedes every external action, duplicate request keys do not replay it, and an uncertain outcome requires positive observation rather than another send. Individual results distinguish existing members, pending invitations, sent invitations, rejection and uncertainty. The manual controls preserve independent hunting settings.

Live inspection corrected two false fixture assumptions: provider identifiers are not always numeric, and the lookup response does not echo the requested public identifier. The final lookup was checked against a known current-map member. A real entrypoint check also exposed a metadata refresh being mistaken for an action in progress; reads now coalesce independently of action activity. An earlier seasonal settings feature needed its external relay schema completed, demonstrating why backend success alone was insufficient.

## Location-scoped equipment with a separate user switch

A local game dashboard gained a separate equipment preference for an event encounter, independent of the wider event automation mode. The ordinary phase changes only the requested base and consumable; the exposed boss phase also changes the weapon. Exact owned item names were measured first, and an ambiguous weapon variant was resolved with the owner before activation. Other locations retain their current equipment.

A durable per-phase record applies setup once and respects later manual changes. Input is fenced by current account, document, encounter phase and equipment, with native inventory checks and a write-ahead intent. An ambiguous change is held for positive effect confirmation rather than replayed. Isolated native browser fixtures covered both equipment transitions and preservation of unspecified slots. Live dashboard checks proved the saved switch and unchanged equipment outside the target location; no production boss transition was claimed.

## Apply completion thresholds to the whole collection

A location-selection rule interpreted a near-completion threshold per area, causing a single unfinished goal in one area to override normal progression even though four goals remained in the full collection. The owner clarified that the threshold referred to the whole collection. The fix counts distinct unfinished goals before filtering candidate areas, including goals outside the supported travel region. A goal appearing in multiple areas is counted once.

Selection now requires a validated collection-wide count of one or two, then applies the existing area and resource checks. The dashboard states the total and whether the threshold is met, alongside the local breakdown. A live four-goal collection proved suppression of the mistaken override and restoration of normal progression. Future one- and two-goal activation was covered by fixtures rather than claimed as an observed live transition.

## Expand normal encounter equipment without widening the boss exception

An owner expanded a normal event equipment preset to three additional event areas while preserving a special exposed-boss loadout in its original encounter. The ordinary preset changes only base and consumable, preserving weapon and bait. A separate saved switch continues to control equipment independently of the broader event mode. Outside the event, the equipment controller remains inactive.

The expansion retained the existing journal format and uncertainty fence. Region-bound normal episode keys allow setup on area entry while respecting later manual adjustments; ambiguous earlier input is neither reset nor repeated. Exact native browser fixtures exercised the two-slot request in every added area, including rejection of an area-change race. The live dashboard confirmed the saved switch, updated scope and existing normal loadout. No production transition into the three added areas was claimed.

## Compact status with complete controls behind details

A local automation dashboard accumulated repeated encounter prose, always-visible destination controls and long equipment explanations. The layout was reduced to everyday status and progress, with full reasons, collection breakdown, equipment rules and advanced settings available through labeled disclosures. Critical paused or uncertain states remain visible. No backend automation rule changed.

The verification compared the same state before and after at desktop and phone widths, then exercised expansion, saved-state reload and a real no-op save through the deployed entrypoint. Hidden settings remained in the complete payload. Activation changed static assets without restarting the running game or services.

## Private commands with reusable location controls

A dedicated messaging bot was connected through a write-only dashboard field and paired to a pretrusted private recipient. Global map-opening and saved-roster invitation commands reuse an existing guarded action actor. A fixed registry adds event and chapter-area commands without introducing language-model execution or duplicating game decisions. Location checks run before an interaction pause and again under the shared lock before existing-controller updates.

Durable update, action and reply intents prevent duplicate replay after uncertain delivery or restart. Credentials remain private and separate from the earlier notification channel. Initial activation exposed a root-owned private directory; strict ownership checks rejected it until the measured owner was corrected. The permission checks were retained. Natural owner commands then confirmed pairing, status and location help, including rejection of chapter-area status from the event area.

A dense status reply also revealed a shared preview limit cutting outgoing text. Replies were separated from short journal previews, with escaped rich-text headings, labelled bullets, readable settings and whole-line overflow handling. A natural reply returned a rich-text acknowledgment and the owner confirmed the improved layout.

## Boss resource exceptions before ordinary rules

An event resource policy previously turned a boost off at bosses. The owner required it on for every event boss. The initial narrow encounter correction was superseded by a rule covering both exposed boss states before ordinary area, reserve and noncritical chore decisions. Overall manual modes, pause and blocked-interaction guards remain. Regressions exercise both boss types across ordinary settings, including a stock balance below the usual reserve. A natural encounter completed with the boost observed on; no causal reward claim was inferred.

## Accept a private invitation without replaying an uncertain join

A private messaging controller gained a fixed command for accepting a pending collaboration-map invitation. One pending invitation can be selected by an explicit accept command; multiple invitations are listed with identifiers for an explicit choice. Existing membership blocks the action rather than leaving or replacing a map. A read-only listing command supplies the necessary disambiguation.

The implementation uses captured first-party read and accept semantics in the owned browser. Fresh account, document, invitation and membership checks precede a durable intent and a bounded request. A successful response alone is insufficient: fresh native membership establishes the result. Duplicate updates and later commands cannot replay an uncertain acceptance. Existing private identity, quiet-period and interaction guards remain.

Candidate test setup initially selected an old import and lacked unchanged UI and relay fixtures. A concurrent older test process also contaminated a reused log destination. The dependencies and import roots were corrected, both processes were collected, and the unchanged checks passed with a unique clean log. Production guards were retained. The owner then issued a natural command; the durable action, sent reply and independent membership observation agreed that the join succeeded.

## Automatic invitations authorized by the saved team

The owner expanded a manual map-invitation command into a background rule: accept only invitations from saved teammates. The invitation display name was insufficient authority. The controller now previews the map, requires one verified captain, corroborates the displayed invitation owner, and compares the captain's numeric hunter identity with the saved roster. Missing, ambiguous or unrelated identities remain pending.

Fresh roster revision, account, document and invitation checks precede durable intent. Roster saves invalidate prepared automatic input and share the browser lock with acceptance; a last native captain check protects against ownership changes. Existing membership, quiet periods, blocked dialogs, puzzles and recent interaction defer the action. Unknown outcomes cannot be replayed after another poll, restart or roster edit. The worker neither leaves a map nor buys, declines or sends invitations.

A natural post-activation check found existing membership and correctly deferred. Native inspection confirmed the real captain identity shape. An eligible automatic join had not occurred at qualification; fixture acceptance and the predecessor's natural manual join remain separate evidence. The retained manual commands still provide explicit selection and status.

## Separate travel reserves from productive work during a required stay

An automation policy stopped all production once it held enough parts for the next launches. Another objective could keep the character in the production area after that reserve was met, leaving available hunts without production progress. The owner corrected the intent: use those hunts to produce whichever ingredient is lowest relative to the build recipe.

The maker policy now compares recipe-normalized coverage, retaining fractional shortages through integer units. Tied lowest ingredients may be produced together within owned fuel. Useful production is enabled before excess makers are disabled when resources allow; scarce fuel changes that order to avoid overcommitment. The reserve remains an input to travel, while existing map, boss and collection priorities remain intact.

The original live inventory selected the limiting maker after activation. Three native reads and a positive applied receipt showed it enabled, with the excess makers off; the actual game display agreed. Harvested output and a later natural stock-boundary switch were not yet observed. Source rollback preserves current progress and uncertain-action receipts rather than rewinding game state.


## Retain evidence rather than completed workers

Finite workers require durable proof, not unlimited retained processes. Exact retirement after archived closure preserved qualification while eliminating accumulation at its producer. [Retrospective](FINITE-WORKER-LIFECYCLE.md).

## Confirm map rewards before accepting another invitation

An existing private mapping worker could accept saved-team invitations but could not collect rewards after completion. A separate reward actor now requires explicit first-party completion and the signed-in hunter's participation, rechecks that state immediately before a fixed claim request, and writes durable intent before submission. Inactive status alone is insufficient. The feature neither opens another map nor opens the awarded chest.

A successful acknowledgment plus fresh membership removal confirms a claim. Unknown outcomes are held across restart; known rejected or discarded no-effect attempts have a guarded retry delay. Claim processing precedes invitation processing even with an empty teammate list. A confirmed claim returns that tick so a later fresh poll can apply the existing teammate-only invitation rule.

Live qualification exposed a scheduling defect: frequent game reads could cause every scan to skip a busy browser lock. The enabled flag and parent timer advanced while the reward actor never ran. The worker was corrected to queue fairly, with regressions for manual invalidation while queued. A natural later scan then ran and correctly left the active map unclaimed. The first eligible reward claim remained unobserved and is not inferred from fixture success.


## Retire filesystem scratch after verified use

Stopping or removing a worker does not retire its filesystem scratch. Reference-aware namespace cleanup and post-terminal alias retirement preserved payloads and moved uncertain recovery outside exported content folders. [Retrospective](REPAIR-SCRATCH-RETIREMENT.md).


## Separate playback copies from retained source data

Successful import can leave a separate source copy on fast storage. Full-content and ownership checks, explicit discard choices and exact transfer accounting reclaimed redundant data while keeping installed library files and pending work intact. [Retrospective](STORAGE-RECLAMATION.md).

## Follow a confirmed reward with explicit next-step buttons

A private game assistant already claimed completed treasure-map rewards but did not notify its owner. A durable messaging outbox now consumes positively acknowledged claim receipts and offers two inline actions: open one new map, then invite the saved team. Already claimed historical maps form an activation baseline, so deployment does not broadcast old completions. Pending pairing, delivery intent, confirmed delivery and uncertain delivery remain distinct.

Button authorization is bound to the paired owner, original private conversation, bot and exact notification message. Fresh account, membership and ownership checks precede the existing guarded actor. Invitation applies only to the map positively opened by that notification. Per-button intent survives repeated taps and restart independently of incoming update identifiers; uncertain sends or effects are never silently replayed.

Live qualification proved that the installed scanner advances and excludes historical receipts. The next new completion and real client button effects remain explicitly unobserved; fixture coverage is not described as end-to-end delivery.

## Edit one canonical team roster from private messaging

A private assistant gained show, replace, add, remove and explicit-clear commands for the same team roster used by its dashboard, invitations and trusted automatic acceptance. Strict numeric identities, bounded list size, stale-revision rejection and pending-action invalidation keep conversational edits consistent with the existing controls. A private preimage and command intent precede changed saves; duplicate updates and uncertain replies cannot repeat an edit.

The owner then requested readable in-game names beside identities. Bounded first-party lookups resolve display names without making them authorization data. Unknown names are labelled unavailable; a successful roster save remains confirmed if name lookup fails. Changed rosters are not displayed with stale lookup results. No cache or additional action endpoint was introduced.

An unrelated status defect was reported and explicitly approved before repair. A previous broad replacement had corrupted a dictionary key in a branch with an existing action result. A targeted regression reproduced the failure before the one-line fix. Natural owner commands later confirmed both status and named roster delivery; changed-list mutations remain fixture-qualified.

## Place the next explicit action beneath its confirmed result

A mapping assistant initially put both open and invite buttons on the completion notice, leaving the opened-map instruction without its next action. The flow now attaches invite to the confirmed open result and an optional rarity-upgrade button to the invitation result, including individual invitation outcomes. Each button is bound to its source reply, paired owner and exact map. A separate upgrade actor uses fresh server eligibility, durable per-map intent and a positive response plus observed rarity change; uncertain effects are held rather than replayed. No upgrade purchase or automatic resource spending was introduced.

An owner correction sharpened the migration: existing successful invitations should expose the next control without asking for another invite interaction. A one-time result-based follow-up does that without calling an invitation or upgrade actor. Native delivery was verified; an initial owner upgrade click was safely stopped when manual control changed before dispatch. A later explicit click succeeded: one applied receipt with a positive acknowledgment and an independent same-map rarity read confirmed the upgrade. Both outcomes are retained.

## Honor extension removal across automatic browser recovery

A copied browser helper kept returning after manual removal because startup loaded every surviving copied manifest. The owner had previously retained that helper, then explicitly rejected it; the historical retention rule was marked superseded. The loader now uninstalls only the removed identity or exact name and skips future copies, while its verified source bundle is quarantined outside the active loader. Uninstall failure is not hidden. Two real browser starts confirmed absence while retained extensions, running automation and authentication survived. Sync was not established as the cause.

## Keep invitation effects separate from map-panel cleanup

A mapping assistant could process invitations but leave the game's map panel open afterward. The owner-requested immediate panel close was verified on the real display. The persistent invitation path now runs a targeted cleanup step in a finalizer, including already-invited and uncertain-result paths. It invokes only the native map controller when account, map, document and manual authority still match, with no puzzle or competing dialog. A bounded check also handles a slightly delayed panel render.

Cleanup outcome is recorded separately from the invitation result. Failure to close adds a truthful warning and never reclassifies or repeats a material invitation. Manual activity or changed identity skips dismissal. The change does not leave maps, hide unrelated dialogs or alter other controls. Candidate and installed browser fixtures qualified the automatic path; the next natural invitation event was not forced.

## Prefer owned stock without resetting the rest of a loadout

A seasonal equipment controller previously selected one fixed charm per phase and stopped checking after setup was fulfilled. An explicit owner preference introduced a higher-priority owned charm, including the boss phase, while keeping another location's rules unchanged. Selection now uses positive inventory, phase-specific fallbacks and a final native inventory check before submission. Ambiguous or unknown preferred stock blocks a stale fallback rather than being treated as zero.

Handled phases continue bounded stock checks, with a newly observed depletion triggering a prompt check without causing inventory polling every tick. Availability changes target the charm only and preserve manual changes to other equipment. Every new gear intent receives a fresh confirmation identity; an older settled uncertainty cannot confirm a later action. Only a positively known pre-dispatch discard can replan, while uncertain submissions remain held.

The live normal phase showed the preferred charm equipped through a charm-only receipt, with weapon and base unchanged. Future natural depletion and boss transitions remained fixture-qualified rather than being forced. Earlier fixed-charm and one-time-only lessons were explicitly marked superseded.


## Bounded memory for long-lived history

A wildcard scan allocated the entire history directory before selecting a small result. Streaming filtering corrected the memory scaling without increasing the service ceiling or erasing evidence. [Retrospective](MONITOR-HISTORY-MEMORY.md).

## Change a seasonal weapon rule without resetting other equipment

An owner chose a new weapon for ordinary seasonal encounters while retaining the separate boss loadout and owned-charm priority. The controller now corrects the ordinary weapon inside already-handled phases, targeting only the necessary slots and preserving manual base choices. Fresh native inventory must identify one exact owned item; unknown or ambiguous stock cannot authorize input. Existing quiet hours, direct-control holds and uncertain-action protections remain.

The first live qualification exposed a canonical-name suffix absent from the request. The exact-name gate withheld input rather than guessing; the actual game name was then used in policy and native fixtures. A repeated live read confirmed the canonical weapon already equipped, positive ownership, preserved base and preferred charm, and a fulfilled controller. This proves live recognition and no redundant arm, rather than attributing an unobserved weapon change to deployment. Future boss transitions remain fixture-qualified.

## Prioritize the last location without mistaking filtered counts for the whole map

A seasonal route planner originally waited until an entire shared treasure map had only one or two uncaught goals. The owner added another trigger: pursue a map confined to one location even with more goals remaining. The reader now derives a unique-location proof from every remaining goal before filtering to supported areas. Unknown, unassigned, outside-area or multi-area goals cannot produce a false proof.

The proof participates in the existing map-content digest and fresh native travel checks. The previous whole-map threshold remains available for other maps; ammunition, accessibility, exposed bosses, essential golem supplies and manual authority retain precedence. Compact and expanded map summaries explain the added trigger without adding controls. A real four-goal map supplied the live positive case, and the planner traveled to its one eligible location.

## Qualify cleanup against the actual native window

A prior post-invitation cleanup was fixture-qualified but had not been observed on a real invitation. The next owner report exposed a failed cleanup receipt even though the invitations succeeded. The old test simulated a controller call removing the entire map, while the real controller managed a separate dialog and left the full overlay visible. The repair uses the actual native full-map close control, scoped to the matching map and verified as the topmost control.

Invitation outcomes remain independent from window cleanup. Read-only inspection and a narrowly bound local recovery path allowed the existing successful invitation to be checked without resending it. Positive confirmation comes from the actual overlay disappearing, with map membership and earlier material receipts preserved. A panel that reopens before the final check cannot inherit an earlier closed result. The original fixture-only claim is explicitly superseded by measured native-window evidence.

## Add remote refresh without replaying browser actions

The owner wanted a chat command equivalent to refreshing the displayed game tab. The fixed command router now accepts the plain command and its slash form, passes the same private sender, pairing and message-age gates as existing controls, and records an action intent before one bounded reload. Duplicate or interrupted updates cannot replay the refresh.

The reload targets only the one signed-in game tab in the owned browser. It invalidates pending automatic input, shares the browser lock, checks context identity and waits for a fresh signed-in document. It neither opens a closed browser nor changes hunt preferences. The shared handler was exercised on the actual game and a fresh document identity confirmed the reload while hunt state and settings stayed intact. An unsolicited external test reply was not sent.

### Owner-confirmed remote-refresh delivery

After installation, the owner sent the new refresh command and confirmed both the reload and reply. The matching durable command record completed with a sent reply after the earlier shared-handler check. This closes the previously unobserved natural command transport boundary without an agent-generated test message.

## Replace stock balancing with the owner's production objective

A seasonal planner previously enabled only the lowest-stock part producer, normalized by the assembly recipe. The owner then requested simultaneous production. The narrow policy change now keeps all three producers enabled whenever owned fuel can fund them, with a deterministic affordable subset for scarce fuel and no activation at zero stock. Other travel, boss, assembly and manual-control rules remain unchanged.

Regression expectations for the earlier optimization were explicitly superseded. A fresh native observation confirmed all three producers enabled and a positive applied receipt for the final switch, without forcing a hunt. Settings and running hunt intent were preserved. The change required only the isolated application to restart; dependency, resource-headroom and serving-health checks protected the separate continuously required assistant path. No host service-manager reload, model, network or accelerator operation was used.

## Remove stale inventory before recovering a rejected equipment change

A seasonal equipment planner attempted to equip a depleted preferred charm because its inventory helper merged newly returned rows while retaining omitted cached rows. A forced refresh therefore still reported old stock. The fix obtains a validated authoritative snapshot before replacing only the affected cache classification. Failed reads preserve the prior cache and cannot establish absence.

A narrowly matched native missing-item dialog can close through its own Close control. A previously rejected preferred-charm-only action may recover after fresh stock confirms absence, using the existing phase fallback. Uncertain actions, other dialogs and mixed equipment requests remain held. No general retry or blanket dialog dismissal was added.

## Remove an automation level ceiling without bypassing game rules

An owner requested unlimited seasonal companion upgrades after a saved finite cap stopped progression. Both upgrade selection paths and the exposed controls required finite numeric values. A backward-compatible explicit zero value now means no automation-imposed level ceiling, while existing finite values remain available. The planner still requires current game permission, a positive exact cost, and enough owned upgrade supplies.

The existing settings screen and messaging controls display the meaning plainly. The owner preference was saved through the revision-checked application interface, preserving other preferences and running hunt intent. A natural planner observation confirmed the new setting; no upgrade was forced or level gain claimed when the game did not permit one.

## Change a boss loadout without replaying old equipment requests

An owner replaced a boss-specific weapon and charm while keeping the normal seasonal loadout. Changing the desired item list alone would have left an already-settled old setup untouched or made historical equipment receipts unreadable. The new preset therefore versions only its equipment context. Settled older episodes can transition once to the new setup, while uncertain requests remain held until their existing outcome can be established.

Historical item names are accepted only when reading receipts; new equipment dispatch accepts only the current exact preset. The boss uses the newly requested charm even when the normal preferred charm is stocked. Missing stock causes a truthful wait instead of partial equipment changes or an old fallback. The normal seasonal priority remains intact.

## Leave an exhausted area without replaying an uncertain toggle

A seasonal game workflow remained in an area with no ammunition because an earlier resource-toggle request had an uncertain outcome. The prior recovery covered uncertain companion actions but stopped at this different action class. The fix adds an independently recorded travel-only escape under fresh area, ammunition, boss and authority checks. It preserves the original uncertain request and prohibits every further fuel mutation while unrelated work continues. An uncertain travel or fuel operation still blocks another exit; only disjoint resource operations may coexist.

The live character left for a productive area, the exit was recorded as applied, and the original toggle record remained byte-identical. The resource flag was still on. This distinction matters: confirming the safe exit does not prove the earlier request succeeded. No toggle was blindly repeated.

## Keep planning and dispatch aligned across three preference tiers

The owner separately inserted an intermediate charm between the existing preferred and final fallback tiers. Both planning and the final native dispatch now scan the same ordered choices, rejecting unknown higher-priority stock rather than treating it as empty. New intermediate stock can replace a managed lower tier, while unrelated manual equipment choices retain their existing boundary. The separate boss preset is unchanged. Fresh live inventory showed the first tier empty, and an exact charm-only fulfilled effect confirmed the intermediate choice equipped without changing the weapon or base.

## Separate an unsent preflight from an uncertain action

A trusted invitation stalled behind an uncertain join record. Inspection found two recoverability gaps: an exception in a read-only ownership check could be labeled as a sent join, and the watcher never reconciled a later positive membership. The historical record did not prove which failure caused the stall. An explicitly approved single native retry joined the intended team, and the map window was closed.

The correction tracks the material dispatch boundary. Only attempts positively known to be unsent can retry on normal watcher checks, with a small durable limit and preserved attempt history. Unknown actions and legacy records without proof remain held. A fresh check of the same account and exact active map can settle current membership without repeating a join or claiming which old request caused it.

## Recover an interrupted exit from a depleted area

A game assistant chose the right destination but stopped when it could not confirm arrival. A separate travel route was missing from its response checks. The available evidence could not establish why that particular move failed. A manual trip restored progress. The owner then authorized one automatic retry limited to free exits from an empty area with an intact shield. The controller checks the actual travel response and records its recovery allowance before refreshing. It rechecks the account, season, supplies, shield and intended destination before acting. Spending and resource switches stay outside this exception.

## Treat an empty resource as a location constraint

A seasonal assistant moved six times between a workshop and a supply area. A missing resource at a third location was being interpreted as an instruction to leave the workshop. The planner now excludes the depleted objective and evaluates the remaining priorities. Ordinary travel and recovery share the same destination rules. Temporary map uncertainty preserves a productive location.

## When a failed read looked like a lost invitation

A button reported an uncertain invitation and a typed command fell silent. Both stopped before dispatch. The assistant now retries a failed read once and distinguishes an unsent invitation from one whose outcome is unknown. Only a fresh user action can start a new attempt.

## Arrival needs its own resource check

An unconfirmed switch left a consumable active after travel. The assistant had protected against duplicate clicks but carried that hold into a different location. A confirmed trip and two consistent readings now allow a new decision under the destination rules. The attempt is recorded before acting.

### The delay after completion

A transfer could finish quickly and then wait behind many older items for inspection. Sorting everything newest first would create the opposite problem on a busy day. Older work could wait indefinitely.

I tried alternating between recent arrivals and the entire queue. Each list remembered where it had stopped. When there were no recent arrivals, the full queue kept moving. Every item still had to pass the same checks before anyone could use it.

## Updating an active fallback

An ordered preference changed while the previous selection was still available. The controller had already recorded the setup as complete. It needed to recognize the retired choice and reconsider that one field without disturbing the rest of the setup.

## Recovering a cancelled action

A changing interface could invalidate a control just before activation. The safety check stopped the click, but the controller waited indefinitely for new information. A limited number of fresh checks now gives the workflow a way to recover even when the screen stays unchanged.

## A product change across two controls

A dashboard and a chat command shared a purchase workflow. Changing the label alone would have left both controls buying the previous item. The updated workflow checks the catalog identity, the inventory change and the resulting item together. An unavailable listing stops the purchase.
