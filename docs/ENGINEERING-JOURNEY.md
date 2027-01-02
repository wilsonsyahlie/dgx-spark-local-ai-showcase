# Engineering journey

## 2026-12-06 — Use visible print evidence before asking for a retake

A clear-photo refusal led to a second experiment with aligned catalog regions and negative controls. [What changed and what it qualified](RAW-PHOTO-DECISION-EVIDENCE.md#recognizing-when-the-first-photo-is-sufficient).


## 2026-12-06 — Confirm the print when a photograph is ambiguous

A local photo trial separated retrieval, exact confirmation, and pricing. It also removed the right reference in paired tests to measure whether the system would refrain from choosing. [Design and test limits](RAW-PHOTO-DECISION-EVIDENCE.md).


## 2026-11-15 — Owner-directed rollback after the first real control attempt

The owner withdrew an experimental AI game-goal controller after its first real start paused on an unconfirmed setup change. A zero spending limit had triggered cleanup rather than a clear pre-start validation error. The native-control fixture encoded the expected behavior and did not establish compatibility with the actual game. Subsequent owner feedback also exposed irrelevant inventory choices, a raw internal status dump, and a keyboard refresh blocked by the new read-only control boundary.

The prior timer-based application and interactive viewer were restored from verified source predecessors. Current account/profile data, installed extensions, saved limits, accounting and review receipts were preserved; experimental source was archived and its routes removed. A shutdown-hook review found that even an inactive completed task could trigger cleanup. Closing the dedicated browser before stopping the old service prevented another setup action during rollback.

The corrective lesson is broader than adding more synthetic tests: qualify the real native contract before enabling production controls, validate budgets before changing equipment, test domain relevance and understandable recovery instructions, and exercise every toolbar action in each ownership mode. Manual control should suspend automation without changing the owner's gear, and observed changes need fresh comparison before any explicit resume. That follow-up design was not implemented after cancellation.

Rollback checks proved predecessor hashes, preserved current authority, retired routes, retained profile/extensions, and isolated native input plus a new-document refresh. No additional real hunt was forced. Earlier goal-controller and picker milestones are historical experiments, superseded by this rollback rather than current active features.


## 2026-11-15 — An inventory picker must reflect the task, not the entire account

The owner found unrelated region-specific consumables mixed into a game-goal picker, with traps and bases combined. Earlier tests proved layout fit and interaction safety but did not prove the choices were useful. The correction separates cheese, charms, traps and bases, with local supplies in their own section, and filters stable item types for the supported location.

A fresh location value is kept separate from the inventory cache's origin. Missing, mismatched or unsupported location data clears the displayed choices and blocks a stale save. Existing eligible selections retain their limits; excluded saved selections are counted and removed only on an explicit save. No strategy, spending authority or model behavior was changed.

Tests now include wrong-location examples, category membership, preserved limits, newer edits during a save, travel invalidation, failed inspection and retry, refresh, and narrow screens. Read-only deployed interface checks passed. Actual travel and consuming gameplay were not performed. The lesson is to test domain relevance alongside layout and generic interaction checks.


## 2026-11-15 — Saved instructions guide local AI without granting spending authority

A game controller previously sounded a timer-triggered horn. The requested extension lets its owner set a resource goal, write decision instructions, and select permitted consumables with spending caps and inventory reserves. The owner corrected an initial interpretation: manually authored rules should guide the model, rather than replace it with a deterministic strategy.

The local model chooses from typed candidate actions. Separate policy code derives actual costs, checks ownership and fresh state, and records an intent before an effect. Resuming preserves the same target and spending totals; resetting limits requires an explicit new goal. Interrupted effects retain reservations and are never replayed. An explicit reconciliation can charge the maximum reserved amount without pretending the outcome was observed.

Review caught cap renewal on resume, resource-consuming equipment omitted from costs, exhausted items still being armed, observations mixed across asynchronous inventory reads, a missing recovery path, and stale settings responses overwriting newer edits. The fixes added qualified equipment, one-unit affordability gates, observation seals, conservative reconciliation and edit-version checks. A legacy horn hold remains uncertain until acknowledgement, and active goal views cannot send manual input.

Isolated tests covered budget boundaries, cancellation, restart recovery, strict APIs, ownership, phone layouts, optional resource controls and a real local-model decision driving a fixture browser through a hunt, durable accounting and completion. Read-only deployed state and goal-interface rendering passed. Deployment remains off with no saved resource authority. Actual consuming gameplay and the first owner-configured natural cycle remain unverified; server and friend activity remain outside the controller's spending guarantee.


## 2026-11-15 — Distinguish a configured cutoff from a hardware rating

An owner questioned a model shutdown attributed to a temperature limit. The measured cause was a software supervisor policy, rather than an established hardware maximum. The owner selected a replacement threshold. A narrow change updated the shared startup and runtime check while retaining the unrelated resource and identity protections.

Boundary tests covered below, at and above the cutoff, NaN and positive-infinity readings, and unchanged memory and disk rejection. Activation used the normal service lifecycle rather than bypassing cleanup to preserve a loaded engine. The first restart encountered an occupied-port bind failure before creating an engine. After the port cleared and an exclusive bind check passed, one normal start retry was used; lifecycle code was left unchanged. No deliberate heating or hardware-limit change was performed. The restart did not capture active-inference metrics beforehand, so an idle boundary remains unproven. The prevention lesson is to name policies accurately and capture workload state before future restarts.


## September 2026 — A local voice interface crossed the browser boundary

The next saved idea was a private conversation with the machine by voice.
It combined local transcription, an already protected language-model path and
incremental local speech synthesis behind an authenticated browser session.
Microphone capture begins on a user action. End releases capture; Interrupt
discards old playback and cancels the current turn while leaving the
microphone ready for the next turn. Conversation did not gain
general command authority or a cloud fallback.

The important correction came from failure testing. A native speech process
rejected an argument shape that ordinary service syntax checks had accepted.
Later, an injected failure while closing transcription showed that cleanup
could skip cancelling the active model turn. Both defects were corrected at
their respective boundaries and retested. A real synthetic-audio loop then
transcribed a question, generated a local answer and emitted spoken audio;
interruption suppressed stale output and a fresh turn succeeded.

The browser path needed its own proof. A real Chrome microphone fixture sent
captured audio through the authenticated page and played a returned answer;
End released the microphone and audio context. A bounded fallback handled a
browser audio-worklet stall. This establishes the tested browser path with
fixture audio, not physical microphone acoustics or subjective listening
quality. Final review found a send-failure loop that could skip microphone
cleanup under backpressure. Invalidating the session before terminal notice
and guaranteeing cleanup fixed it; focused browser cases passed on the final
served script. The full speech fixture preceded that narrow correction. A
natural local scheduled task separately produced a durable
suppressed-delivery result with no external send. See the
[voice case study](case-studies/local-voice-interruption.md).

## September 2026 — The voice page returned to Home's visual language

The owner rejected the first voice skin's warm green treatment and small text
as inconsistent with Spark Home's cooler gray and blue design. A narrow
stylesheet revision brought the light palette and locally loaded Inter type
into line with Home. Authenticated desktop and browser views at phone widths matched Home's
measured background, text, font and heading weight, with no page errors or
horizontal overflow. Focus, error, motion-preference and control-size checks
passed. The speech and private-session code was unchanged; this visual pass
does not qualify dark-theme preference synchronization or repeat the voice
loop.

## A model is available only after the interface can use it

An official 70B assistant was added to a local web-chat catalog using the publisher's
Q4_K_M artifact. The original-precision release was unnecessary for this interactive
lane, while the quantized build offered a practical quality and memory tradeoff. Its
metadata advertises a 128K context maximum, but the user-facing alias sets 32K explicitly
so a metadata ceiling does not become an accidental runtime commitment.

The qualification crossed every boundary that could otherwise create a false success.
The runtime verified the downloaded artifact digest, model inspection proved the expected
architecture, quantization, chat template, stop tokens, and context policy, the web
interface's authenticated catalog discovered the alias, and a chat sent through that same
interface returned the exact canary at 5.37 output tokens per second. Another large model
was stopped only after its own metrics proved it idle, and it remained stopped because
co-residency had not been qualified.

The broader lesson is that downloaded weights are only inventory. Availability requires
identity, integrity, resource policy, catalog discovery, and live user-path behavior to
agree. Full-context load, concurrency, and long-duration stability remain open evidence.

The first live user greeting revealed another layer: the alias could generate text, but
its prompt-only template made the runtime advertise no tool capability. A tool-aware web
request was rejected before the model saw it. A current ChatML tool template was tested
on a temporary alias, first proving that ordinary chat did not invent tool calls and then
that an explicit request became a parsed structured call. The visible alias changed only
after both paths passed through the authenticated web endpoint. Capability metadata and
prompt rendering are therefore part of deployment, not cosmetic model-card details.

One last ambiguity remained: the raw acquisition tag was still listed beside the repaired
alias and retained its prompt-only behavior. Removing only that manifest left the shared
weights and resident alias intact, reduced the interface to one working choice, and avoided
a reload. A source identifier useful during installation can become a product defect when
it remains selectable after a policy alias takes ownership of the user experience.

## A monitoring page must be designed against its own confident zero

A read-only health cockpit was added to answer whether the machine is healthy without
opening a terminal, reachable only from the private mesh network, and deliberately
unable to start, stop, or restart anything. The interesting part was not the panels; it
was making the page incapable of lying.

The first start crash-looped with no listener at all, because a threading server class
was imported under a name this Python version does not export, so the process died on
import while the supervisor cheerfully restarted it. That failure was easy to find.
Three later ones were worse, because they returned valid data that was wrong: timer
columns read by fixed token position reported zero timers on a host with eighteen, since
each date cell expands to four tokens; peer liveness was tested for a self-marker the
chosen output mode never prints, so every device read offline while the cockpit was
itself being served over that network; and a temperature unit guess mis-scaled a
millidegree reading into an implausible value that its own plausibility check discarded.

The most instructive failure was in the interface. Degradation guards tested for an
explicit null, but a probe that omits a key yields an absent value, which passes that
test and then throws when formatted. Panels were rendered in sequence inside a single
guarded block, so a throw in one renderer aborted every later renderer: one degraded
section could blank most of the page while the network request still reported success.
The fix made null and absent equivalent to the renderer, and made it impossible for a
panel to render blank at all, because a blank panel reads as "nothing to report" exactly
like a zero does.

Verification is headless on both sides: a pure-data harness forces every probe to fail
and asserts nothing comes back as a fabricated zero, and a sandboxed run of the real page
script renders the live payload, an all-unknown payload, and one carrying hostile text,
asserting every panel renders each time and that markup survives only as escaped text.
The layout itself has still never been seen in a browser, and the panels inherit the
output shapes of the host commands they read, so a column change degrades a panel to a
reported failure rather than an invention.


## Work-only ingestion recovered from admission debt

A local work-document pipeline became unable to resume after ambiguous inference leases
accumulated. The first important distinction was policy: the admission authority was
deliberately operator-managed, but the ingest controller independently applied an
automatic-capacity interpretation. Most reservations also came from metadata traffic or
failed connections rather than useful inference.

The repair moved protected admission until after transport establishment, replaced route
prefix exemptions with exact method-and-path matching, and made Resume consume the live
authority policy. Unknown policy evidence still fails closed, and any request sent to the
model remains quarantined until completion or exact cancellation is proved. Recovery used
authenticated, exact reconciliation only after independent idle evidence.

Focused tests exercised refusal, resets, disconnects, exact routing, policy mismatch, and
unavailable authority. The deployed workflow then advanced only the work scope while
personal scopes stayed paused. The retained limit matters: genuinely ambiguous work can
still create debt, so recovery remains proof-gated rather than automatic.

This chronology reconstructs the genuine milestone sequence from the private project
record. It is intentionally more candid than a feature list: rejected approaches,
rollbacks, and incomplete evidence remain visible.

## September 9 retrospective — a selector is a consistency contract

A local coding-model picker showed fewer choices than the model controller had already
accepted. The models were present and had passed the controller's concrete compatibility
checks, but two downstream discovery layers maintained their own shorter lists and treated
provenance as eligibility. No catalog-visible artifact failure explained the omission; the
views of the inventory had drifted apart.

The repair aligned the controller, routing layer, and client catalog to one exact set, then
restarted only the affected discovery path. Source validation, uniqueness checks, live router
inventory, and a fresh client catalog all agreed on eleven visible choices. The running model,
resource policy, and separate local and subscription-backed profiles were left unchanged.

This proves that the choices can be discovered, not that every model is qualified for every
agent workload. The newly visible entries were not force-loaded during the repair. The lasting
lesson is to test selector completeness as set equality and reserve runtime claims for separate
load, inference, and tool-use evidence.

## September 9 retrospective — a universe that can be recovered

A three-dimensional orbital sandbox let the user edit celestial bodies, control time, revisit recorded states, and keep separate named universes. Its scientific boundary stayed explicit: Newtonian gravity drove motion, physical radii controlled contact, and enlarged display sizes only made objects visible. Black-hole effects were limited approximations, with unsupported conditions stopped visibly.

The subtle engineering problem was continuity. Physics work, autosave, rewind, an inspector, and a second browser tab could disagree about which state should survive. Transactional revision checks prevented stale overwrites, save acknowledgements waited for commit, and recoverable removal rejected late writes. Review caught a removal recovery trap, a history index that could shift at its cap, and an editor that could restore stale coordinates after the simulation advanced. Tests verified the corrected action boundaries.

Thirty-nine focused tests and ten browser scenarios covered numerical behavior, failed writes, corruption, competing tabs, duplicate actions, rewind, refresh, and phone-width controls. The served artifact and restart path were verified separately. Browser data remained a local collection rather than a backup or synchronization service; finite history was not unlimited time travel, and illustrative lensing was not general relativity. Automated checks did not establish performance on a physical gaming desktop.

## September 8 retrospective — stop means no further action

Verification challenges later gained a durable human handoff. The system stops
automation and lets a person interact only with a recognized challenge region;
it neither solves nor bypasses challenges. Review found that persistence alone
could deadlock recovery when the browser was gone. Separate recovery and clearance
actions resolved that gap without automatically resuming work. Twenty tests
covered bounded input, stale requests, cancellation, restart and small-screen
interaction. Deployment was exercised with a local simulated challenge, not a
real provider challenge or a purchase. Unknown challenge types remain paused;
heuristic detection and manual interaction are not universal CAPTCHA support.

A later timing adjustment reinforced a reporting distinction: a configured pause
after a check is not the same as measured refresh cadence. The setting was verified
in the running process without starting purchase-capable monitoring. Challenge
handling remained an explicitly unfinished capability.

A later authorized checkout rehearsal revealed the opposite error: "almost sold
out" was rejected as actual unavailability. Testing the available path corrected
this conservative false negative. The rehearsal reached the payment-selection
stage and observed the final-order control without activating it. A nonnative
control needed an inspection-only reporting fallback; actual submission logic
was not broadened. Eight tests passed, but neither a reported enabled state nor
this rehearsal proves that an order would succeed. No order or payment was sent.

A browser-automation experiment exposed two mistaken assumptions: a visible
container was treated as an actionable purchase control, and a stop flag was
treated as cancellation even while the routine continued. The repair checked
the actual control, bound the click to its validated element, and awaited task
cancellation. An unavailable product was subsequently rejected without purchase.

The deeper lesson was outcome truthfulness. Uncertainty must be recorded before
an external action, survive restart, and prevent automatic replay. Review caught
a recovery path that incorrectly converted unknown into failed. Seven isolated
tests covered unavailable controls, stale elements, cancellation boundaries,
malformed receipts, and restart recovery. Desktop and phone refresh checks
confirmed the stopped display. These are safety checks, not proof of successful
real checkout: no purchase test was performed, URL aliases were not deduplicated,
and already-dispatched actions could not be undone. Conservative availability
checks could still produce false negatives.

## 1. Establish a local inference baseline

The first objective was a stable local language-model endpoint with enough context for
agent work. Measurements covered model residency, available memory, prompt/decode
throughput, concurrency, and real generation—not only process health. A stable logical
model identity was introduced so downstream tools did not depend on a physical model
name.

## 2. Replace fragile sandbox assumptions with explicit boundaries

An earlier sealed environment could quarantine itself after ordinary configuration
changes. The replacement used an isolated agent service with explicit mounts. This kept
the operating-system boundary while making writable and read-only locations visible and
auditable. A migration incident also exposed a cloud-provider default, leading to an
explicit zero-cloud inference check after installation and restart.

## 3. Introduce shared resource admission

Conversation, image/video generation, transcription, and background analysis initially
behaved like separate products. On unified memory they were one resource problem. A
cross-service admission mechanism and named operating modes were added. Later failures
showed that locks alone were insufficient: model phase boundaries needed explicit unload
and final cleanup.

## 4. Build an operator control plane

The project added a private dashboard for service state, workload modes, queues, model
experiments, and narrowly scoped actions. UI verification expanded beyond the happy path
to loading, retry, stale responses, repeat actions, restart recovery, and phone-sized
layouts. Broad shell access was rejected in favour of allowlisted operations and
one-use confirmations.

## 5. Add retrieval with evidence and scope separation

Local ingestion grew from basic document search into separate personal and work scopes,
read-only source cataloguing, OCR/vision extraction, embeddings, and evidence-grounded
answers. Retrieval and citation validation were made independent of model confidence.
Background reading was changed to yield structurally to foreground work.

## 6. Make background work durable and truthful

Research and media workflows gained persisted state, checkpoints, run receipts, artifact
validation, and delivery outcomes. The project stopped treating a successful launcher,
HTTP acceptance, or queue entry as completion. Natural schedule runs became part of
verification whenever scheduling behaviour changed.

## 7. Evaluate specialised and replacement models

Several routing and model-promotion experiments were measured against coding, tool use,
context, protocols, latency, memory, and live behaviour. Specialist routing exposed
context-loss and handback-boundary problems and was retired after its lessons were
captured. A later single-model candidate passed broad qualification but failed a corrected
multi-turn interaction, so the system rolled back rather than normalize weaker behaviour.

## 8. Formalise the reliability program

Repeated investigations revealed a common failure class: success claimed from indirect
evidence. The final engineering standard requires reproduction, backup, rollback, layered
tests, live user-path evidence, and a requirement-by-requirement completion record. Known
limits remain explicit instead of being hidden behind a green summary.

## 9. Optimise an optional local accelerator by completed work

A large selected knowledge backlog made an attached desktop GPU look underused. The
first hypothesis was insufficient worker concurrency. A controlled experiment added two
workers, but two matched windows averaged only 2.6% more completed files, so the prior
topology was restored.

Stage-level evidence showed that every file eventually converged on embedding work on
the primary workstation. The retained design moved only Personal-scope embedding batches
to the already-local accelerator while keeping orchestration, scope enforcement, semantic
index mutation, memory admission, and pause controls on the primary machine. Non-Personal
private scopes remained structurally local.

In a matched two-minute comparison, completed files increased from 22 to 64—about 191%.
A separate one-minute hardware sample averaged 74.4% accelerator utilization and peaked
at 99% while retaining memory headroom. Compatibility checks compared embedding
dimensions, cosine agreement, and retrieval rankings. Negative tests rejected malformed
vectors before index mutation, and remote failure yielded instead of falling back to a
second device. Browser tests also covered watched-folder filtering, Select all, stale
responses, retry, duplicate submits, independent result scrolling, and 390/320-pixel
layouts.

These measurements describe one large, media-heavy backlog. Accelerator utilization is
workload-shaped, and the separate hardware sample does not promise constant utilization
or the same throughput gain for different file mixes.

## 10. Isolate fail-closed inference debt from Knowledge

A later status alert showed that healthy accelerator endpoints did not guarantee the
pipeline could consume their results. Interactive model proxies had timed out while
detached backend computations stopped making progress. The proxies correctly preserved
ambiguous reservations, but repeated quarantine debt could exhaust the shared
admission pool and prevent Knowledge from entering its own phase.

Recovery first paused and drained the affected lanes. Backend running/waiting state,
client absence, and forward-progress counters were measured before an explicitly
approved local restart. Only then did the authority's own idle probe reconcile the
exact quarantined reservations. No persistent state was edited directly.

The retained prevention added a narrower primary-request capacity alongside shared GPU
capacity. The ceiling preserves the Knowledge background reserve and a safety margin, so
active or quarantined interactive requests cannot recreate this cross-profile starvation.
Unproven automatic restart and release were deliberately rejected: a full interactive
quarantine may deny new chats until reviewed, but this failure class cannot starve
Knowledge. The status component also moved to the authority's live policy and now distinguishes an
already-admitted background phase from capacity for an additional phase.

The follow-up addressed the timed-out request lifecycle directly. The proxy now assigns
an exact backend identity, watches downstream EOF even while blocked before response
headers or between stream chunks, and asks a private authenticated control to abort only
that request. It releases admission only after the backend confirms the request existed
and disappeared. Live streaming and pre-header disconnect tests returned both engine and
admission state to idle without restart. Failed or unprovable abort still quarantines,
with the capacity ceiling retained as a second containment layer.

## 11. Turn a delivered web briefing into an evidence-gated scout

A recurring local-agent workflow was added to search public sources for professional
opportunities matching a bounded profile. It used a staggered morning schedule,
local-only inference, continuity for repeat detection, a separate owner-selected
delivery destination, and explicit prohibitions on applications, outreach, private-data
disclosure, and fabricated requirements.

The owner authorised an immediate qualification run. It completed and delivered in
about three minutes, but opening the artifact exposed the real defect: useful leads were
mixed with stale or search-snippet-only listings and one clearly low-fit role from an
unrelated domain. A green scheduler and delivered receipt had proved transport, not
recommendation quality.

The first prompt correction added fit, recency, and live-page gates. Independent review
still rejected it because the separation remained advisory. The retained design forces
every candidate into exactly one mutually exclusive state: verified match, unverified
lead, or excluded. Only verified roles may be scored in the main list; unverified leads
are visibly separate and capped; low-fit, stale, closed, and domain-mismatched candidates
never appear. Repeated roles must be reopened and reverified on every run.

The final contract passed review, preserved unrelated active work, and retained the next
anchored run. The owner waived waiting for the first natural trigger. Therefore the
manual run proves only the agent and delivery path: it does not prove scheduled firing,
and it does not prove the corrected prompt's next report. Both remain explicit limits.
Rollback requires removing the isolated schedule and restoring the backed-up scheduler
state; neither the separate briefing nor the active Knowledge workload needs to change.

## 12. Separate meeting records from senior summaries without inventing substance

A local writing skill originally treated meeting work mainly as action extraction. It
did not clearly distinguish a governance record from the shorter summary a senior reader
may want, and its generic language encouraged polished but unsupported implications.

The retained design defines two modes. Detailed notes may carry supplied meeting context,
participants, discussion, decisions, and assigned actions. A senior email or chat summary
uses plain topic headings, only as many bullets as the source supports, and one consolidated
action list. Missing owners and dates stay visibly unresolved; relative dates require a
deterministic calendar check; sensitive or competitive claims remain attributed.

Synthetic live tests mattered more than a schema pass. They exposed invented strategy,
an inferred action owner, incorrect calendar arithmetic, and unrequested document
creation. The final boundary makes inline text the default and treats file creation and
external delivery as separate permissions. It also prefers one faithful bullet to three
padded ones and performs a sentence-level source audit before returning a draft.

The skill and routing index validated, the refreshed agent remained healthy, and the
final side-effect check left no generated document or external message. A residual limit
remains: prompt guidance cannot deterministically prevent every paraphrase error in a
generative model. Important client-facing drafts therefore retain human review before
delivery.

## 13. Replace a mutual Resume deadlock with a coordinated state machine

A later operator check found pending Knowledge work but both the primary queue and the
optional accelerator were blocked. Each controller required evidence that could be
produced only after the other's structural pause wall disappeared. The dashboard also
treated a successful control response as activation even when the returned state was
blocked.

The retained protocol starts with a stopped, request-bound accelerator preflight while
both walls remain. The queue controller consumes only that fresh receipt, verifies its
workers, commits the accelerator, then captures its progress baseline. Success requires
stable worker topology, terminal file progress, and observed relay work. Master Pause
recreates both walls before synchronous remote-stop verification.

Review and live activation exposed several races: stale or future receipts, invalid
controller phases, an old keeper removing a newly asserted wall, and the periodic keeper
overwriting a consumable preflight. Each failed closed. The final design holds the keeper
only after stopped preflight succeeds and restores it during coordinated activation. It
passed focused contracts, two live activations, an immediate pause-and-recovery cycle,
responsive browser checks, and a natural keeper run.

## 14. Make secondary model choice permanent without turning a URL into shell access

A creative-writing model proved useful enough to justify a stable secondary inference
lane, but the first selector was only structurally modular: adding another model still
required a manual download, manifest edit, and controller restart. Reusing the primary
agent's model workflow would have crossed the isolation boundary the second lane was
created to preserve.

The retained design introduced a dedicated unprivileged manager and a separate atomic
registry. Inspection resolves a public repository to an immutable proposal containing
the exact artifact list, sizes, available hashes, and configuration digest. An expiring
one-use confirmation precedes transfer. Downloads preserve a disk reserve, resume partial
artifacts, support cancellation without deletion, and publish only after verification.
Browser and repository data never become runtime arguments.

Independent review caught two pre-completion defects: confirmation originally re-read
repository head, and UI polling could repeatedly initiate confirmation. The proposal is
now frozen and must compare unchanged before transfer, while polling only renders durable
state and an explicit button performs confirmation. Regression tests proved changed-head
refusal before network transfer and expiry failure. No second model was downloaded during
qualification; therefore future models remain artifact-eligible, not runtime-proven,
until their first load and generation succeeds or rolls back.

The first GUI claim was also too strong. A minimal proxy canary passed, but the real chat
middleware attached automatic tool choice and the writing runtime had no reviewed parser;
the front door then hid the useful validation detail. The retained writing-only boundary
removes implicit tool and provider-extension fields while preserving chat, sampling, and
streaming. The formerly failing full middleware payload passed afterward. This reinforced
the broader rule: test the user-visible harness, not merely its backend-compatible subset.

## 15. Add one action view without creating a second source of truth

A chief-of-staff workspace can easily become an unsafe super-dashboard: if it copies and
edits records from every subsystem, ownership, freshness, and retry rules become ambiguous.
The retained design gave the workspace authority only over personal commitments and status
overlays on finalized meeting actions. Other systems remain authoritative and are opened
through explicit handoffs.

The local action vocabulary is intentionally small: create, complete, defer to an exact
date, and reopen. Every accepted mutation records an atomic durable receipt and revision.
That lets exact retries return the original outcome while rejecting a reused request ID or
a stale tab. Browser duplicate-click suppression is a usability layer, not the transaction
guarantee.

Meeting actions are read-only source material. Their identity includes the source record and
exact semantic fields, so an edited action cannot inherit an old completion marker. Each
upstream source also fails independently: one unavailable summary cannot hide local work or
disable unrelated handoffs.

Verification covered validation, concurrency, stale state, source changes, partial failures,
action transitions, refresh, restart persistence, desktop overflow, and phone layout. The
production source contained no finalized real meeting action during qualification, so that
path remained fixture-proven instead of being described as live-proven.

## Progression at a glance

| Stage | Question answered |
|---|---|
| Local baseline | Can the machine serve useful agent workloads locally and predictably? |
| Boundary redesign | What must the agent see, and what must remain structurally unreachable? |
| Admission control | How can incompatible workloads share one memory pool safely? |
| Control plane | How can an owner understand and operate the system without a terminal? |
| Private retrieval | How can answers remain scoped, evidence-based, and locally processed? |
| Durable automation | How do we know scheduled work actually completed and delivered? |
| Model experiments | Which improvements survive realistic behavioural evaluation? |
| Reliability standard | What evidence is required before calling a change complete? |
| Accelerator optimisation | Which stage increases completed work without weakening scope or safety boundaries? |
| Admission-debt isolation | How can quarantine remain fail closed without starving an unrelated workflow? |
| Exact request cancellation | How can a disconnected client stop only its backend work without turning uncertainty into release? |
| Evidence-gated discovery | How can a delivered web briefing distinguish verified matches from attractive but unproven leads? |
| Evidence-bound meeting writing | How can one local agent serve both governance and senior-summary needs without padding sparse evidence or creating unrequested artifacts? |
| Coordinated Resume | How can two structurally paused lanes establish readiness without bypassing either wall? |
| Isolated creative model management | How can an owner add local writing models without granting repository input authority over commands or the primary agent? |
| Self-service credential rotation | How can a person change a local app secret without weakening revocation, durability, or brute-force protection? |
| Isolated editor inference | How can a useful but rejected agent model serve coding clients without inheriting personal context or eviction authority? |
| Bounded action aggregation | How can one view support safe local action without taking ownership from every system it summarizes? |

## A rejected agent model can still have a narrower safe job

A large coding checkpoint passed isolated repair, tool, and long-context work but failed
the behavioural standard for promotion as the personal agent. Treating that as a binary
choice—primary agent or deletion—would have discarded useful local capability. The safer
reuse was a standalone, owner-started editor lane with independent authentication,
workload identity, lifecycle state, and an ephemeral model process.

The separation is structural. Editor requests receive no agent conversation history,
memory service, private retrieval mounts, or orchestration instructions. Start is confirmed
and fails closed on operating state, pause walls, current work, memory, immutable artifacts,
runtime identity, and accounting. It does not unload anything else. Stop waits for proven
request drain and acts only on the exact owned process.

Activation produced two useful failures. Reloading a shared accounting service while a
secondary model lease existed restarted its dependent controller, which deliberately
unloaded the now-ambiguous backend. The prior model was restored, and service reloads are
now treated as zero-active-lease operations. Separately, a resource-control button used
rendered state as its only duplicate guard; two same-tick clicks could outrun the render.
A synchronous ref lock closed that gap, and phone-width browser tests covered loading,
failure/retry, stale responses, duplicate actions, reload, and overflow.

That full-live gap was later exercised when the owner made room without automatic
eviction. The first load revealed that an exact predicate expected a command-line spelling
rather than the runtime's canonical security value, and that an internal-only network had
not created the presumed host mapping. Recovery stayed fail closed until exact identity,
an authenticated backend, and the matching live lease agreed. The corrected backend
remained unpublished behind private-network resolution.

A mandatory fresh start then exposed a fixed loading floor that contradicted the smaller
selectable model's observed stable headroom. The failed attempt cleaned up correctly; a
measured adjustment preserved the per-model admission gate and hard process ceiling. The
second start, generation through both clients, and supported stop with memory recovery
passed. A delayed accounting check then rejected the apparent restart adoption: the lease
still belonged to the old controller process. Corrected restart recovery unloads the exact
idle backend, releases its persisted lease, returns Stopped, and requires a fresh owner
start; that canary and final start passed. The larger model remains an explicit
model-specific gap. This is why “available in a selector” and “routine-ready” must remain
different evidence states.

The first control also landed in the agent dashboard while the person expected it beside
the machine's other memory controls. Moving it into that established workspace—and
removing the duplicate dashboard surface—was a usability correction with a security
benefit: one obvious authority surface. Desktop, phone, stale-response, failure/retry,
and same-tick duplicate tests passed without starting the large model.

## A settings button is also a security lifecycle

Adding “Change PIN” to a private application looked like a small usability request. The
real system crossed several boundaries at once: prove knowledge of the current secret,
validate the replacement twice, survive interrupted writes, serialize competing changes,
revoke every older browser session, and keep the successful browser usable with fresh
request-verification state.

The first implementation passed the change and restart flow, yet independent review
found a subtle contradiction: failed-attempt throttling lived only in memory. Restarting
the service reset the defense protecting a low-entropy PIN. The counter moved into the
transactional private state store, and a regression now performs repeated failures,
restarts the service, and confirms the lockout remains in force.

The final evidence combined unit and integration tests, simultaneous-change pressure,
simulated storage failure, encrypted live rotation and restoration, stale-session
rejection, and a phone-width browser check. The lesson is that self-service settings are
not presentation work alone; credential changes are complete only when persistence,
revocation, concurrency, recovery, and abuse controls agree.

## A search toggle is not a search

The secondary writing model once displayed web search as enabled while receiving no
usable search tool. Earlier compatibility work had removed tool declarations after the
backend rejected them, so the interface state and the model's confident prose were both
misleading.

The repair stayed checkpoint-specific: a matching native tool parser was qualified, the
front door preserved supported tool fields, and the first continuation test caught an
internal protocol marker leaking into user-visible text. Adding the corresponding
reasoning parser fixed that measured defect. Repeated call, abstention, streaming,
parallel-call, and continuation checks passed before the authenticated chat path was
allowed to count. The local metasearch service then returned an authoritative result and
the model cited it, while the primary agent process stayed untouched.

The lasting rule is simple: a colored icon and a model saying “I can search” prove
nothing. Native web access is established only when the model emits a parsed call, the
search service receives it, the result returns cleanly, and the final answer is grounded.

## A tailored CV should be an evidence-selection system

A private career tool was built to turn a supplied job description into a focused CV
without turning fluent generation into permission to invent. The intake accepts pasted
text or a saved page and deliberately avoids account credentials, authenticated scraping,
applications, and outreach.

The design treats the job description as untrusted data. Local generation maps each
requirement to stable approved evidence identifiers; deterministic checks reject unknown
facts, facts assigned to the wrong role, and newly introduced numbers. A second local
review checks whether free-written profile language is actually entailed. If two drafts
fail, the workflow falls back to exact approved wording and validates that result too.

The product makes uncertainty visible: strong and partial matches are separate from
gaps, and its percentage is evidence coverage rather than a hiring prediction. Every
successful run creates a two-page PDF, editable source, and an evidence report, then
leaves submission to the person. Security and recovery are part of the product: private
authentication, request verification, throttling, restart-safe history, duplicate and
stale-response guards, safe upload limits, and phone layouts were exercised through the
real encrypted interface.

## Meeting notes become safer when uncertainty has its own stage

The earlier meeting-writing workflow proved that sparse evidence should stay sparse, but
an agent-only process still made clarification feel incidental. A private application
made uncertainty a first-class stage: ingest a transcript or recording, extract evidence,
pause on a short set of questions, then generate detailed notes and a compact leadership
summary only after the person has answered or explicitly skipped each gap.

Live synthetic checks caught subtle fidelity failures that polished prose can hide. A
supplied title was replaced, a task deadline became the meeting date, references
disappeared, and a human answer was omitted. Deterministic safeguards now preserve those
four boundaries and visibly carry unresolved items forward. The product also treats
operational uncertainty honestly: input limits reject rather than truncate, failed local
transcription remains retryable, history survives restarts, and loading, error,
cancellation, duplicate-action, stale-response, and phone layouts are real states rather
than happy-path mockups.

A later iteration addressed voice separation without pretending it could prove identity.
Recording segments receive local provisional voice groups, and the interface shows sample
utterances plus confidence before asking a person to name every group or explicitly keep
generic labels. A partial map cannot reach finalization. Confirmed names are then applied
deterministically throughout the evidence and output rather than left to generative
consistency. A real two-voice path and responsive failure/retry, duplicate, stale-response,
restart, and refresh checks passed. Overlap, noise, similar voices, short turns, and
standard rather than forensic deletion remain stated limits.

Discoverability was treated as a product concern rather than a new platform project. The
existing private launchpad gained a small Useful Apps workspace with one meeting-notes
card, while its established Apps area and backend remained untouched. Reusing the
launchpad's generic deep-link and remembered-selection behavior kept the change narrow.
Focused structure and responsive tests, live old/new routes, and desktop/phone renders
proved the integration. A host-gated restart was not bypassed because the static interface
was already demonstrably live.

A coordinated follow-up waited for that work to finish before placing the evidence-bound
CV tool beside it. That browser check exposed a useful distinction: the first card stored
the correct destination and the destination itself was healthy, yet the runtime anchor
still pointed back to the dashboard because it did not match the launchpad's initializer
contract. Completing that contract for both cards, then asserting the resolved anchors in
a real browser, fixed the interaction. A URL in markup plus a healthy service is not proof
of a working launch path; the click target itself must be observed.

## Compatibility should follow the runtime, not a developer's short list

A compatibility inspector rejected a newer coding checkpoint solely because its architecture
class was absent from a small handwritten list, even though the serving runtime already
recognized that class. The list had turned a temporary review snapshot into permanent policy.

The initial repair retained meaningful checks for public access, immutable revision, safe artifacts,
the absence of downloaded executable code, quantization, size, and context.
Architecture compatibility now comes from the complete capability registry generated from the
exact pinned serving image. Unknown classes fail before a large download; recognized but
previously unseen classes proceed without being forced onto an optimization qualified only for
older families.

Tests covered malformed and unknown classes, newer supported classes, context limits, and explicit
coding metadata. The rejected family then reached confirmation-ready state through the live
owner-facing path. Download and generation remain a separate human-confirmed qualification.

A follow-up exposed another category error: the inspector and offline discovery still demanded
that a repository identify itself as a coding model. Names, tags, descriptions, and task labels
do not determine whether the pinned runtime can safely serve the artifacts. Both classification
checks were removed, category-specific interface copy was neutralized, and regressions proved a
neutral-name model could pass while concrete incompatibilities still failed. A compatible
general-purpose checkpoint then reached confirmation-ready state through the deployed path;
download, load, and quality remained deliberately unclaimed.

## Context metadata must match the backend allocation

An editor request slightly beyond the standalone lane's advertised window failed even though
the selected checkpoint's native context was much larger. The limitation was not in the client
or model: two registration paths had independently embedded the same conservative served cap.

The repair introduced one native-bounded context policy shared by network registration and
offline discovery, then atomically migrated the current registered entry. It deliberately did
not increase memory utilization, concurrency, or weaken loading floors. The exact prior model
and revision restarted within the existing budget, and an authenticated stable-alias request
above the former boundary completed successfully with no process/container OOM kill, restart,
quarantine, or residual work. Known transient driver allocation warnings recurred during
startup as on the prior baseline, but not during the long request. A test near the new maximum
and tests of other physical checkpoints remain explicit gaps.

## Observability must survive an unloaded model

The first serving dashboard watched only the always-resident inference process. On-demand
creative and coding lanes were invisible because their physical backends either did not exist
while stopped or were deliberately unpublished. Scraping those backends directly would have
traded a monitoring gap for a security and lifecycle regression.

The correction put a small metrics bridge at each controller boundary. A bridge remains
reachable while unloaded, reports model readiness separately from telemetry availability, and
emits backend serving metrics only after a bounded complete response passes structural and
collision checks. Stopped lanes therefore render as zero rather than disappearing, while a
ready model with failed telemetry is visibly degraded instead of falsely healthy. The original
resident series identity stayed unchanged so its history remained continuous.

The dashboard was tested against natural scrapes, a real post-scrape generation delta, exact
stop-and-restore lifecycle evidence, and desktop plus narrow browser layouts. The inactive lane
was not loaded merely to manufacture a graph. The broader lesson is that an on-demand service
needs an always-present observability contract, but that contract must not expose the private
workload it observes.

## A real document exposed an implicit format contract

An evidence-bound CV tool produced the correct number of pages, but the first real user
review rejected it: content had been poured into a generic PDF design, and the file needed
manual renaming. Existing checks had treated page count and evidence traceability as the
entire output contract.

The repair made the approved editable template the source of truth. Generated text is
escaped before bounded local compilation. The renderer rejects page-geometry, font, and
layout-diagnostic failures; links and editable-source pairing are verified before release.
A single safe company/role stem now follows the PDF and source automatically. The rejected real
run was staged, opened page by page, and switched recoverably only after hostile-input,
artifact, and authenticated-download tests passed. The first narrow browser pass caught
a blank interface caused by a completed build and stale watching web process disagreeing
about asset names; restarting only that web surface restored the assets, and the repeated
authenticated view passed tap-target and overflow checks. A stronger subprocess sandbox proved
incompatible with retained service hardening, so the service was not weakened and that
limit remains explicit.

## A model context window is not an image-processor budget

A local coding model accepted long text but failed when a chat supplied two large screenshots.
The model identity and overall context allocation were correct; the failure came from a separate
visual preprocessing path that expanded the images beyond its internal token boundary.

The correction reads processor metadata from the exact selected snapshot at launch and applies a
measured pixel range only to that processor family. It also sets a small item-count boundary so an
oversized request receives a clear client error instead of an opaque token mismatch. Registry
entries cannot override those controller-owned limits, and text-only or differently packaged
models are unaffected.

Verification checked content, not merely status codes: one, two, and three colored images were
identified in order; a fourth was rejected clearly; text and forced tool calls still worked; and
the original two-image shape passed again after a full supported stop/start. The stability tradeoff
is explicit: very small screenshot text may need a crop because bounded resizing reduces detail.
The broader lesson is that multimodal admission needs its own measured budget, distinct from the
language model's advertised context window.

## A factual CV can still be poorly tailored

A later real review exposed a different defect in the same private document workflow. Nearly
every approved employment fact had been selected, all self-directed AI projects were present,
and a fixed heading recast personal work as an industry program. Individual bullets were true;
the document-level story and provenance were not.

The repair preserved the frozen design while adding a bounded evidence-selection contract.
Employment history remains complete but selective. Personal projects carry explicit nature
metadata, use a truthful heading, and pass an alias-aware relevance gate across every place
evidence can appear. Requirement-match strength joins entailment review and the displayed score
is derived from those evidence states. Generic keyword overlap cannot qualify a project, and
fallback follows the same rules.

Focused tests covered selection limits, duplicates, acronyms, synonyms, false positives,
hidden leakage and exact two-page compilation. A requested artifact was drafted directly by
the agent when the owner chose not to wait for local inference, then validated and visually
opened. Future live-model adherence remains unclaimed. Accuracy, relevance and provenance are
distinct obligations.
## A local agent factory needed less authority, not more orchestration

Adding coding jobs to an operator portal looked like a queue-and-cards feature. The real design
problem was preventing the portal, coordinator, and agent from inheriting one another's authority.
The final workflow split admission, coordination, execution, model access, status attestation, and
bounded results. It offers only a short pre-admission withdrawal window and creates a new linked job
for reruns; it never pretends an upstream active job can be cancelled.

Each agent turn is tied to the exact physical local model captured at submission rather than a
friendly alias. If that model stops or changes, execution fails instead of silently switching.
The agent receives one isolated no-remote repository, a fixed command path, an empty account state,
and no public network or production credentials.

The first post-change review found important gaps behind that shape: network policy replacement was
not yet deny-first, allowed peers were broader than necessary, runner execution resources and retained output were not
bounded, disconnect cleanup could miss detached descendants, and uncertain submission needed a
durable reconciliation state. Closing those findings made the factory smaller and more predictable:
exact peer-only paths, bounded execution, one-shot scoped access, no automatic replay, and explicit
unknown or ambiguous delivery.

Process-death and storage stress added another lesson: cleanup code cannot revoke a credential after
its own process is gone, signals do not remove zombies, and a per-file cap does not bound a filesystem.
The retained system therefore ties access to a live kernel-observed lease, explicitly reaps adopted
children, caps every agent-writable storage class, and places time and cgroup ceilings around the
threaded security proxy. A fresh canary on those final boundaries produced the exact file and restored
the prior unloaded model state.

The strongest lesson arrived during verification. An early run exited successfully and explained
what it intended to create, but the file was absent because its internal sandbox commands had all
failed. Direct artifact inspection rejected the false positive. After correcting several exact
upstream grammar, permission, and namespace assumptions, a fresh run produced the requested file,
drained its model request, and returned the system to its prior unloaded state. For autonomous work,
terminal status is evidence about a process; the artifact and its tests are evidence about the task.
Desktop and phone-width browser checks also proved stopped-state controls, bounded result display,
stale-response suppression, and overflow behavior.

The operator still needed visibility during long runs, but a raw transcript would have crossed the
same authority boundary the factory was designed to protect. The follow-up added a sanitized operational
view over a bounded, nonblocking side channel. Only allowlisted status, tool, command, output, and file
activity is eligible; raw prompt, reasoning, environment, and arbitrary upstream fields are not emitted,
while allowed output may still echo task text. Credentials and internal markers are scrubbed, with an explicit
warning that transformed sensitive text cannot always be recognized. Missing records, disconnects, and reconstruction limits are explicit rather
than silently presented as complete. In a recovery exercise, restarting only the monitor disconnected
the live view while the agent continued and completed successfully. Observability became useful without
becoming a dependency of execution.

Visibility also revealed a separate reliability limit: one verbose job reached handoff with more result
data than the receiving side accepted. Because that defect was outside the observability request, it was
recorded as unresolved instead of being folded into the change. Better monitoring should narrow uncertainty;
it should not quietly broaden implementation authority.

Once that repair was separately approved, the safest answer was not a global increase. Routine control
and progress messages kept their smaller ceiling; only the authenticated final-result direction received
the already-defined larger allowance. Results beyond it become a small explicit failure without echoing
discarded content. Boundary tests and a harmless live result above the old receiver limit passed while
the loaded coding model remained untouched. Message limits are contracts by direction and purpose, not
one convenient constant for an entire protocol.

The last security review found another useful distinction: data that a page ignores is still data sent
to the browser. Mutation receipts carried internal correlation metadata even though no component rendered
it. With explicit approval, list and mutation responses moved behind one recursive public projection, and
both handler tests and a broker-only create/replay/withdraw exercise proved the narrower contract without
starting an agent job. Presentation safety begins at serialization, not at the DOM.

The next natural failure came from incomplete JSON in one local-model tool call. Restarting the full
agent would have risked repeating earlier work, so the response boundary now withholds one bounded
inference and permits one narrowly classified regeneration only after fresh run, client, exact-model,
stateless-mode, and local-tool checks. Other failures are forwarded truthfully. Independent review drove
terminal event ordering, nested-tool validation, disconnected-client suppression, honest telemetry, and
separate memory/concurrency ceilings.

Package behavior remains deliberately offline. A measured read-only inventory advertises what the
agent can import, while pip is no-index, noninteractive, and zero-retry with no package artifact source.
A harmless live shell check proved available imports and immediate missing-package failure. No package
was installed and the previously failed project was not rerun.

The owner later chose a different tradeoff and explicitly accepted public-Internet exfiltration risk.
Enabling it exposed why “online” is not one switch: the harness still sought unavailable approval, a
clean exit produced no artifact, firewall counters destabilized naive verification, an inbound rule
depended on a stopped service group, and broad path masking initially hid required channels too.

The final boundary uses the existing externally sandboxed runner as authority. Public-address egress is
allowed only after local and private destinations are rejected; new inbound flows to runner-owned
listeners are denied; and private runtime/state views reveal only the workspace and required local
channels. A natural job fetched public metadata and produced its exact artifact, while independent tests
proved private-route denial, hidden host state, inbound rejection, unchanged peer behavior, and continued
local-model identity. Package and prompt settings remain policy, not containment. The durable lesson is
that accepted egress risk still requires a deliberate readable-data and bidirectional-network review.

The next reliability failure looked successful only because the agent harness exited zero. In reality,
the local model had invented a function name outside the request's tool vocabulary, and no requested app
was created. The repair validates exact flat and namespaced function pairs over a fully buffered response
before any call can reach the harness. One safe undelivered response may be regenerated; repeated or mixed
invalid calls become a generic failure with neither response released. If an online response has already
performed a hosted search, it is never regenerated. A second guard recognizes the harness's exact router
failure after complete output drainage and overrides a misleading zero exit. The important lesson was that
model output, tool authority, and process status are separate trust boundaries.

## Making an experimental coding harness useful without giving it the workstation

A standalone developer-preview harness promised a convenient browser coding workflow, but running it as
the operator would have exposed unrelated agent state and credentials. The safer design gave it a separate
identity, one explicit project area, no public egress, disabled telemetry, and only one configured model
route through an authenticated local interface. Residual access to services on allowed local addresses
remains explicit. A loopback application sits behind a private-network listener.

The first end-to-end file test caught a subtle failure: the application created private files, so a
set-group directory and permissive umask did not make its output usable by the operator. A narrow
permission synchronizer now mirrors owner access to one private sharing group. Real model output,
cross-account edits, service restart, authentication rejection, network denial, and phone/desktop layouts
were verified. Sharing is a property of an artifact created through the live path, not its parent directory.

The operator later accepted the explicit tradeoff of public web access. The safe change was not to add a
cloud-search key: inference remained local, the cloud-backed search tool was removed, and only direct
known-URL fetching was exposed. Network policy continued to deny private, metadata, link-local, and
unrelated private-overlay destinations while permitting public HTTP/HTTPS. A real agent fetch and negative
private-route probes passed. This provides useful browsing without pretending public egress is private:
everything the isolated agent can read in its workspace is now potentially exportable.

## Making model memory a visible, reversible operator choice

Two private coding harnesses use different accelerators, but their operator experience now follows one
rule: the interface says which machine owns the memory and offers the same explicit start and unload
actions. The local card delegates to the already guarded model controller. The workstation card crosses
the private overlay through a narrow authenticated broker whose vocabulary is limited to status, start,
and idle-only unload. It cannot become a general remote-command channel. A start is successful only when
the model's health endpoint is ready; an unload refuses active work and leaves the lightweight harness
available.

The browser exposed a separate lifecycle problem. The harness protects its UI with a launch-token
exchange and rotates authority-bound cookie names, so a permanent private-network address could fail in
an old browser even while a clean profile worked. A loopback bridge now performs that exchange without
putting the token in URLs and expires superseded harness cookies in the same redirect. Tests covered both
clean and deliberately stale profiles, along with desktop and phone layouts. The durable lesson is that
private reachability, application authentication, and browser-session rotation are three different
contracts; a permanent link must satisfy all three.

The operator's real browser then disproved that first repair. Its test had covered only one convenient
stale-cookie shape, while the bridge still allowed browser cookies to participate in upstream login.
The corrected design removes browser state from that decision altogether: the private gateway holds
the current upstream session only in memory, replaces browser cookies on the fixed internal hop, and
does not return the upstream credential to the browser. Clean and deliberately conflicting host and
parent-domain cookie profiles both loaded, reloaded, and opened live sockets without exposing a
credential. The sharper lesson is that a synthetic stale-state test is not evidence for an unmeasured
real profile; when the private network is the approved authority boundary, the bridge should own the
entire application-authentication hop instead of trying to repair every possible browser state.

A follow-up screenshot exposed one more boundary error: the local and workstation cards looked like
one feature but used two independent gateways. Repairing and testing one did not repair or prove the
other. The second gateway now uses the same browser-independent invariant while retaining its own
stronger process-generation checks and per-authority sessions. Both of its private addresses passed
clean and conflicting-cookie load/reload tests with live sockets, while malformed requests and wrong
authorities failed closed. Operational similarity is not shared implementation; every physical lane
needs its own activation and user-path evidence.

## Turning agent instructions into enforced boundaries

Later coding trials showed that even a capable local model could ignore requested worker counts,
inspect indefinitely, or describe checks it had not run. The retained workflow therefore moved the
important rules out of prose: one host lock owns writing, only two named read-only investigators may
launch, execution has hard limits, and pre-change source is copied and hashed automatically. A fixed
external verifier owns build and interaction tests. Negative canaries proved that extra workers,
wrong worker profiles, concurrent writers, protected-file edits, public network access, and invented
test names fail closed. Existing project failures were preserved as evidence instead of being hidden
behind a successful harness setup.

## Making unified-memory reporting explain itself

A resource dashboard can show a correct total and still tell the wrong story. One view used the operating
system's pressure-oriented memory total, then subtracted reusable file cache again and omitted the residual
category from the interface. This made ordinary system use disappear. The corrected view separates
system-wide used and available memory from estimated accelerator attribution, exposes the unexplained
remainder, and reports failed or overlapping readings instead of silently turning them into zero.

A live image-generation workload revealed a deeper unified-memory lesson: the service held a large staged
model footprint while the accelerator process feed showed only a small currently active allocation. The
dashboard now shows both readings and uses the larger estimate once rather than adding overlapping values.
Responsive browser checks and live workload correlation mattered here; synthetic idle readings alone would
not have exposed the undercount. Available memory remains the safest capacity-planning signal.

## Restoring availability without opening the data path

A self-hosted private file service later failed closed because its generated data-root marker
had disappeared. User content and the database were still present, but inspection found that
two sibling web-protection files were gone as well. Restoring only the marker would have made
the application available before proving that its data directory was denied to direct requests.

The repair therefore treated the three controls as one ordered safety set. A preserved copy was
validated against the installed server code, configuration and database state were backed up,
and the access-denial and empty-index files were published atomically before the availability
marker. The service recovered without a restart. Direct data requests disclosed no bytes, the
database and cache were healthy, and natural scheduled work resumed. Repair commands added
only the three controls; the resumed retention task then removed two already-trashed items
while active files remained unchanged. The exact control-file removal mechanism is unknown,
which is recorded as a limit rather than replaced with a convenient storage-migration story.

The operator's first authenticated dashboard exposed a second stage: a generated application-data
index still claimed that three JavaScript cache files existed, while storage did not contain their
directory. A fresh database backup and the service's supported application-data consistency scan
removed the stale view. The next authenticated dashboard request regenerated the cache and returned
success without a restart; active user-file count and bytes remained unchanged. Testing only the
unauthenticated landing page would have missed this failure.

## Human takeover needs real browser behavior and durable ownership

A purchasing assistant exposed a mismatch between a picture of a browser and control
of that browser. Its interface collected each drag and replayed it only after release,
preventing feedback during the gesture. Image freshness also failed to explain whether
a stock check had actually completed. The repair separated observed frames, completed
checks, future work and explicit human pauses, and replaced the gesture imitation with
ordinary interaction in an owned browser window.

The difficult part was the ownership boundary. Automation had to be durably paused and
fully cancelled before input was granted. Old input channels and held keys or buttons
had to be released before a later owner could act. Disconnect, unused control grants
and a verification check could never restart monitoring. A headed-browser experiment
then showed that framework focus emulation made two tabs appear selected; restoring
real focus and refusing ambiguity corrected that misleading signal. Cancellation and
non-returning page checks needed recoverable, bounded paths as well.

The same discipline constrained purchasing. Separate account policies required explicit
quantity, order-count and spending limits. Final identity and total checks preceded the
external action, and durable uncertainty consumed allowance before submission. A lost
acknowledgement or missing used ledger could not become a new opportunity to spend.
Notification records distinguished confirmed delivery from suppression, failure and
unknown outcomes.

Activation and desktop checks exposed a second lesson during a rapid phone test: an
address lost its first character and opened an unintended search. The text had been
sent once and in order; the native address bar had not finished gaining focus. Waiting
for first paint alone still failed. A bounded acknowledgement of the actual focus
transition corrected the reproduced race, while timeout and stale replies retained
unsent text. A closed tab also needed capture-target recovery without guessing between
several remaining tabs.

Combined regression and focused desktop/phone fixtures passed. Follow-up deployed
desktop checks then passed native input, held drag and fresh capture after closing
the owned test tab, with saved settings preserved and automation paused. The owner prioritized desktop use,
so a repeated live phone run is outside the final scope; physical-device behavior
remains unverified. One approved labelled notification
canary received a delivery receipt and was not resent on the next observed worker
cycle. This does not prove owner viewing, provider challenge detection, real CAPTCHA
clearance, checkout, orders or payments. Clipboard transfer remained disabled after
its fixture failed to verify reliable behavior.

### Random timing must preserve the meaning of a schedule

A later request replaced a fixed pause with a small discrete random range. The
nominal setting stayed unchanged; only each healthy baseline wait was sampled.
Separate random generators prevented shared sequences, while error backoff and
retry minima retained their existing state. The interface showed the configured
range separately from the actual next deadline. An out-of-range preview was
corrected before qualification.

Focused backend and local interface checks passed, including natural fixture
waits, cancellation, save/retry behavior and stale responses. Deployed timing views and reload checks passed after restart. An assertion
confused transient startup status with durable state; independent read-only
reconciliation verified the expected status reset and unchanged saved data,
without another restart or restore. The failed assertion remains recorded. Loading time is additional, and variable timing does
not establish fewer provider challenges or successful external actions.

## Personal access needs an independent revocation boundary

A personal-browser portal began with a deceptively simple request: give each person a code
and their own saved browser. The important design decision was permanent ownership. Replacing
or revoking access could not turn an old shopping profile into somebody else's workspace.
Strong random codes, salted verification, durable failed-login budgets and server-side session
expiry established that boundary. A successful login by another user could not reset an
attacker's accumulated failures. One active session could support ordinary multiple tabs.

Code-management retries required their own rule. If the initial response containing a new reusable code
was lost, retrying the same request had to report that it had already applied without revealing
or issuing another code. Revocation invalidated access immediately and recorded cleanup durably.
Reactivation retained the same identity and waited for its prior Stop to finish.

Adversarial review then found a gap between authentication and a live connection. The original
stream could continue delivering frames after session invalidation, while a slow cleanup action
held up periodic session enforcement. Tests reproduced the disclosure on both stream paths.
The correction checked authorization before each frame and gave expiry enforcement an
independent task. Failed cleanup remained pending, valid users stayed connected, and closing
one side of a stream could not indefinitely delay closing the other.

Containment also needed to survive startup. A configuration fingerprint initially missed an
extra network attachment. Another shared validation path refused Stop when startup settings
had drifted, leaving the exact resource that needed stopping untouched. The revised checks
required the full approved network set for Start, while Stop relied on exact retained identity
and ownership. Wholly missing owned firewall rules could be restored; partial or changed rules
were refused rather than overwritten. Private staging exposed a separate permissions lesson:
secure file modes are insufficient when the service cannot traverse a required parent directory.

Private qualification passed with actual encrypted browser sessions, native typing and held
drag, held-key release after code replacement, held-button release after revocation, idle expiry,
logout and private-view clearing. Controlled restarts preserved saved state and profile bytes
and permissions, while session survival and later logout rejection were checked separately.
The evidence was composite: the original full run passed its behavioral assertions but failed
closeout; bounded cleanup and separate restart checks completed the result. Fixture failures
and a diagnostic readback race remained recorded rather than becoming invented product fixes.

A separate transport review rejected insecure mutations before reading their bodies and trusted
forwarded transport only at a verified ingress boundary. It also corrected encoded path suffixes
lost during redirect construction; the destination authority had remained fixed. Focused and
independent tests passed, but local encrypted tests with relaxed certificate validation did not
prove public certificate trust.

Public activation remained unfinished at this milestone, awaiting account authorization and
actual edge evidence. Provider login, challenge clearance, purchases, payments, external
notifications, a machine reboot and physical-device behavior were not qualified. Persistent
profile growth had no disk quota. The useful result was a separation of identity,
input ownership, cleanup and external-action evidence that remained explicit when one part failed.

### Public access required a separate acceptance step

A later phase qualified public access to the previously private browser portal. The
first authorization handoff expired, and inspection showed that an apparent success was
still an unsubmitted selection. A fresh explicit authorization completed the setup step;
neither the earlier message nor the resulting credential was treated as deployment proof.

The design separated broad administrative authorization from a scoped runtime connection
credential. Fixed destinations and a rejecting default preserved the application's permanent
user-to-profile binding. Transport enforcement had to be active and verified before the
connector could expose anything. Earlier encrypted fixtures with relaxed certificate checks
could not stand in for normal public certificate and browser validation.

Configuration and independent design checks passed. Activation stayed paused after automatic
approval review and proceeded only after explicit owner approval of the concrete public action.
The protected gateway was verified before the scoped connector started. Real edge checks then
passed normal certificate validation, name resolution, private-content and socket denial, and
rejection of forged transport claims. Previously existing tunnels remained present.

Actual authenticated dashboards passed login, refresh and artifact checks. Native browser streams
showed real blank pixels; Stop released input ownership, and logout closed streams, cleared stale
views and denied old-session reuse. Protected stores and source remained unchanged. This completed
the public-access stage left pending in the earlier milestone.

The result remained composite. Retained harness failures included response-header case, process-list
assumptions, a lost login response during navigation and confusing a live browser with active
monitoring. Supported recovery retained the same person and profile. Successful boundary assertions
from an earlier failed run and a corrected browser remainder supplied the bounded evidence; no
failed full run was renamed a pass. Full-duration public expiry and real shopping actions remained
unproved. The lesson was to give authorization, transport trust, access and observed usability
their own evidence.

### Choosing a code changed more than the form

The owner next requested a personal choice of access code. Random generation remained available,
while the optional choice used masked confirmation and a consistent length and character policy.
Existing credentials and permanent profile ownership remained compatible.

The security change extended beyond the verifier. A slow password hash does little good if a
lookup key, retry fingerprint or rate-limit record offers a faster way to test the same guess.
The chosen-code path derived these identifiers through a slow step too, with durable client
limits enforced before that work. Collision handling, request identity and session invalidation
remained atomic. A repeated completed request confirmed the saved outcome without issuing or
revealing another secret.

The form cleared secrets on close or exit and locked an uncertain submission for an exact retry.
When that retry confirmed a chosen code was already saved, it no longer suggested replacing a
value the owner knew. Authentication, interface and existing access-boundary fixtures passed.
An isolated real-browser flow then passed creation, replacement, login and idle encrypted-stream
revocation. Its worker transport was stubbed and its local certificate checks relaxed, so those
results were kept distinct from public trust and native worker control.

The deployed owner form passed normal public certificate validation, exact asset checks and both
chosen-code dialogs. Cancelling left personal codes unchanged, and logout rejected old-session
reuse. Protected state and worker processes were preserved. Retained fixture failures and an
activation check that overlooked an existing restart dependency were reconciled without relabelling
the failed runs or repeating activation. No real person's credential was rotated for qualification.
Recovery must preserve stored identities and use a release that understands chosen credentials,
even without a schema change.

### An open browser was not a recovered browser

A recovery action reported success but left a blank tab untouched. An early return intended to
protect existing pages also excluded blank pages from recovery navigation. The correction narrowed
that condition, preserved nonblank pages and made failure bounded and actionable without clearing
the durable pause. Guidance separated recovery, input ownership and permission to resume automation.

Before/after regressions, existing interface-boundary tests and exact image checks passed. Rollout
then exposed two assumptions: a nonzero process status despite completed application-shutdown logs,
and creation-time metadata compared with a running security contract. Both halted attempts were
retained. Bounded continuation preserved private state and required the unchanged security contract
after startup; no security guard was weakened to make a comparison pass.

Actual deployed workers then passed GUI recovery through disposable encrypted identities. Useful
homepages and fresh native frames appeared; Stop and logout released ownership, peer isolation
held and protected stores were unchanged. Browsers remained available with automation paused.
The live sequence started browsers from off; the already-open-blank case was proved by focused
regressions. Synthetic certificate trust and disposable identities were kept separate from public
visitor authentication. A shutdown warning remained recorded alongside confirmed resource closure.
No provider sign-in or shopping success was inferred. Recovery needs evidence of the promised
content and state, beyond a live process or a successful acknowledgement.

### Preserving a classic game across a browser boundary

A bounded recreation of a classic side-scrolling town brought original maps,
interface art, character actions and audio into a browser, with a nearby hunting
area and saved characters. Players chose their class immediately; a later scope
reduction removed quests while retaining saved history. Asset metadata, original
encoded audio, decoded samples and playable scenes supplied different checks of
fidelity. Each qualified build was associated with its corresponding program source.

Real interaction exposed defects that compilation missed. Asset loading could
interrupt input handling and leave an attack held after release; preserving event
order repaired that reproduced behavior. A coordinate mismatch explained why visible
controls responded only to clicks above them. Legacy interface origins and basic
attack classification needed separate corrections. Nine starting attacks then produced
authoritative damage and original sounds. Natural leveling played one original
level-up effect, and the earned progression was retained on rejoin. A genuine native
focus change released held movement and muted both audio gains; returning focus
restored them while the same original music source continued without restarting.

Private multiplayer qualification covered two browsers exchanging chat, forming a
party, sharing earned experience and completing a trade. The paired durable result
conserved items and survived reconnect. Ten sessions remained admitted together,
another was refused, and cleanup released every slot. These bounded private checks
preceded an initial public qualification with one ordinary player. Source
correspondence and privacy received independent review; original game assets and
private player or configuration data were excluded from the program-source package.

Deployment checks also failed in useful ways. Serialization changed mapping order,
optional image fields were absent, and some runtime metadata changed representation
between creation and startup. Narrow corrections were tested against valid defaults
and real drift; partial operations and failed journals were preserved through
reviewed continuations. An initially missed sibling field prompted a check of the
complete pinned image set. A mistaken probe invocation also generated Python cache
data among sealed inputs. Validation refused it; preserving that cache separately
restored the original input set without a production change. A delivery provider
inserted an analytics tag into the page. Exact application content was recovered by
accounting for only that known addition, while the existing content security policy
stayed unchanged. A real browser
recorded the blocked script attempt with no third-party response or transferred
script body. The source download still matched exactly.

The first public registration attempt used a reserved name and was correctly refused;
only the qualification input changed. A later reconnect passed protocol and saved-state
checks while its screenshot still showed loading artwork. A bounded passive pixel
check then measured the town appearing several seconds after the map-entry event,
closing the visual evidence gap without a game change. The ordinary public character
entered the original town, played its original music and saved a potion use. After a
manual full service stop and start, visible rejoin restored the same permanent state,
with inventory and skills working. The installed service then passed its managed
stop/start cycle and another visible rejoin with the same saved state. Earlier
failed name, focus, connectivity and rendering observations remain recorded
alongside the successful evidence.

## September 10 retrospective — turning a preview into a measured view

A resource-dashboard redesign exposed a measurement gap: its polished hardware values were
still static examples. The bounded correction connected existing read-only measurements and
made loading, current, stale and unavailable observations visibly distinct. Missing sensors
stayed unavailable. Model-control behavior was outside the change.

The reliability work extended beyond replacing constants with requests. Visitor authorization
preceded access to measurements; shared refresh ownership and failure cooldowns bounded upstream
work across browsers. Cached values retained their observation time, superseded responses could
not replace newer data, and denied access cleared retained readings. Summaries and expanded
details shared one state while disclosure and keyboard focus survived updates. System-wide
memory pressure and approximate workload allocations kept their distinct meanings.

Focused source and authorization tests, adversarial browser fixtures and independent reviews
passed. The exact activated artifact then passed actual-browser verification, including repeated
natural observations, source agreement, reload recovery and phone-sized layout. A stable number
was not misrepresented as movement: newer observation identities established the refresh.

Activation also retained a failure lesson. An identity guard rejected an incomplete process
assumption, but a dependent startup was attempted and failed; the old served artifact was also
rejected. Measured identity and sequential successful guards preceded the verified activation.
The later pass did not erase those failed attempts or substitute earlier candidate evidence.

Token totals, avoided API cost, history and service-health examples remained labelled samples.
Live hardware did not establish complete usage accounting or realized savings, and the broader
redesign and model controls remained separate work. Physical phone hardware, machine reboot and
long-duration outages were not tested. This was a qualified measurement change, with protected
backups and targeted recovery, rather than a claim that every preview function was complete.

## Quiet background updates without hiding failures

After hardware readings became live, ticking ages and repeated healthy-state controls competed
with the values people wanted to read. The correction made routine refresh quiet while keeping
actionable stale/unavailable notices and retry. Hidden views paused, unchanged values avoided
redraw, and bounded future deadlines replaced second-by-second freshness narration. Established
source collection intervals and authorization remained intact.

A short pre-change cost sample supported retaining those intervals. It measured cached response
latency and local process activity, with no idle comparison isolating incremental polling cost.
Browser and remote CPU were unmeasured. Removing visible chatter was not presented as a measured
end-to-end performance improvement.

Review exposed a real optimization bug: denied access cleared the screen without resetting the
render cache, so identical data stayed hidden after recovery. Routing clears through the same
render path fixed it. Positive content assertions then replaced misleading geometry evidence
from empty placeholders. A separate focus test expected one exact destination after Retry;
independent timing cases showed valid native blur differences, no hidden focus and a visible
next keyboard target. That fixture issue required no product change.

Focused browser checks, actual natural refreshes and independent post-activation review passed.
The final served artifact matched the reviewed HTML, while the existing process and backend
code remained unchanged. Source agreement, retained details, reload, appearance and phone-sized
layouts passed. Backups and targeted HTML recovery were preserved without a restart or rollback
exercise. Physical phones, machine reboot, prolonged outages and long-duration cost were not
qualified. Sample usage, cost, history, service-health examples and model controls remained
illustrative; this completed the quiet-refresh correction, not the broader production redesign.

## September 10 retrospective — a calmer interface with real measurements

An approved dashboard concept became the main interface while preserving its existing
workspaces, controls and privacy boundaries. Clearer navigation, visual hierarchy and persistent
presentation choices reduced clutter. The migration kept actual business behavior behind the
new design rather than replacing it with prototype interactions.

Read-only observations replaced sample resource and usage figures. Shared collection and quiet
refresh limited repeated work, while missing sensors and incomplete usage coverage remained
explicit. Retained input/output counters supported a dated, equally weighted price comparison
in local currency. The result was an API-equivalent estimate, not realized savings or complete
lifetime accounting.

Independent review found that a replayed action receipt could appear to be a new measurement.
The corrected boundary required a subsequent status observation. Other fixes covered incomplete
responses, contradictory capacities, unknown values shown as zero, loading-state recovery and
keyboard-link continuity. Real long content also exposed a phone overflow missed by simpler
fixtures; the final wrapping correction passed with that content present.

Focused negative and action fixtures, exact activated-artifact checks, natural observations and
independent runtime review passed. Final live interface checks covered navigation, controls,
reload, appearance and phone layouts. Maintained operating knowledge was verified separately.
Backups and targeted recovery remained private; destructive actions, physical-device certification,
whole-machine reboot and prolonged outages were not tested. This completed the bounded interface
migration while retaining explicit limits on the data it could measure.

## September 11 retrospective — when a model loaded but the editor still failed

A local model dropdown initially looked like a catalog problem. The first real selection instead
revealed two separate runtime contracts. Shared-memory admission improved after competing work was
paused, but percentage-based KV allocation still consumed the protected host reserve during load.
After that was bounded, the model became healthy yet rejected the editor's structured Responses
history even though a plain-text probe succeeded.

The repair treated resource readiness and protocol readiness as separate gates. Ordinary profiles
without an explicit cache budget received a bounded default, while profile-specific tuning remained
intact. A narrow adapter handled supported text and tool history only for the incompatible runtime;
native structured handling stayed native and media failed closed.

Focused tests and the full controller suite passed, the selected model cold-loaded with substantial
headroom, and the real editor produced durable assistant messages. Service persistence was verified,
while a machine reboot and exhaustive loading of every listed model remained explicit limits. The
main lesson was simple: a selector is not qualified until the chosen model both fits and speaks the
client's real protocol.

## Correcting host placement for a workstation-native coding lane

An early remote profile ran the coding client on the orchestration appliance while
borrowing a workstation GPU over a tunnel. That was technically local inference, but
it did not satisfy the stronger requirement that the coding client itself live on the
GPU workstation. The corrected lane moved the provider/catalog boundary into the
Windows client and reduced the request path to loopback client -> compatibility adapter
-> llama.cpp manager.

The manager exposed eleven selectable models and a real client run identified the
workstation-local provider before returning the requested marker. A fault-injection test
then killed the adapter child; its hidden logon supervisor restored service in seven
seconds. Reboot and exhaustive model cold-load testing remain explicit limits. The key
lesson is that inference location and agent-execution location are separate architectural
claims, and both must be verified when the requirement says "on this machine."

## Correcting an added local lane that accidentally replaced the default

The workstation-native implementation still contained a scope error: its provider was installed
in the ordinary user's client configuration. The backend worked, but every new normal task then
offered only local models. “Add a local instance” had been implemented as “replace the default
provider.”

Recovery started from the pre-change backup, restoring the normal client identity exactly. The
local provider, catalog, and desktop application data were then moved behind a separate launcher
and isolated client home. The resulting proof covered both sides of the requirement: the default
identity retained its original subscription model boundary, while the isolated identity enumerated
the local catalog and completed a real canary. Existing model services were left running; desktop
restart and the first interactive shortcut launch remained explicit user-visible checks.

The first repair attempt also exposed an activation hazard. A remote shell that received a script
line by line continued after a launcher preflight exception, leaving a partial change. The final
repair remeasured state and ran as one fail-fast script block. The durable lesson is that a new
provider requires a new client identity, and remote mutation must stop as a single unit when a
precondition fails.

## Adding remote control without turning it into remote inference

The separate workstation-local identity was useful at the desk but still needed to be reached
from another coding client. The retained design used the product's SSH app-server path over an
existing authenticated private connection. A login dispatcher selects the isolated identity only
for SSH-launched agent processes; it neither exposes nor forwards the model endpoint and adds no
credential or server authorization.

The first live canary uncovered a subtle configuration-precedence collision. Starting the remote
agent in the user's home made the ordinary configuration directory visible as project-local
configuration, so the wrong model name reached the local provider and failed. The correction moves
only home-start SSH agent processes to a neutral project folder. Other working directories and
explicit project selection remain untouched.

Batch tests proved both directory branches, and real remote turns reported the intended local
model/provider before returning requested markers. App-server discovery, unchanged authorization,
loopback-only listeners, the complete catalog, and running supervisors also passed. The desktop
connection picker and its first remote project remained an honest interactive limit.


## September 11 — interactive browser workspace with verified stop controls

An existing browser automation helper was brought into a private dashboard alongside
the actual website. A dedicated persistent browser provides the complete interface,
while the original helper supplies its existing controls. Opening the interactive
view pauses the helper; disconnecting releases input ownership while retaining the
browser session. Login, verification and account decisions remain manual.

The implementation reused a native display transport but added a per-display
authentication cookie, private application storage and one-use ownership tickets.
The web boundary retained its existing identity and same-origin checks. No raw
desktop-control or browser-debugging listener became publicly reachable.

Independent review found that changing persisted settings alone did not stop an
already-running script when its panel was detached. The correction waits for panel
recovery and verifies its live stopped state across all supported website hosts.
Late initial responses and overlapping close/open controls were also made explicit
regressions. Unconfirmed input-release cleanup closes the owned browser before a
new controller can be granted access.

Twenty-five isolated integration checks and five display-security checks passed.
They covered real extension loading, decoded browser pixels, native keyboard and
pointer input, single ownership, Stop, panel recovery, refresh, restart and small
layouts. The installed private dashboard then displayed the actual website sign-in
screen with the helper beside it. Provider login, human verification, authenticated
site actions and real automated runs remain untested. Source backups, exact artifact
checks and a reversible deployment were retained; no inference route changed.


## 2026-09-11 — Persistent reminders and automatic browser connection

A manually connected browser panel was replaced with an automatically connected,
interactive view. Attaching a viewer preserves the existing helper state. Deliberate
disconnect and close remain authoritative, and bounded recovery cannot take over
another controller. Review caught two races: a Stop action during recovery could
strand the view, and a second view's queued retry could undo a deliberate Close.
Both received focused regressions before activation.

A separate notifier was added for recurring human-verification reminders. It reads
minimal fresh observations, sends a fixed message to one configured private recipient,
and keeps messaging credentials outside the browser. Unknown observations suspend
delivery without pretending the condition cleared. Durable intent and distinct
accepted, failed and unknown receipts prevent ambiguous attempts from being replayed
in the same slot. Review also caught reminders bunching at a schedule boundary after
an outage; a minimum interval now prevents that burst.

The candidate passed notification scheduling, real extension, existing helper and
browser integration tests. A real elapsed five-minute test used a local fake sender.
After activation, exact served artifacts, actual game pixels, provider authentication
and ongoing observations without a viewer were verified. The release did not generate
a real challenge or send an external test message; phone reception and reboot remain
unproven. The existing authenticated browser profile was retained, with the helper
stopped after the necessary maintenance restart. Recovery preserves used delivery
state and keeps service rollback separate from account/session data.
## September 12 — making an official 120B model genuinely usable offline

Adding a large model was not a download exercise. A dormant acquisition service first made
the UI fail before inspection. Once restored, a generic scanner counted both serving shards
and a nested archival export, while its quantization rule did not recognize the official
checkpoint's format. The retained solution was deliberately narrow: exact model identity,
authoritative root-index selection and unchanged rules for every other model.

The model loaded, then failed its first answer because a reasoning parser wanted vocabulary
data that the isolated runtime could not fetch. Pinning and verifying that data locally kept
the no-egress promise. A final real-editor test uncovered unsupported modern tool wrappers;
preserving ordinary functions while omitting incompatible wrappers made both assistant text
and a shell-tool round trip work. Health checks were useful, but only the real client proved
the requested outcome.

## A workspace override can defeat an apparently correct model default

A local coding task failed on its first message even though its profile selected
the intended local model. Comparing effective configuration with the real working
directory against a context-free read exposed the mismatch: a higher-priority
workspace setting replaced the model while leaving the provider unchanged.
The profile looked correct because the earlier diagnostic omitted the context
that activated the override.

The correction removed only the conflicting model preference through the
application's supported configuration interface. Other settings and the original
desktop software were preserved. A separate background issue was also contained:
automatic task naming had entered model admission and could displace the user's
selection. Dedicated title requests instead received bounded text locally, with
zero inference tokens; unsupported naming formats could not trigger model loading.

Sixteen helper checks and twenty-four integration cases exercised the metadata
boundary and preserved foreground selections. Deployed title checks established
correct output and unchanged model/admission state. An earlier successful server-only task
had omitted the failing workspace and was insufficient. A corrected real first
turn used that exact context and inherited the intended local model/provider
without an explicit model override; it completed correctly without errors. This
server result was followed by user confirmation that the original desktop
offered the intended model before the first message. The user's subsequent
original-application task transcript confirmed a completed first reply using that
model and provider in the affected workspace.

The engineering lesson is to diagnose the effective configuration in the exact
execution context, including the origin of each setting, and to keep convenience
metadata outside the resource authority of the user's primary task.


### A second town without replacing the saved world

Expanded an existing browser game through scoped server policy and travel changes while reusing original assets. Player-journey checks covered interiors, shopping, saved rejoin and return travel. Permanent player state matched across deployment; the public browser reached the added town with its original music. The useful lesson was to bind release inputs before downtime and correct test navigation without redesigning content.


## 2026-09-13 — Original map compatibility in a sequential town expansion

The next town exposed a compatibility problem that a map allowlist alone could not solve: the server geometry differed from the original client in the town and one interior. The change projected only gameplay sections from the original data while retaining the original visuals and music. The other interiors already matched.

A numeric comparison initially passed while an incompatible XML numeric type remained. Independent review caught the server's typed parser requirement before activation; an actual parser check and exact regeneration then verified the correction. The release carried the map files with the server and scripts, preserved player saves across deployment, and retained reproducible source instructions without bundling original binary assets. Private browser coverage included interior travel, a purchase, saved rejoin, original audio and paid return travel. Public delivery and save preservation passed. An ordinary public shop sale funded the original cab fare; the new town then rendered with original music and restored the same saved inventory and stats on a fresh connection.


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


## Testing an FP8 coding model as an explicit local choice

A smaller, agent-focused mixture-of-experts model looked promising for long coding jobs, but a
model-card benchmark was not enough to judge its behavior in an agent harness. The candidate was
kept separate from existing choices and added without changing the default.

Testing moved from configuration checks to structured function-call extraction, tool-result
continuation, a long-context sentinel and a Codex file-edit probe. The protocol carried real read,
write and read-back calls, but the model selected a shell write instead of the requested patch tool
and attempted an unnecessary extra read. This supports protocol compatibility only; reliable
workflow obedience remains unproven.

The operational lesson is to qualify the complete artifact, runtime, parser and harness path.
Serving health alone cannot show whether an agent will preserve tool structure across turns, and a
large advertised context does not justify unbounded sessions. Explicit selection, narrow milestones,
structural workflow guards and truthful model-quality notes remain necessary.

## Sep 15 — A bounded autonomous coding profile on a local GPU

An existing local coding model gained a separate command-line agent profile while the workstation's normal assistant identities stayed intact. The profile pins local inference, clears inherited cloud-model credentials, exposes only project-oriented tools and enforces finite turns, tool calls, elapsed time, starting-directory safety and one session at a time.

The first end-to-end task exposed failures that a healthy endpoint could not: unnecessary delegation, followed by a confident completion message when write tools were unavailable. Explicit tool registration and structural removal of delegation corrected the harness. The final canary recovered from a missing file, searched and read context, wrote the requested value and verified it. A write outside the project was declined with no resulting file. Interactive terminal use and reboot persistence remain outside the measured evidence.

## 2026-09-18 — serving a hobby browser game to only one private network

A small request: a browser game reachable from every personal device, and from
nothing else. The engineering interest is entirely in the boundary, because the
obvious implementation is wrong. A static file server with a default
configuration binds every interface, so the game becomes reachable from the
local network and from anything routed to the host, while still appearing to be
a perfectly healthy private toy.

The launcher therefore resolves the node's address on the private mesh at start
and binds exactly that address. The exposure limit is enforced by the socket the
process owns, not by a firewall rule that a future edit could widen or forget.
An explicit override exists so a wider bind is always a deliberate act rather
than a default. Nothing in the page is fetched at runtime, so the game works
with no outbound network at all, which also removes the supply-chain surface a
convenience CDN would have added.

Two lessons came from verification rather than from design. First, a browser
partially executes an inline script that fails a syntax check, so the page
appeared to work while part of its logic never loaded; the reliable check is to
extract the script body and construct a function from it, which is now a
standing part of the test harness. Second, after the persistent service unit was
enabled, the endpoint answered successfully while the unit itself was crash
looping, because a manually started copy still held the port. An answering
endpoint is not evidence that the intended owner is serving it; the owning
process has to be identified.

The rules of the game itself were encoded as headless assertions against the
page script inside a sandboxed context with a stubbed document. Several failures
turned out to be wrong assertions rather than wrong code, which is the useful
argument for testing game logic outside a browser: the disagreement forces the
rule to be written down precisely.

Not tested: a second physical device on the mesh, so cross-device latency and a
real phone touchscreen layout remain unverified. Delivery is plain HTTP inside
the private mesh; the hostnamed secure form depends on mesh certificate
settings that were not part of the request.

## 2026-09-18 — turning the mesh-only game off, and keeping the record honest

The owner played the mesh-scoped browser game once and then asked for it to be
stopped. What is worth writing down is not the stop itself but how it was
performed: the rollback path that had been documented at delivery time was
executed exactly as written, and each claim in it was measured instead of
assumed. The service went to disabled and inactive, the mesh-address listener
disappeared, no server process remained, and a request that had returned success
a minute earlier was refused.

Nothing was deleted. The page, the launcher, the tests, and the service unit all
stay in place, so a single enable restores the delivered state. For a hobby
service that is the right trade: stopping is reversible and needs no rebuild, so
the verification evidence collected at delivery stays valid for the next start
rather than expiring the moment the process exits.

The durable lesson concerns documentation rather than operations. Verification
evidence describes the state at the moment it was gathered, and stays true as a
historical claim even after that state ends. A reader who finds the record later
has no way to distinguish "measured and still running" from "measured and long
gone", and for something that once listened on a network address those two read
very differently. Any record of a network-exposed component now carries an
explicit statement of whether it is running at the time of reading, updated when
that changes.

Not tested: whether the restored state behaves identically after a host reboot
while disabled, since the unit was never re-enabled to check.

## 2026-09-18 — a full arena survival game with nothing downloaded

A large request in one sitting: a browser survival arena game with auto-firing
weapons, a scaling swarm, experience and upgrade choices, a timed boss, sound,
and touch control — delivered as three plain files with no build step.

The constraining decision was to download nothing. Every sprite is painted into
an offscreen canvas during boot, including a white-overdraw variant of each one
that serves as the hit flash, and every sound is an oscillator or a filtered
noise burst built on the first user gesture. That removes both the supply-chain
surface a content delivery network adds and the failure mode of a game that
cannot render because a request failed. It also made the whole game testable
without a browser, which turned out to matter more than anything else here.

Two harnesses were built rather than one. The first evaluates the real page
script in a sandboxed context against a stubbed document, canvas, and audio
surface, and asserts both the game rules and the feature checklist. The second
plays eight simulated minutes, watches for thrown errors and unbounded entity
growth, then probes the boss schedule deterministically. Both found real defects
that no amount of reading the code would have:

1. A reference to an undeclared variable inside one weapon's branch survived
   every static check and threw only the first time a player equipped that
   weapon. A syntax check cannot see an identifier that only exists at runtime,
   so every branch that touches a new subsystem has to be executed.
2. Pause set a state flag that only the frame loop honoured, so a direct
   simulation call advanced the clock while the game said it was paused. The fix
   moved the guard into the function that mutates state, which closes the bypass
   for every present and future caller.
3. A population ceiling checked in the continuous spawn loop was walked around by
   the scripted waves and by boss summons, and the field ran twenty percent over
   its intended cap. Enforcing the limit inside the allocating function turned it
   into a single invariant instead of a per-producer convention.
4. One failing assertion claimed the second boss never arrived. The code was
   right: a live boss intentionally suppresses the next spawn so two health bars
   never stack. The test was rewritten to state the actual rule. This is the
   useful counterexample to trusting a red test, and the reason a failing
   assertion about a design rule gets re-read before any code is edited.

Not tested: no real browser session was available, so frame rate on this
hardware, cross-device latency, and a real phone touch layout remain unverified.
The harness proves logic and draw-call correctness, not visual quality, and audio
was exercised only as a mute-togglable surface without an audio context.

## 2026-09-18 — stopping the arena game, and applying the running-state rule on purpose

The owner played the generated-asset arena game and asked for the server to be
stopped. The notable part is that nothing new had to be worked out: the rollback
path written at delivery time was executed exactly as written, and each claim in
it was measured instead of assumed. The service went to disabled and inactive,
its autostart link was removed, the mesh-address listener disappeared, no server
process remained, and a request that had succeeded moments earlier was refused.

Nothing was deleted. The page, the launcher, both test harnesses, and the service
unit all stay in place, so a single enable restores the delivered state and the
verification evidence collected at delivery stays valid for the next start rather
than expiring when the process exits.

This was the first time the running-state rule recorded in the earlier
mesh-scoped serving entry was applied as a rule rather than discovered as an
afterthought: verification evidence describes the state at the moment it was
gathered, and a reader who finds the record later cannot distinguish "measured
and still listening" from "measured and long gone". For anything that once held
a network address, those read very differently, so the record now says which.

Not tested: whether the restored state behaves identically after a host reboot
while disabled, since the unit was never re-enabled to check.

## 2026-09-18 — painting a whole world at boot so nothing had to be downloaded

The request was a browser game with a real visual payoff, where the art is
genuinely made rather than assembled from default shapes, and where nothing is
fetched at runtime. Those two constraints together decide the architecture: the
assets have to be painted in code, at start-up, into offscreen canvases.

So the sun is a radial gradient with horizontal bands punched out of its lower
half and a halo around it; the mountains are seeded ridgelines stroked with a rim
light; the palms are layered quadratic blades whose tips pick up the colour of
whichever side the light comes from; the traffic cars get a side-to-side shading
ramp, a trapezoid of rear glass with a reflection streak, and tail lights drawn as
a dark housing plus a blurred bright core. Every sprite also gets a white-overdraw
twin used as its hit flash. Then the finished frame is downsampled, blurred, and
added back with an additive blend, which is what makes the neon read as emissive
rather than as bright paint.

The other decision was the projection. A road built from segments, where each one
is a trapezoid between two projected endpoints, gives real hills, real curves, and
correct overlap ordering for roadside objects, and it looks three-dimensional for
a few hundred lines of arithmetic. The curve data doubles as the minimap outline,
so there is never a second description of the world that can drift out of sync.

Both harnesses found defects that reading the code could not:

1. The roadside registry stored some entries as a wrapper object and some as a raw
   canvas, and the render call unwrapped them with an inline "either one"
   expression. Every entry type that happened to lack the field silently passed a
   plain object into the canvas API, while all the others looked perfectly fine.
2. The minimap cached its polyline as a property on the 2D context object, and a
   local variable inside the same function shared the name of a module-level
   drawing helper. A rendering context is not general storage, and the read came
   back as something with the wrong shape.
3. A centrifugal force could reach twice the steering rate, so the tightest
   corners were not difficult, they were unholdable. This presented as four
   failing "keyboard input" tests, and the input code was innocent.
4. Checkpoint gates were de-duplicated by index-modulo, where the modulo equalled
   the spacing between gates. Every gate therefore looked like the same gate: at
   most one could ever fire in a run, and it was usually the start line handing
   out a free bonus.

Not tested: no real browser session was available, so the art direction and the
frame rate on this hardware remain unverified. The harness proves logic, draw-call
volume, and that generated canvases are actually blitted, not what the image looks
like. Cross-device latency and a real phone touch layout are unverified, and audio
was exercised only as a mute surface without an audio context.
## A practical sparse model for local web chat

We added a 25B-class mixture-of-experts vision-language model to a workstation
chat interface through a policy alias. The alias bounded context at 32K and
carried explicit sampling defaults. Validation covered exact text generation,
structured tool invocation, and full accelerator residency at roughly 18 GB.
The exercise reinforced that catalog presence is only the start: the exact
user-facing alias needs capability, context, and memory checks of its own.

## Moving the sparse model between two local systems

After qualifying the model on a discrete-GPU workstation, we repeated the work
on a unified-memory system through its guarded inference path. The switch waited
for an idle boundary, then proved catalog discovery, exact text, structured tool
calling, and the actual web-chat route. The model occupied roughly 18 GB and left
ample headroom, showing why deployment evidence must be collected independently
on each hardware and routing topology.

## Coordinating two local model lanes safely

A large coding model refused to start because a separate chat model still held
unified memory. The fix coordinated both lanes through the chat runtime's
serialized idle control, verified that residency was empty, and retained the
coding model's independent memory floor. During the live test, an active chat
request finished naturally before handoff; the coding request then completed.
This turned a truthful resource refusal into a safe automatic transition without
weakening either lane's protections.

## Baking the art instead of drawing it, twice

The fourth browser game in this line was the first where the request was about
the asset pipeline itself: make the pictures look drawn, without downloading or
fetching anything. The answer used both routes at once — pre-baked PNG atlases
produced off-line by a deterministic script with a separate emissive pass, and a
procedural drawing path retained for every one of those images.

It is also the most honest example in this repository of a harness finding real
defects rather than confirming intended behaviour. Deleting an atlas exposed a
fallback path that had never once executed and contained a scope error. A palette
helper that passed every assertion on its input table formatted a colour
containing `NaN` and painted nothing. A blank-frame check reported failure while
the renderer drew, because the measurement object was not the drawing object.
Two of the failures were not code defects at all but design geometry: hull
pressure that scaled faster than the player could swim out of it, and a maximum
depth rating shallower than the depth where the boss spawns.

Details in [case-studies/generated-asset-abyss-diver.md](case-studies/generated-asset-abyss-diver.md).

## The browser that was already installed

A delivery record for a browser game stated that the page had never run in a
browser because none was installed. That was false: a headless Chromium sat in an
automation framework's cache, and a DevTools WebSocket is a complete automation API
without any driver package. A fourth harness now drives the delivered page at the
same address a player uses, and asserts that every request it makes stays on the
machine it came from.

It found a defect the three headless layers could not. Pixel probes had been
running before a game existed, so the canvas read pure black — the title screen is a
document overlay and nothing draws on the canvas until a run starts — which looked
exactly like a rendering failure and was instead a measurement-ordering error.

Details in [case-studies/the-browser-that-was-already-installed.md](case-studies/the-browser-that-was-already-installed.md).

## The manifest has to arrive with the picture

A local coding workflow moved draft image creation to a separate consumer GPU so the
large coding model did not have to be repeatedly unloaded. The image worker accepted a
small data contract and owned the generation graph; its output stayed in review staging
instead of becoming a game asset automatically.

Independent review found that a successful image hid several lifecycle gaps: identity
validation happened after path construction, concurrent calls could both submit, failed
process inspection looked like an idle machine, and a crash could expose the PNG before
its manifest. The corrected design validates before touching storage, shares one lock
with the vision worker, preserves uncertain submission state, checks actual model files,
and publishes the image and provenance record as one atomic directory.

The final evidence included a fresh decoded image, exact replay without regeneration,
conflicting and oversized request rejection, lock contention, path-escape rejection,
poll-loss recovery and restored accelerator headroom. The image remained a draft. Full
write-up: [case-studies/durable-local-asset-staging.md](case-studies/durable-local-asset-staging.md).

## A faster model was not the same as better art

The first local image proof established safe staging but looked generic. The answer was
not to expose every sampling control. The worker gained a second reviewed profile: the
fast distilled graph remains for drafts, while a base graph spends more steps on
presentation candidates. Profile choice becomes part of request identity and provenance,
so an old job cannot silently change its rendering contract.

A fresh high-effort image had visibly stronger detail, lighting, composition, depth and
scale. It also revealed the limit of that claim: the vehicle was attractive key art but
not an exact gameplay submarine. The output stayed in review staging, and the machine's
model residency was released only after its queue was proved idle.

## Measuring pictures instead of describing them

A locally generated browser game reported a white band across the frame and flare lighting
with no warmth, while every suite stayed green: none of them looked at pixels. The census
that replaced opinion-level review now drives the delivered page with real input events and
asserts properties of the frame itself, including that no uniform bright row exists anywhere
in it.

Three of the four causes were measurement errors rather than design errors. The render path
sized itself in backing-store pixels after a scale transform, so at one viewport it left an
unpainted strip where additive bloom accumulated to white, and at another it over-covered
and hid the bug. The lamp mask was greyscale, which a browser decodes as fully opaque, so
the light pool subtracted a square. The flare stops kept a high blue channel, so an additive
layer could never read warm regardless of its nominal colour.

The fourth was the test. It decided a run had started by matching a timer pattern that the
idle title screen already satisfied, so it drove a game that did not exist, and it asserted
darkening with a ratio that a live flare lifts. Liveness is now overlay visibility and
darkening is no longer asserted from frame pixels at all — the luminance median named here sits on the black floor and ordered frames by sampling noise, so the renderer's own darkness rule is asserted deterministically instead. A measured note worth keeping: separating a character from
a glow field needs a dark edge, not a light one, because the character sits inside its own
light. Full write-up:
[case-studies/pixel-level-visual-qa.md](case-studies/pixel-level-visual-qa.md).

## The regression that looked like correct coverage

A polish pass on a locally generated browser game fixed an unpainted strip and, on the
next line, broke scaling in a way that no test could see. The renderer's scale factor
was derived from the frame size that the factor itself had produced, so it evaluated to
exactly 1 everywhere: a 960x600 patch on a 1920x1200 store, and a camera-centred player
at device x=480 on a 390-wide phone canvas. Argument validation stayed happy because
every number was finite, the frame was not blank, and at one viewport size the wrong
scale over-paints so completely that it is indistinguishable from correct coverage.

What replaced opinion is a geometric invariant: the device-space extent of every
frame-sized paint must equal the backing store, asserted at desktop, high-DPR and phone
sizes in a validating stub context and again in a real browser whose drawing context is
instrumented before the page's own script runs, counting pixels that still equal the CSS
background. Both were mutation-tested - restoring the bad expression fails fifteen stub
assertions and nine live ones - because a regression test that cannot fail is
documentation rather than a test.

Two smaller corrections came from the same review. An outline pass drawn from a sprite's
own alpha mask did not mirror with the sprite, so with asymmetric art its fringe sat on
the wrong side of the hull whenever the player faced left. And a visual test that decided
whether a frame was playable by matching overlay headlines in page text now reads the
computed visibility of the overlay that blocks play. The review also deleted an empirical
pixel claim that five different statistics had each failed to support for a different
legitimate reason, replacing it with the renderer's own arithmetic rule asserted in a
stubbed frame.
Full write-up: [case-studies/canvas-scale-invisible-to-validation.md](case-studies/canvas-scale-invisible-to-validation.md).

## September 2026 — Service truth and durable recovery

A reliability review separated interface availability from useful service readiness.
Existing metric history survived collector restoration, and an explicitly authorized
model handoff required proof of idle requests, queues and ownership. Local inference
and desktop/phone views then agreed with the measured runtime.

Related browser recovery work exposed missing container-platform packet layers and
a database-locking hazard introduced by a raw descriptor check. Production browser
connections and protected-state preservation passed, as did durable recovery and
duplicate handling in staging. An older uncertain incident remained quarantined.
Native production entry, group navigation, reload, scoped access and error/retry
passed on desktop and phone layouts. Real provider login, CAPTCHA completion and
ordering remain untested. See [the case study](case-studies/service-truth-and-durable-recovery.md).

## September 2026 — Request acceptance and source eligibility

A media request was accepted and monitored, yet no transfer followed. Tracing the
request into the downstream decision showed that matching original-language listings
were rejected by a single-language audio policy. The user wanted original audio with
subtitles in a different language. The existing audio policy rejected that preference, and the
subtitle target was unset.

The scoped policy repair removed the language rejection while preserving shared
policies and source-health checks. Bounded download attempts were initiated, including
a stopped candidate whose intended file selection was checked before transfer. The
initial attempts transferred no content bytes; a later alternative began a slow real
transfer. After review, file selection expanded to the requested episodes while
promotional entries remained excluded. The alternative later stalled again;
completion, actual tracks, import and playback remained unverified. This separated a repaired eligibility decision and measured
progress from a completed user outcome. See
[the case study](case-studies/request-acceptance-and-source-eligibility.md).

## September 2026 — A primary-model change needs agent-level evidence

An owner-directed primary-model replacement reused a retained local candidate and
preserved the preceding runtime for rollback. Earlier model-promotion failures
made a greeting or throughput result insufficient acceptance evidence: the useful
question was whether the deployed agent could execute tools, recover after a
correction and release a disconnected request without disturbing another task.

The deployed agent recovered from a missing path, read the intended file and
handled a correction within the same session. Normal output and streaming and
nonstreaming disconnect checks produced durable exact-request cancellation proof.
A competing runtime start was rejected live; a memory-floor refusal was tested
in isolation. Those layers remain distinct evidence. Inference stayed local,
agent configuration was preserved and updated operating instructions were read
through the agent's documentation boundary.

A natural scheduled calculation completed with an opened, hashed result. Its
durable receipt distinguished suppressed delivery from sending, and disabling
the disposable job cleared its next run without changing existing jobs.

A controlled stop released memory, and a supported cold start reached healthy
before the existing interface timeout. Fresh generation and idle-state readback
then passed. This exercised lifecycle controls; the interface action and host-boot
admission behavior were not tested.

Activation and these behaviors passed, subject to a 72-hour probation.
Long-context fill, host reboot, external test delivery and
72-hour stability remain unproven. Rollback retains the previous runtime and
reviewed program/routing artifacts while preserving used agent state.


## September 23, 2026 — Reusing model residency across applications

A local editor integration had treated an already-resident large model as a separate deployment. A bounded repair reused the existing inference service while preserving separate conversation histories, application memory and tool authority. Another model selection could no longer automatically unload a service shared by both applications.

The important compatibility boundary was interruption: the applications used different request formats, so merely changing a destination would not preserve exact cancellation. The repair introduced proxy-owned request identifiers, propagated disconnects before the first response, and limited the supported request surface to operations whose ownership could be verified. Unsupported operations failed explicitly.

Isolated checks covered malformed requests, cancellation before and after response headers, request ownership and refusal to unload the shared service. Live verification passed a real editor file-tool cycle, an assistant response, and cancellation of one overlapping request without terminating the other. A first real-client attempt revealed an overly narrow tool-declaration check; the corrected compatibility boundary passed its retry while retaining server-execution restrictions. Accepting a declaration was not presented as proof that every tool capability worked. Maximum-context behavior, sustained shared load, reboot behavior and multi-day stability are outside the qualification claim. This retrospective does not publish runtime configuration or deployment instructions.


## September 23, 2026 — Keeping restored context within its project

A simple connectivity prompt unexpectedly triggered diagnostics for an unrelated project. The cause was a lifecycle hook that promoted a shared home checkpoint into current instructions. An earlier project fixture had missed this entry point.

The correction refused shared-root checkpoints, required project-contained paths, and treated restored text as background rather than a new task. Per-prompt guidance also addressed conversations that had already received stale automatic context. Existing execution controls remained in place.

Focused tests covered valid restoration, missing paths, aliases, cross-project symbolic links and bounded context. A live connectivity prompt then produced a brief reply with no tool actions. An ephemeral replay of the affected history also returned a brief answer without tools. Original project notes and conversations were preserved. The lesson is to test the ordinary user entry point and distinguish retained context from present authorization.


## September 23, 2026 — Bringing a visual command view into Home

The owner wanted a command deck with immediate visual impact, but also wanted it to belong
to the existing operator Home. The first visual pass missed that relationship: its styling
felt disconnected from Home, and its animation did not make the underlying system clearer.
The owner rejected that direction before treating the feature as finished.

The redesign used Home's established light shell and a local image of the hardware as
its visual anchor. A graphite system map and restrained status lights replaced the
generic orbit treatment. Connection motion now follows a verified current health
refresh, while partial, stale and failed readings remain distinct. The view stayed
inside Home's navigation and access boundary. At that first release, it read selected
status but showed no job events and operated no services.

Live browser testing also caught a navigation action that left the Deck visible after
returning to Overview and fresh response envelopes with missing sensor values that
looked fully current. Both were corrected before release. Sixteen browser checks then
passed against the restarted service and the exact served assets, including error and
retry, late responses, direct reload, keyboard use, dark appearance, reduced motion and
simulated phone widths. A physical phone and long-duration availability were not tested;
the owner's visual judgment remains the final test of the aesthetic direction.


## September 23, 2026 — Giving the Deck real activity

The Home-native health view still missed the original promise of watching real work
unfold. Its verified health pulses could make the scene feel alive, but a healthy service
is not evidence that a job is running. That gap was recorded as a correction to the
first release rather than hidden by its passing health checks.

The follow-up reads existing local coding and research run histories into a read-only
activity stage. Traces reflect observed progress, failure and attention; a replay of
dated history is explicitly labelled as replay. Selected evidence gives each event
context, and an optional full-screen view gives the activity room to breathe. No
service controls or generated job events were added to make the scene appear busy.

No new job appeared in the two tracked feeds during the build window. The acceptance
boundary therefore uses real dated run history for source truth and simulated
transitions to exercise states that did not occur live. Those checks cannot establish
how every future live job will look, so the activity stage must keep replay and current
observation distinguishable.

## September 25, 2026 — Captions as a playback performance dependency

A slow-seeking playback report exposed a less obvious dependency: the caption
format can determine whether the player must convert video. A separate gap in
the same library meant some available episodes had no English captions. The
repair supplied text captions where needed and checked the player's selected
track across the affected local library. Original video files stayed intact.

The evidence supports caption availability and selection, while individual
dialogue timing still needs playback judgment. The lesson was to verify the
user-visible track decision and file integrity, not just the subtitle
download result.

## September 25, 2026 — A browser view that follows the user

A private dashboard's persistent browser was safe to control from one view, but a second device had to wait for a manual disconnect. The repair made the newest authorized view take over after the old input connection released its keys and pointer. The old view stops retrying and may reclaim control deliberately. The browser and its helper remain one shared instance, not simultaneous controllers.

Native-browser fixture checks exercised switching, retake, refresh and narrow layouts. They also caught close-event ordering defects before activation. The real browser returned after the service update, although the required restart left the helper stopped. An actual second live viewer was not attached because it would have displaced the owner's active view. [The case study](BROWSER-VIEW-HANDOFF.md) keeps those evidence boundaries explicit.


## September 26, 2026 — A spoken task needs an execution path

The first local voice experience could speak an answer but lacked the agent's
tool loop. A follow-up addressed that capability gap and gave the user more time
to finish an utterance. Review required exact consent for each pending command,
new idle evidence after a stop request, and no automatic replay of uncertain work.
Focused protocol tests, real artifact readback, browser speech with a deliberate
hesitation, exact approval and playback, and live interruption passed. The
longer approval wait exposed an audio receive-limit mismatch that was corrected.
Final interface regressions and served-page checks passed while physical acoustics
and sustained use remained outside the evidence. The [retrospective](case-studies/voice-agent-tasks.md)
explains why fluent prose and a completed tool label were insufficient evidence.


## September 26, 2026 — Patient conversation in a native voice channel

A native messaging voice transport exposed a different integration problem from
a browser microphone: recognizing fragments quickly did not establish when the
person had finished speaking, and stopping a reply must not cancel agent work.
The revision combined patient turn completion, explicit speaker ownership and
a dedicated audio worker while retaining the existing agent. Review also found
that resource admission needed to remain held through actual producer cleanup.
Focused checks, scoped activation and a real local speech fixture passed. The
fixture used a separate authenticated agent interface and an audio sink; it did
not establish an actual channel call. The [retrospective](case-studies/native-channel-speech.md)
records that evidence boundary.


## September 26, 2026 — A real call exposed an early-event gap

The first physical voice attempt joined successfully but did not respond to
speech, although typed requests still worked. The receive investigation found
that identity events could arrive before their consumer subscribed. The
correction captures authoritative identity during connection setup and retains
strict rejection of unknown or stale speakers. Focused checks and a native
receive probe passed before scoped activation. A physical retry remains pending;
those fixtures do not prove a complete real-call outcome. The
[follow-up](case-studies/native-channel-speech.md#when-the-first-real-call-was-silent)
records the failed attempt and the remaining acceptance boundary.


## September 26, 2026 — Recognized speech still needed a usable reply

A later physical attempt delivered spoken input to the agent, resolving the
earlier receive uncertainty. The reply was slow, and the user reported silence.
The investigation separated model response time, visible text held behind audio,
and whether sound reached the listener. A narrow change keeps conversational
answers brief and moves final text through existing delivery bookkeeping before
awaiting playback, while retaining tools, approvals and task ownership. Focused
native checks passed and scoped activation was verified. The owner then confirmed hearing the reply on a fresh greeting. Its answer
was ready in 4.7 seconds and text was visible before audio began. This is one
observed successful exchange, not a controlled benchmark or a general guarantee.
The [retrospective](case-studies/native-channel-speech.md#when-recognition-worked-but-the-reply-did-not)
records why these are separate acceptance questions.


## September 26, 2026 — Conversation naming competed with speech

Browser speech exposed several boundaries: automatic naming competed with
synthesis, faster production overflowed a bounded queue, and cancellation lost
a completion marker. Instrumented playback passed after those corrections, but
the user still heard stuttering. The reopened investigation found automatic
memory reasoning during playback and premature listening transitions in the
browser. A scoped memory policy and a small playback cushion now address those
paths while preserving recall, tools and approvals. Two nontrivial browser turns
now pass without scheduling gaps or errors, with no automatic memory reasoning
observed in the separate log window. The owner then confirmed smooth playback
for both replies in a renewed physical retry. Sustained-use testing remains open. The [case study](case-studies/voice-agent-tasks.md#when-auxiliary-work-delayed-speech)
records why a clean synthetic trace cannot overrule a failed listening retry.


## September 26, 2026 — Leaving voice without abandoning work

A follow-up requirement separated a voice page's lifetime from the task it had
already admitted. The correction retains task ownership while allowing capture
and playback to detach, then restores the same task and pending decisions when
the owner returns. Review caught a reconnect ordering race before activation.
Focused checks and a deployed browser canary passed: one real task survived
multiple attachments and its result returned without repeating work or old audio.
The [case study](case-studies/voice-agent-tasks.md#when-the-page-left-before-the-task-finished)
records why reconnecting must restore state without repeating an action.


## September 26, 2026 — Keeping a chosen voice responsive

An accepted voice preview answered a question about sound, but left responsiveness
unproven. A subsequent experiment measured real incremental audio, interruption
and the next reply. Dependency and cleanup defects were corrected before the
selected voice reached the interface. The
[case study](case-studies/voice-agent-tasks.md#when-a-good-preview-was-not-enough)
explains why timbre and streaming quality needed separate evidence.

## September 28 — Separate audio-studio qualification on ARM64

VoiceStudio was installed in a native CPU environment after source inspection found
that its published containers and CUDA dependency selection did not qualify this
architecture for GPU use. Upstream dependency pins were retained. A short preset
narration produced valid watermarked audio; native build-tool selection and an
offline watermark-cache gap were diagnosed along the way. The existing conversational
voice workflow was preserved. A synthetic-reference clone, completed browser
synthesis/playback, failure/retry, duplicate-action prevention and refresh/restart
recovery passed. CPU rendering remained slow; GPU acceleration and subjective
voice quality were not qualified. See the [audio-studio case study](case-studies/native-arm-audio-studio.md).

## September 29 — Observable agent handoff

A small local worker/reviewer pilot exposed mismatched approval, cancellation and task-disposition semantics. The qualified design separated execution from settlement and publication, retaining uncertain outcomes for inspection. A complete harmless task, independent review and browser checks supported the result. See the [retrospective](case-studies/local-project-coordination.md).


## September 29 — Prevent the next invalid task

A rejected projectless task exposed a gap between normal creation and agent admission. The repair enforced valid assignment before execution and at storage, then qualified explicit recovery independently of recurring scheduling. A private password form also treated lost acknowledgements as unknown outcomes. The [retrospective follow-up](case-studies/local-project-coordination.md#follow-up-a-task-must-be-valid-before-an-agent-receives-it) records the checks and their limits.


## September 29 — Ownership changed before verification

A committed result was misclassified as uncertain when handoff verification used the former owner's permissions. Reading through the new owner's authority fixed the boundary without widening access. A fresh ordinary task qualified delivery; separate review-quality limits remained visible. See the [retrospective](case-studies/local-project-coordination.md#follow-up-verify-a-handoff-as-the-new-owner).


## September 29 — Keep the reviewer on the assignment

An authorized follow-up corrected invented review criteria and missing verdict handling. One bounded correction, persistent attempts and turn-bound cancellation kept the protocol controlled. Existing tasks passed review without repeating work; model judgment remains fallible. See the [retrospective](case-studies/local-project-coordination.md#follow-up-stop-reviews-from-inventing-the-assignment).


## September 29 — A usable team needs ownership and receipts

A bounded game-prototype workflow combined coding, generated artwork and review behind one request. Real qualification exposed assumptions about task ownership and delivery before completion could be trusted. Preserved attempts, exact consent and explicit uncertainty were as important as the preview. See the [retrospective](case-studies/local-project-coordination.md#follow-up-make-a-small-team-usable-from-one-request).


### Standing authority with exact receipts

Repeated routine game prompts were replaced with task-bound one-operation decisions. Review preserved protected questions, rejected a global-state fallback, and exercised dispatch races and actual local tool output. The change improves workflow continuity while keeping unknown outcomes visible.

### From small image quotas to complete game inventories

A larger game request exposed arbitrary limits spread across the interface and coordinator. The workflow was revised to plan the needed artwork, preserve progress between sequential items, and feed confirmed browser defects through bounded repair and rechecking. The retained evidence distinguishes generated assets, working code and verified gameplay.


The game workflow then exposed two different failure classes: authority that did not reach the file tools, and completed review evidence rejected for its representation. The repairs broadened task permissions under an explicit owner grant and reused verified work. Restart qualification also caught a base artifact missing existing fixes. These are measured operational repairs; they do not establish final game quality.


A noisy task transcript exposed a retry classification error: a permanently unsupported optional stream kept reconnecting even though saved-status monitoring worked. A one-time informational fallback preserves real errors and completion evidence while eliminating repeated warnings. Existing work reaches a natural stopping point before the adapter is reloaded.


## September 29 — Preserve productive work and let the local agent repair it

A fixed elapsed deadline cancelled a project after code was saved, and a generic
cancellation hid the cause. Owner-directed removal of the deadline preserved Stop
and transport checks. The same project resumed from saved work. Schema/browser
correction and rejected reviews gained an explicit agent repair cycle, with distinct
turn identities, backups and fresh verification. Unknown effects remain fenced.
See [project repair without clock cutoffs](case-studies/project-repair-without-clock-cutoffs.md).


### 2026-09-29 — An explicit exception for one queued batch

The owner made a machine available after the usual work window. A project-bound scheduling exception let the existing local worker proceed while preserving resource and stop checks. Twelve behavior checks and independent review preceded a naturally completed, provenance-verified image and the next item's automatic start. The batch remained ongoing; this was acceptance of the scheduling behavior, not acceptance of the game. See [the project recovery case study](case-studies/project-repair-without-clock-cutoffs.md).


### 2026-09-29 — Separating renderer intent from user acceptance

Inspection of an unfinished game found a reproducible startup error despite three-dimensional rendering code. The measured failure, mobile-layout limit and requested click-first interaction model were passed into the worker's project notes and reviewer inputs. The source and frozen artwork were preserved. This is a corrective handoff with implementation still pending, not a working-game claim. See [the project recovery case study](case-studies/project-repair-without-clock-cutoffs.md).


### 2026-09-29 — Preserve the image when its assessment is malformed

An artwork stall was traced to invalid assessment formatting, followed by an unexpected local runtime response channel during qualification. The repair constrained output, preserved raw provenance, distinguished a rejected completed assessment from uncertain work, and reused saved artwork. The recovered item and natural batch continuation were verified; unfinished game acceptance remained with the local agent. See [the project recovery case study](case-studies/project-repair-without-clock-cutoffs.md).


### 2026-09-29 — Replace rejected placeholder art with native geometry

A classic-location recreation moved from generic procedural scenery to native assets after direct user rejection. Model-decoder and disconnected-stair failures were measured and corrected; browser evidence distinguishes fixture-assisted resource checks from a later complete mouse-only quest journey and unfinished full-game acceptance. See [the visual fidelity case study](case-studies/visual-fidelity-beyond-placeholder-art.md).


### 2026-09-30 — Verify complete animated bodies and decoded sound

Direct user feedback reopened character and audio acceptance. Shared body pivots, consistent coordinate conversion and a real player appearance corrected disconnected limbs and reversed facing. Gesture-based playback, explicit retry and a locally retained original recording replaced silent restoration and the rejected substitute melody. The follow-up distinguishes browser sample evidence from physical hearing and retains full-game limits. See [the fidelity follow-up](case-studies/visual-fidelity-beyond-placeholder-art.md#follow-up-animation-assembly-and-audible-playback).

## September 30 — Prove native prerequisites, retain the unfinished outcome

An experimental native editor route qualified isolated asset-authoring and compiler tools through checksum checks, real save/readback/render evidence, inspected exports and 27 combat assertions. Dependency failures, a fixture correction and a diagnostic undercount informed the evidence. The initial source-access block later cleared through owner-completed invitation acceptance and a pinned fetch. A later route choice superseded experimental build activation and added mandatory verified cleanup after every game test. Primitive anatomy, absent skeletal animation, editor rendering and gameplay remained separate unverified requirements. See the [preparation retrospective](case-studies/native-editor-preparation.md).


## A submitted-task supervision experiment

An owner-approved cloud coordinator delegated bounded work locally, independently checked outputs and took over a deliberately faulty draft. Actual tool execution, exact cancellation and restart context required proof beyond model prose. Failed runtime setup, fault harnesses and an idle activation mistake remain part of the [retrospective](SUPERVISED-LOCAL-TASKS.md).

A final preservation audit found a snapshot filename collision. Exact original
capture bytes were recovered against their previously recorded hash; unique
destinations and complete index checks qualified the repair without restoring
production state. The retrospective retains this additional failure and lesson.


## September 30 — Make phone conversations usable without replaying work

A Safari-installable Hermes interface brought text and voice into a small-screen
experience. A failed authenticated connection and independent review exposed
assumptions about session ownership, initialized policy and late acknowledgements.
The resulting adapter preserved native authority and kept uncertain effects
fenced across reconnects. Focused, browser and deployed checks passed; synthetic
speech was tied to the actual native answer and audio scheduling. Installation
and hearing on a physical iPhone remained a separate acceptance step. See the
[retrospective](PHONE-CONVERSATION-APP.md).


## September 30 — Cross build and rendering boundaries without overstating the game

A later native module and scene-import milestone produced actual offscreen desktop and portrait readiness frames. Partial imports, incompatible material usage and tiny text were measured and repaired with retained failure history. Game tests verified process closure; sound imports, a separate sculpt revision and isolated combat checks remained distinct from hearing, animation and finished gameplay. See the [rendering follow-up](case-studies/native-editor-preparation.md#follow-up-cross-the-build-import-and-rendering-boundaries-separately).


## September 30 — Keep the owner’s visual rejection visible

The rejected boss art prompted separate Blender studies using verified licensed anatomy and photographed surfaces. Static asset checks and a real scene render passed, while independent visual review still found the requested fidelity unachieved. Earlier runtime assets remained unchanged. See the [visual-brief retrospective](case-studies/native-editor-preparation.md#follow-up-test-the-art-against-the-visual-brief).


## September 30 — Delivery includes finding the application

An owner could not find a qualified phone conversation app in its launcher.
Measured source and live-page inspection confirmed an omitted launch entry.
One card corrected discovery; real browser clicks, narrow layouts, refresh and
delayed failed status reads qualified the navigation. The conversation system
was unchanged. Physical phone installation and hearing remained separate.
See the [follow-up retrospective](PHONE-CONVERSATION-APP.md#follow-up-the-launcher-is-part-of-the-user-path).


## September 30 — Test the conversation the owner uses

An existing chat still sent work directly to a local agent, while the requested
supervision experiment lived behind a separate password gate. The correction
tested the owner's actual entry, reused existing sign-in, and demonstrated local
delegation with exact output checks and recovery without replay. Provider-format
and stale terminal-notice failures were preserved. The original game was preserved
without a new gameplay claim. See the [retrospective](CHAT-ROUTING-RETROSPECTIVE.md).


## September 30 — Make reasoning intent visible

A conversation showed progress without exposing the reasoning setting the owner
wanted to choose. The experiment separated the next message's preference from
the current turn's saved and accepted setting. Protocol captures exposed a label
that mapped to another effort; it was excluded. Reviews caught damaged-state
migration paths before activation. Live selected turns and read-only recovery
passed without claiming comparative reasoning quality. See the [retrospective](REASONING-EFFORT-RETROSPECTIVE.md).


## September30 — Teach first, assess before implementation help

A coordinator finished an incomplete delegated application under an old recovery
policy. The owner rejected instant takeover, then clarified that genuinely hard
sections still needed expert implementation. The resulting procedure diagnosed
operational failures, supplied references and compared coached local revisions
against fixed qualified criteria. Narrow code authority depended on actual stalled
progress and relevant failures, not a retry counter. Reviews caught input seals,
byte boundaries, varying context, mutation rebasing and misleading lexical credit.
Controlled authority tests and a real timeout refusal passed. Partial application
progress stayed separate from quality and learning claims. See the
[retrospective](COACHING-ROLE-RETROSPECTIVE.md).

## October 1 — A playable native city, with an honest fidelity boundary

An original single-city prototype connected driving, walking, pursuit and missions.
Native rendering and controlled checks passed after review and screenshot corrections.
Physical play, sound, endurance and the requested commercial-game fidelity remained
unqualified. See the [retrospective](SINGLE-CITY-NATIVE-PROTOTYPE.md).

## October 1 — A town scene that missed the visual brief

The owner rejected a generic procedural result. Corrective work verified one
landmark's geometry and a saved inspection scene, while preserving failed drafts.
The requested visual quality and finished game remained unfinished. See the
[retrospective](TOWN-ART-FIDELITY-RETROSPECTIVE.md).

The actual native image subsequently failed visual review despite passing
readiness and closure checks. Neutral views exposed geometric interpretation
errors; isolated source revisions did not establish artistic acceptance.

## October 1 — Diagnostics that stopped interrupting play

A visible command window exposed an overlooked usability problem in an internal
launcher. The corrective design created its harness without a console and kept
errors in logs. Normal, verbose, timeout and native-engine checks were observed
on the active desktop with verified process closure. This launcher result did
not establish the unfinished town game's artistic quality. See the
[retrospective](TOWN-ART-FIDELITY-RETROSPECTIVE.md).


## October 1 — Preserving the goal through failed visual comparisons

The unfinished town game became a persistent objective. Intermediate tooling
fixes and rejected images remain progress records, not completion. A later
renderer diagnostic showed the ground texture was present before lighting;
an isolated lighting comparison restored detail but left shadows too deep.
The next art revision therefore has a clearer baseline while the requested
fidelity and finished game remain unachieved. See the
[retrospective](TOWN-ART-FIDELITY-RETROSPECTIVE.md).


## October 1 — Looking close enough to judge foliage

A photographic ivy revision improved the native scene, but the wide frame could
not resolve leaf detail. A camera-only close view preserved lighting and field
of view, visibly showing veins, cutout edges, curvature and connected branches.
It also revealed a separate cap shading defect. Failed metadata inspection was
retained truthfully, and unavailable backface evidence remained explicit. The
requested art fidelity and finished game are still unfinished. See the
[retrospective](TOWN-ART-FIDELITY-RETROSPECTIVE.md).


## October 2 — A rendering correction is still smaller than the game

Close inspection led to a controlled comparison that removed broad roof shading
patches while retaining its casting and foliage shadows. The copied asset first
failed a source-reference check, and that failure was preserved before a fresh
copy was repaired and rebuilt. Unsupported default metadata claims were retracted.
A separate source revision passed geometry checks but failed tangent qualification;
a stale diagnostic read was distinguished from unchanged stored UVs. These steps
improve the evidence and one rendering defect. They do not establish the requested
art fidelity or deliver the finished game. See the
[retrospective](TOWN-ART-FIDELITY-RETROSPECTIVE.md).

## October 1–2 — Testing transfer from a reusable lesson

Five separately frozen paired pilots distinguished helper assistance from controller
reuse. The first was rejected despite some full completions. The second controller round retained its original rubric results alongside a stricter
contract audit. The shape-guard round was rejected, as was canonical startup at 8/10 versus 0/10.
The documented delivery comparison scored 9/10 versus 0/10; no candidate qualified for activation.
The [retrospective](TESTED-SKILL-REUSE.md) preserves failures, authorship and bounded
claims rather than equating package assistance with changed model weights.


## October 2 — Passing the pipeline without passing the picture

A source asset's geometry and tangent checks passed, then a controlled bake
comparison and an explicitly bounded export-copy correction resolved separate
pipeline defects. Connected native materials and actual close/wide images
qualified the transfer. Independent visual review still rejected the smooth
landmark, sparse banks and weak atmosphere. The next stage joins accurate
district layout with classic movement; the complete town and finished game
remain unfinished. See the
[retrospective](TOWN-ART-FIDELITY-RETROSPECTIVE.md).


### Native town orientation, focus and source geometry

Actual rendering revealed and corrected an edge-on character plane. Separate native observations corrected background simulation caused by confusing widget focus with application focus. Complete source geometry was preserved and declared portable movement fixtures passed, with skipped cases retained as limits. Windows denied the controls audit's foreground request, so no interactive behavior was accepted. Collection and test-preparation failures remained visible in the engineering record. Independent review accepted the limited progression while full-town construction, reference-quality art and packaged delivery remained unfinished.


### Full-town integration and measured import limits

Source-derived ladders and local routes passed declared portable checks and compiled into a native town candidate. Import failures led to a measured bounds correction and a separate read-only saved-map inspection. The earlier failure remained failed where its operands were missing. Asset-list scope was made explicit rather than extending a historical guarantee. The full game still requires complete architecture, reference art, interactive recovery, audio and packaged delivery.


### Inspecting the delivered native package

A successful town cook initially produced an archive without its cooked assets. A measured output-layout mismatch guided a preserved-copy and stage-only recovery. Manifest, archive and loose-data checks established resource inclusion while appearance, ordinary startup, controls and audio remained unqualified. Failed attempts stayed retained and the full-game goal continues.


### Recording runtime failures after a successful build

A rebuilt package passed content and lifecycle checks but failed both frame attempts. The offscreen report exposed an incorrect material-query assumption. Clean exits and correct camera observations did not qualify absent images. The requested game and its reference appearance remain unfinished.


### October 2 — Making local failure evidence useful

A controlled reproduction separated generic-message information loss from unknown historical failure causes. Bounded diagnostic fields retained exact cleanup precedence. Separately approved isolated runtime qualification, focused controls and injected browser checks preceded one verified local success canary and authenticated readback. Failed experiments remain negative; natural failures and physical phone behavior were not established. See the [retrospective](LOCAL-RESPONSE-DIAGNOSTICS.md).


### Beginning whole-town construction after build recovery

A missing graphics-module dependency was corrected while failed evidence stayed preserved. New architectural and connected-ground drafts passed limited source checks, with remaining construction defects explicit. The new native executable and draft art still need packaged-frame and visual qualification; the requested game remains unfinished.


### Source-specific construction before the next engine view

Distinct entrances and physical recesses replaced generic drafting. A nonconvex inset exposed a shared assumption between geometry and its checker; retained negative controls helped correct it. Source geometry and local surface payloads passed limited checks. The art is still offline, and the last native visual comparison remains failed.


### October 2 — Inspecting the worker completion loop

8 of ten saved implementations passed every frozen hidden check; 94 of 106 cases received verified credit. Worker outcomes were 8 budget_reached, 1 failed, 1 returned. Tool-loop friction led to a focused instruction proposal, with no activation or measured capability gain. See the [retrospective](LOCAL-WORKER-COMPLETION-DIAGNOSIS.md).


### What the first native construction transfer proved—and did not prove

The reconstruction moved from exported geometry into an actual engine scene. Native bounds and material-slot checks exposed a coordinate-basis mismatch that a source preview could not reveal. Correcting depth, normals and winding together preserved the original texture layout. The importer also generated extra textures despite disabled material import; the evidence record followed the actual asset inventory and retained the extras.

Scene serialization exposed another gap. A collision setter call did not establish saved behavior, and the initial attempt lacked an immediate profile witness. A new cloned scene records the state before the change, immediately afterward and after reload. The intended profile persists for every imported landmark. This proves the supported workflow, while the earlier failure mechanism remains uncertain.

The next render attempt reached its time limit during shader startup and produced no image. Cleanup evidence therefore qualifies a closed failed attempt, not successful art. The lifecycle checker was corrected to preserve explicit timeout status and reject mislabeled or incorrectly typed evidence. A larger cache from a prior successful run suggests a scoped recovery path; it is not a fidelity result.

The project also retains a process lesson: reconstructing exact prior source bytes after an edit can recover evidence, but cannot retroactively satisfy a missing pre-edit backup. Subsequent changes use preserved revisions and backups.

Native import and saved-state checks are real progress. Shader readiness, generated tangent appearance and the detailed video-reference style remain unqualified. Terrain, forest composition, three-dimensional characters, complete gameplay, UI, audio and recovery still need work. The existing package was handed over as a rough prototype when requested; the newer construction has not yet been packaged. The full objective remains unfinished.


## October 2 — Comparing one worker instruction under fixed budgets

Baseline clean completion was 2/10 versus 0/10 for the candidate; frozen-suite acceptance was 7/10 versus 6/10. The candidate did not meet the predeclared gates. The experiment provides no basis for adoption or a capability-gain claim. See [the matched comparison](MATCHED-WORKER-WORKFLOW-COMPARISON.md).


## October 2 — Testing a finish allowance with a capped pilot

Eight-step jobs finished cleanly 0/3; twelve-step jobs 2/3, with 16 paired case regressions. The pilot did not demonstrate a completion gain that justified expanding the experiment. Production limits remained unchanged. See [the capped pilot](CAPPED-WORKER-STEP-BUDGET-PILOT.md).


## October 2 — Testing trusted checks before implementation

Current workflow: 0/1 clean finish; supplied checker plus directions: 1/1. A preliminary finish signal was observed in this single pair. No production workflow changed. See [the supplied-check pilot](TRUSTED-ACCEPTANCE-CHECK-PILOT.md).


## October 2 — Testing whether supplied checks repeat their benefit

Current workflow: 1/4 clean. Supplied checker plus directions: 3/4 ordinary clean and 3/4 checker-qualified. 0 paired case regressions. The predefined frozen-suite repeatability gate passed on this selected four-pair sample. Independent source review nevertheless found an uncovered candidate ordering violation; full-contract correctness and rollout acceptance remain unestablished. See [the repeatability record](TRUSTED-CHECK-REPEATABILITY.md).


### Independent review limit

Source inspection found an unresolved contract violation in the dependency-wave candidate: later waves follow dependency-release order rather than original input order when those orders conflict. For inputs ordered a, b, c, d, where c depends on b and d depends on a, the code trace produces a first wave of a, b and then d, c; the contract requires c, d in the second wave. This counterexample was inferred from the saved source, not executed as an additional case. Both frozen acceptance suites missed that boundary. The reported three candidate finishes are therefore qualified by the frozen suites, not proof of three fully correct implementations. The original scores and test gate are retained without rescoring. Practical correctness and rollout acceptance remain unestablished; the defect was recorded without repair, replay or test expansion.


## October 2 — Closing the missed ordering test boundary

A focused ordering-check continuation reproduced an old acceptance gap without changing the original implementation or scores. Current workflow 0/1 ordinary clean; supplied checker plus directions 1/1 final-checker-qualified. The supplied-checker candidate passed the predefined focused boundary rule. This one pair also recorded an additional clean candidate finish; it does not establish a general gain. See [the focused record](ORDERING-CHECK-PAIR.md).


## October 2 — Testing a useful snapshot-auditor task

A bounded library task behind a supplied read-only driver compared current workflow with trusted checks. Current workflow 1/1 ordinary clean; candidate 0/1 final-checker-qualified. The supplied-checker candidate did not meet the predefined focused task rule. A comparative finishing benefit was not established. The candidate regressed on 27 selected cases; this bundle is not promoted. The artifact checks snapshot consistency, not live authenticity. See [the auditor pair record](SNAPSHOT-AUDITOR-PAIR.md).


## October 2 — Testing focused file edits

The candidate met the frozen focused repair rule. Both arms finished correctly; no comparative completion gain was observed. Among these two correct finishes, reported generated output fell from 3455 to 1330 tokens (61.5%). No rollout or automatic further trial. See [the guarded small-edit pair](GUARDED-SMALL-EDIT-PAIR.md).


## October 3 — Rejecting an unqualified acceleration candidate

The acceleration candidate was rejected after its first measured task ended without a tool call or required artifact. The retained serving artifact and original operating policy were recovered and verified. No completed-task speed gain was established. See [the retrospective](REJECTED-NATIVE-ACCELERATION.md).


## October3 — Rejecting a sampling recommendation

A fresh balanced six-pair native comparison scored3/6 correct for baseline and2/6 for recommended sampling; both excluded warm-ups failed exact output. No runtime change or general performance gain was retained. All14 executions and22 actual requests closed cleanly. See [the rejected comparison](REJECTED-NATIVE-SAMPLING.md).


## October 3 — Rejecting an everyday reasoning default

Four selected candidate tasks passed versus one baseline task, but ordinary chat missed its frozen speed limit. The attempt was rejected and the earlier software returned; three natural quiet script runs verified scheduler continuity. See [the record](REJECTED-THINKING-DEFAULT.md).


## October 3 — A memory correction held at ordinary acceptance

Software and running-source checks passed, but the one predeclared chat canary failed. The earlier software was recovered with saved data and failed evidence intact; natural quiet scheduling passed. No gain was retained. See [the trial record](MEMORY-PUBLICATION-BOUNDARY-TRIAL.md).


## October 3 — Two weeks of unnoticed failures

A read-only audit found failures the monitor never showed. The repair needed a safety-bound fix and a bounded probe retry, with one early error reversed; real use and overnight stability remain unproven. See [the record](SILENT-FAILURES-AFTER-A-REBOOT.md).


## October 3 — A memory recheck failed after a correct answer

The software fixture and sole real request passed their own requirements, but the required follow-up idle boundary failed. Earlier load observations were not retained; later healthy state did not rescore it. The original software was returned, saved data preserved and natural quiet scheduling verified. No gain was retained. See [the recheck record](MEMORY-DELIVERY-RECHECK.md).


## 2026-10-06 — Independent language admission

Audio and caption requirements were separated after a playback-language mismatch. Actual-stream admission and role-independent request routing were qualified with isolated controls, real probes and natural quiet runs. Existing-library repair and a first genuine new import/playback remain unverified. [Evidence boundaries and lessons](case-studies/LANGUAGE-ADMISSION.md).


## 2026-10-06 — Existing-content caption repair

Separately authorized repairs added matched captions, corrected an episode-identity mismatch and verified the player served the selected files. Joined previews, cue grouping and stale database handles each exposed different evidence failures. A scoped future-release rule retained actual-stream admission; human playback and the next unreleased episode remain unverified. [Repair and evidence limits](case-studies/CAPTION-REPAIR.md).


## 2026-10-08 — Bounded local harness trial

An isolated Turnstone experiment qualified local file generation, coached correction, predecessor backups and request cancellation on ARM hardware. A missing mutation hook exposed why testing a backup helper is weaker than testing installed tool dispatch. Service restart retained saved results without replay; browser and adoption limits were kept separate from model correctness. [Trial and evidence boundaries](case-studies/LOCAL-HARNESS-TRIAL.md).

The final review also caught a backend-specific database option mismatch: state had landed in the task area and intended native backups were absent. A preserved consistent migration, running-file-handle checks, native snapshot integrity and a new local trial supplied replacement evidence. Historical state claims were explicitly superseded rather than rescored.


### Forwarded browser access follow-up

The user-facing browser returned an access error after direct local tests had passed. Forwarding had changed the browser authority while validation still required the application's listening port. A narrow loopback-authority correction was checked through a real forwarding hop, authenticated reads, saved history and refresh at two screen widths. Negative controls preserved the access boundary; no inference was dispatched. [Evidence lesson](case-studies/LOCAL-HARNESS-TRIAL.md).


### Private access and launch discovery follow-up

The isolated harness subsequently gained private encrypted browser access and a launch card in the home portal. Certificate validation, authenticated reads, saved history and refresh were qualified through the actual access route. Real card clicks worked at desktop and phone widths without dispatching inference. Existing access routes were preserved. Separate-device connectivity and production supervisor integration were not established. [Access and discovery evidence](case-studies/LOCAL-HARNESS-TRIAL.md).


### Specialist research and delegation qualification

A later bounded Turnstone trial used actual local coding and general-purpose specialists through native delegation. Official model research was screened against hardware and then checked with installed harness source and small heldout tasks. Automatic predecessor backups, offline script checks and exact-owned cancellation were qualified in parent and child work. Restart retained final results and files without replay, while detailed child-step projections proved transient. These results support provisional roles, not a universal model ranking or automatic cloud-supervisor integration. [Specialist evidence and limits](case-studies/LOCAL-HARNESS-TRIAL.md).

### Real-task error recovery

A real game task exposed mismatches in restricted tools, child guidance, response-reserve accounting and saved-session approval behavior. Repairs were checked against installed sessions, local parent/child execution, native compaction and reopening saved work. Independent browser evidence also contradicted a passing worker review, reinforcing the need to preserve failed checks and coach a precise reproduction. [Recovery evidence and remaining limits](case-studies/LOCAL-HARNESS-TRIAL.md).


### Result delivery must be visible

A completed worker log and passing artifact checks still left the owner unable to find the generated game. A manually opened temporary preview did not solve access for future jobs. The scoped correction added a persistent Files and Results entry to the harness, browsing the explicitly shared current workspace with protected static previews and byte-identical downloads. It does not invent per-job ownership or claim an atomic multi-file snapshot.

The delivery boundary uses bounded regular-file reads without following links. Generated scripts run with an opaque origin, restricted navigation and no application API authority. Conditional page caches, missing previews, refresh recovery and stale responses are part of the acceptance checks. Module-based or server-dependent applications require download; keyboard-oriented game limitations remain separate from file access. Publication records explain the engineering lesson rather than reproducing configuration or deployment instructions. Live activation established the entry from dashboard and saved work at desktop and narrow widths, real game movement and score changes, exact downloads and reopening after refresh. Current files and durable messages remained unchanged without inference replay; ephemeral handoff metadata rotated as expected. Controlled failure, nested retry, stale-response, duplicate-request, changed-content refresh and timeout recovery checks passed. A deliberately hostile document could not use the application authority or escape its preview boundary. Early intercepted framing tests were stopped by browser local-network protections before reaching the intended policy; a real separate local origin then verified the framing restriction. An off-screen automated retry initially delivered no pointer event; explicit scrolling and a normal trusted click established recovery without changing the application or forcing the action.


## 2026-10-08–09 — Automatic supervision with native local implementation

An owner correction showed that manual coaching did not make the harness automatically supervised. New submissions were connected to the authorized supervisor; prior local conversations and shared outputs stayed explicitly local-only. A controlled local counter failed independent checks, received coaching and passed the unchanged suite after local correction. A general specialist reviewed without changing the app. Real output interaction, exact downloads, effort receipts, cancellation, fresh post-stop work and restart preservation passed. Early transport, shutdown and preview failures were retained and repaired against positive and negative controls; an omitted newline was corrected locally after the same checker rejected it. No training, blanket takeover, maximal-context result or repair of an unrelated older qualification mismatch was claimed. Separate sanitized progression and retrospective records preserve those boundaries.

## 2026-10-09 — Connection success needed application health

A connected blank display survived its browser driver. Recovery now depends on
actual browser responsiveness and exact view ownership. Isolated fatal-driver
tests and a separate deployed rendered-view check passed, while the initiating
crash remains unresolved. [The recovery lesson](BROWSER-DISPLAY-RECOVERY.md)
distinguishes transport, application and output evidence.


## 2026-10-09 — Native runtime qualification separated from deployment

An exact mixed-quant candidate passed small reference and ordinary-command checks, while live handoff and initialization failures remained visible. Ownership, acknowledgement settlement and fresh recovery receipts were tested independently. A full-size short answer was later proven, separated from a rejected dependency check and a fresh trial stopped by an unchanged resource guard. Repeatable safe execution and full deployment remained unqualified. [Retrospective and limits](case-studies/mixed-quant-runtime-qualification.md).


## 2026-10-09 — A benchmark needed reliable failure evidence

A coding candidate comparison exposed why successful downloads and process exits cannot stand in for checked artifacts. Fixed jobs, resource guards, stream ownership and exact recovery made infrastructure failures distinguishable from model quality. [The qualification lesson](case-studies/practical-model-qualification.md) preserves the limits of small tests.


## 2026-10-09–10 — Optional worker integration and truthful recovery

A qualified coding candidate became an optional new-task choice without replacing the original default or importing old work. A local-authored counter passed twenty-seven independent cases, deliberate negative checking and real desktop/narrow preview/download/refresh acceptance. Deployed state-sidecar, early-health warmup and overprivileged-fixture assumptions were measured and corrected without broadening worker authority. Exact physical closure remained distinct from unknown stream completion; recovery continued saved operations without inference replay. A compaction stress witness failed retention and remains explicit, while oversized input was rejected before inference. Cancellation, restoration and the bounded coached follow-up are detailed in the verification record.


## 2026-10-10 — Put orchestration in the interface people actually use

A parallel task landing page had made model and reasoning controls invisible in the familiar application. The correction integrated supervised tasks into its real workspace tabs and shared composer while keeping older local conversations separate. New work fails closed when supervision is unavailable; a loading failure cannot silently choose a different execution path.

Reviews exposed receipt races between browser tabs, polling that could discard every slow response, inherited attachment handlers and lost access to earlier outputs. Focused browser controls covered lost acknowledgements, narrow layouts, refresh and closing views. A real task produced checked local output, and a narrow-screen defect was corrected through targeted local coaching rather than automatic takeover. Checked artifacts, exact downloads and restored previews established the scoped outcome. This is an engineering retrospective, not a deployable configuration or a broader model-quality claim. A draft-backup gap and inherited cancellation-test limits remain explicit.


## 2026-10-10 — A local video demonstration became a qualified starter workflow

Two native video modes were added without upgrading the existing interface. Publisher hashes, exact browser graphs, saved-library refresh and narrow layouts, full video/audio decode and transferred hashes established the scoped outcome. A memory guard refused an initial attempt; exact owned diagnostic closure restored host headroom. Both later runs completed and proved owned model release. Near-exhausted device memory limits the qualification to the small tested profile. [Case study and retained limits](case-studies/local-video-workflow-qualification.md).


## 2026-10-10 — Repair the generated game through bounded local coaching

A generated game required dependency wiring, truthful test fixtures and short-preview layout correction. Independent source and deployed checks rejected an initial incomplete result and a later clipped layout. Local implementation stayed with the same worker; the supervisor coached and checked. Original behavior assertions, exact output provenance and backups were preserved. Real gameplay, narrow controls, generated audio, full-page access, refresh and final restoration passed. Resource-guard failures and startup latency remain distinct from task difficulty. [Evidence and limits](case-studies/generated-game-repair.md).


## 2026-10-10 — Qualify a large-model experiment under limited host memory

A standalone local inference trial exposed invalid detached streams and mapped-cache memory pressure before succeeding with supported bounded residency. The original memory floor and coding assertions remained unchanged. Actual browser flow and exact owned cleanup passed; the first coding instruction failure and crash-recovery limits remain explicit. [Experiment, measured results and limits](case-studies/limited-memory-model-trial.md).


## 2026-10-10 — Make an experimental local model accessible

An installed but stopped trial gained private home-portal access with persistent lifecycle controls and native streamed chat. Saved-intent acceptance, stale responses, duplicate actions, reconnection and true owner-loss exclusion were verified independently; a launcher-identity testing error was retained and corrected. [Access and recovery evidence](case-studies/persistent-private-model-access.md).


## 2026-10-10 — Qualifying a local specialist team and private Desktop access

Fresh local roles, actual recipient execution and sender relays, an unchanged reviewed artifact, saved groups and cold client recovery qualified a small specialist-team workflow. Foreground/background differences and launcher ownership failures remained recorded. [Evidence and limits](case-studies/local-specialist-team-qualification.md).


## 2026-10-10 — Automatic release after an idle conversation

The experimental local chat received service-local idle release after the owner objected to retaining the graphics card until manual Stop. Request admission and full ownership cleanup were reused, with no model or authentication redesign. Independent review caught diagnostic failures that could otherwise kill the timer. [Idle-release design, evidence and limits](case-studies/persistent-private-model-access.md).


## 2026-10-10 — Qualifying a specialist-team model change

A real context mismatch, asynchronous readiness, actual recipient execution and sender relay, saved session routing and warm GPU residency qualified a bounded local model change. Review waiver and a missed immediate backup remained explicit. [Evidence and limits](case-studies/local-team-model-capacity.md).


## 2026-10-10 — Correcting specialist serving location and qualifying concurrency

A dedicated local batched server supersedes the intermediate workstation route. Six actual short concurrent sequences, an asynchronous coding handoff, old-model retirement and a remote desktop client are qualified with shared-context and review-waiver limits. [Evidence and limits](case-studies/concurrent-specialists-remote-clients.md).


## 2026-10-11 — Qualifying an image adapter and native compatibility update

Verified matching weights, protected native support update, saved workflow acceptance, actual image metadata and workload release. One measured sample with explicit quality and regression limits. [Evidence and limits](case-studies/native-anime-workflow-qualification.md).


## 2026-10-11 — Preserving agent ownership across an inference engine migration

Verified model artifacts, protected routing, native role turns, exact cancellation and bounded concurrency. An early memory watchdog stop remains recorded with an unproven cause and bounded later evidence. [Qualification and limits](case-studies/shared-runtime-ownership-qualification.md).


## 2026-10-11 — An empty reviewer reply traced across the tool boundary

Exact request reproduction distinguished an unavailable tool envelope from a transport failure. Scoped role guidance passed both waiting and substantive-review checks, preserving the original work. [Evidence and limits](case-studies/reviewer-empty-tool-boundary.md).


## 2026-10-11 — Playable creation links and measured recipe defaults

A creator-owned renderer repair, bounded static publication, native creator link delivery and six-profile generation-parameter matching were qualified with real browser and final-request evidence. [Outcome, failed approaches and limits](case-studies/playable-preview-generation-defaults.md).


## 2026-10-11 — Creator-owned motion repair beyond a clean render

The local creator repaired wheel and pedaling mechanics while independent inspection checked actual uploaded geometry, overlapping support faces and the exact published artifact. Failed harness assumptions and bounded visual/device limits remain explicit. [Evidence and lessons](case-studies/creator-owned-motion-qualification.md).


## 2026-10-12 — Guarded recovery and native telemetry

Restored a retained local model through unchanged safeguards and qualified compatible metrics from completed requests through natural collection to actual dashboard views. Pre-existing frontend errors and recurrence limits remain explicit. [Evidence and limits](case-studies/guarded-recovery-native-telemetry.md).

## 2026-10-12 — Capability-aware research completion

A researcher-only workflow correction preserves permissions and local model settings while distinguishing available search from unavailable extraction, limiting retries, and requiring cited normal-text results. Preserved activation failures and the separate unmodified finalization edge remain explicit. [Evidence and limits](case-studies/research-capability-completion.md).


### 2026-10-12 — Bounded desktop connection recovery

Added approved user-session recovery for a missing private transport. Controlled recovery preserved the app and completed in about fourteen seconds; physical wake and sustained outages remain untested. See [the retrospective](case-studies/desktop-connection-recovery.md).


### 2026-10-12 — Owner-requested coding-turn cap removal

Removed an explicit coding-worker iteration cap through supported configuration. Real-loop deterministic controls verified continuation and interruption while existing settings and history stayed intact. [Evidence and limits](case-studies/coding-turn-cap-removal.md).


## 2026-10-12 — Backup-filesystem warning and connection recovery

A narrow warning classifier plus independent TCP-listener corroboration repairs the existing recovery path without dropping ownership checks. Unknown or conflicting inspection results still fail closed. Independent review corrected a native dual-stack parser omission before activation. [Engineering record](case-studies/backup-warning-reconnection.md).


### 2026-10-12 — Qualifying failure evidence before guard changes

Independent review rejected an unproven counter filter and qualified finite diagnostic lifecycle controls. Historical cause and permanent repair remain unfinished. [Evidence and limits](case-studies/failure-evidence-before-guard-changes.md).


### 2026-10-12 — Explicit limit/reset capture and discontinuous evidence

Extended the finite diagnosis to distinguish successful limit writes and descriptor peak resets. Qualification had no natural write; interrupted capture and the observation gap remain explicit. [Unfinished repair evidence](case-studies/failure-evidence-before-guard-changes.md#closing-the-limit-transition-and-peak-reset-evidence-gap).


### Circular creation evidence checkpoint

A local worker completed and published a circular-motion creation after read-only review guidance. Actual harness results and independent browser/readback checks verified the bounded outcome; existing conversations were preserved. A blocked approval attempt and a corrected preliminary verification mistake remain explicit. Physical-device acceptance is untested, and the recurring backend repair remains unproven. See [the failure-evidence case study](case-studies/failure-evidence-before-guard-changes.md).


### 2026-10-13 — Corrected spherical-world acceptance

The owner clarified a spherical world rather than a planar circular path. The local worker's published successor passed bounded emitted-geometry and real-browser verification; framing and negative-control failures were retained and corrected. Physical-device/reference equality and permanent backend repair remain unverified. See [the retrospective evidence](case-studies/failure-evidence-before-guard-changes.md#clarified-spherical-world-acceptance).


### 2026-10-15 — Qualifying a sparse-table paging correction

A narrow loader inconsistency was reproduced with identical data and real mapping flags. A cold small-file comparison reduced resident pages from288to9for the same nine requested pages. The result is limited to that fixture; broader reliability acceptance remains separate. See [the measured paging record](case-studies/failure-evidence-before-guard-changes.md#a-sparse-mapping-paging-correction).


### 2026-10-15 — Bound reasoning before comparing task speed

A routine-task comparison checked the actual request control and installed thinking-budget gate, preserving normal defaults and freezing artifact-bound grading. The retained result and its narrow interpretation are recorded in [the case study](case-studies/failure-evidence-before-guard-changes.md#a-bounded-thinking-budget-comparison).


### 2026-10-15 — An interrupted performance comparison

A bounded coding rebuild stopped at a retained protection boundary before producing an implementation. Preserved source state, negative controls and explicit non-results prevented an unsupported speed claim. [Retrospective](case-studies/context-comparison-stopped-by-guard.md).


### 2026-10-15 — Separate recovered headroom from permanent repair

A bounded cache-reclaim control restored substantial immediately free memory while retaining the running backend and existing protections. The historical failure remains unattributed; the recovery record preserves that distinction and the fresh-task validation boundary. [Evidence and limits](case-studies/bounded-cache-recovery.md).


### 2026-10-15 — Respect the live allocation decision

A reproduced lone-request cache-growth bypass was corrected and activated, with focused, scheduler and installed-artifact checks. Historical shutdown attribution and bounded creative-task acceptance remain separate. [Evidence and limits](case-studies/refused-allocation-boundary.md).


### 2026-10-15 — Test focused repair instructions

Read-only discovery separated an available editing tool from restrictive task wording. A bounded synthetic repair comparison evaluates additional guidance without changing production defaults. [Evidence and limits](case-studies/focused-repair-briefs.md).


### 2026-10-15 — Protect every supported local edit

A measured missing intermediate-backup failure led to a structural local write-boundary correction. Built-artifact and native consecutive-edit checks passed; a missed independently supervised entrypoint was re-established after an unsent acceptance failure. Existing state and natural suppressed scheduling were verified. No general speed gain is claimed. [Evidence and limits](case-studies/durable-local-edits.md).


### 2026-10-17 — Keep failed model qualification separate from recovery

A bounded creative comparison failed before candidate readiness. Task-only recovery checks were repaired and verified, while suitability and performance remained unproven. [Evidence and limits](case-studies/creative-model-qualification.md).


## 2026-10-18 — Evidence-based software inspection

Added a specialist analysis workflow through an existing agent interface. Package integrity, focused instruction discovery, static app analysis, binary assembly inspection and an actual local-agent invocation were verified separately. Optional engines and static-versus-runtime limits remain explicit. [Engineering account](case-studies/local-software-inspection.md).


### 2026-10-18 — From installed capability to usable investigation

The software-inspection extension became an investigation tab with retained progress and results. The engineering focus was keeping a user's single click tied to a single job through delayed responses, refreshes and a web-service restart. Focused backend and browser controls passed, including phone layouts. The case study records the separation between requested static behavior, the assistant's existing authority and the limits of generated conclusions.


## 2026-10-18 — Guarded primary replacement and a failed visual result

The replacement passed deployment and history-preservation checks, while independent coding and browser tests exposed real generated-output failures. A local image comparison correctly recognized the blank scene. See [the case study](case-studies/guarded-primary-evaluation.md). No overall performance gain was established.


## October 2026 — Better code did not erase workflow failures

A local trial improved one coding result, but its first creative attempt crossed an output-directory boundary. Resource-policy phases and final HTTP settlement also needed separate verification. The [retrospective](case-studies/fp4-trial-boundaries.md) preserves the distinction between useful gains, checker repairs and an assisted continuation; the assisted attempt timed out, its operator-published scene only partially matched the reference, and the owner chose the previous working model.

## October 2026 — Correct a zero memory reading without touching inference

A restored engine’s launch signature bypassed dashboard classification. Binding the native workload to actual owned process identity corrected the reading while preserving totals and the running model. [Retrospective](case-studies/native-workload-memory-attribution.md).

## October 2026 — Separate image analysis and startup memory evidence

A larger-candidate trial showed why available memory, model size and safe startup are different measurements. Its shutdown failure informed stricter emergency handling before completing scoped image integration. [Retrospective](case-studies/local-vision-companion.md).


## October 2026 — Pixels over reassuring verdicts

A generated animated scene exposed blank rendering, desktop cropping and phone obstruction in succession. A contradictory image critique reinforced the need for direct browser evidence. [Retrospective](case-studies/rendered-scene-verification.md).

## October 2026 — A useful trial can end without promotion

A vision candidate caught more selected details while still inventing important scene content. Frozen cases and bounded runtime checks supported keeping the original reviewer. [Retrospective](case-studies/vision-candidate-without-promotion.md).

## October 2026 — Memory fit and quality answer different questions

An explicitly approved reserve experiment let a larger reviewer finish its work. Remaining visual errors and slower responses still prevented promotion. [Retrospective](case-studies/vision-reserve-qualification.md).

## October 2026 — Enforce the gate before switching

A smaller vision candidate fitted safely but retained important visual mistakes and slower responses. The original reviewer stayed in place. [Retrospective](case-studies/small-vision-candidate-gate.md).


**Automatic visual review:** a bounded publishing check reduces repeated screenshot requests while preserving uncertainty and creator ownership. [Retrospective](case-studies/automatic-publish-visual-review.md).

### 2026-10-19 — Completed media admission recovery

Diagnosed completed downloads hidden by the native manager while automatic imports were disabled. A narrowly scoped metadata discovery repair retains audio/caption admission, storage-only payload handling and durable uncertain-outcome holds. See [the recovery record](COMPLETED-MEDIA-ADMISSION.md). A real scheduled import passed retained-source, destination qualification and library-visibility checks before recovery expanded. Broader coverage and physical playback are not claimed.

### 2026-10-19 — Qualifying the next completion

Extended completed-item discovery with bounded ownership evidence, fair processing and explicit failure when policy is missing. Ninety-two checks and natural scheduled execution passed; a genuine later request remains in transfer and admission qualification, so end-to-end future completion is still unproven. [Retrospective](COMPLETED-MEDIA-ADMISSION.md).


### 2026-10-19 — Completed-path and catalog-scope verification

This follow-up supersedes the earlier pending-transfer checkpoint. Ninety-five production controls cover original admission, scoped recovery and future discovery, including completed sources retained under a configured incomplete location. The subsequent requested batch passed repeated audio/caption qualification, bounded copy generations, retained-source checks and actual destination/library episode coverage. Provider season grouping was corrected through episode identity, order and air-date comparison. Existing library files and other preferences were preserved.

Explicit operator fulfillment is distinguished from the still-unproven generic future-native-history import test. A new film import, physical playback and caption timing remain untested; broader source availability is not guaranteed. No automatic import bypass, fake history or database rewind was used. See the [retrospective](COMPLETED-MEDIA-ADMISSION.md).


## October 2026 — Observe behavior before approval

A publishing experiment separated control and refresh observations from uncertain visual judgments. Review exposed invisible ancestors, transient controls and misleading fixtures. [Retrospective](case-studies/deterministic-browser-handoff.md).

## October 2026 — Bound generation without trusting it

A small repair experiment separated short patch proposals from protected editing and browser observations. Functional evidence passed; general speed and perfect procedural adherence were not established. [Retrospective](case-studies/bounded-patch-proposals.md).

## October 2026 — Keep the adoption threshold after measurement

A complete-task comparison produced correct code sooner, but missed its agreed speed target. The result remained a rejected experiment. [Retrospective](case-studies/whole-task-nonthinking.md).

## October 2026 — Separate working functionality from a missed efficiency goal

Combining a protected edit and focused checks reduced handoffs, but a neutral repair still used four main calls against a maximum-three target. Independent correctness passed; no general speed claim followed. [Retrospective](case-studies/batched-edit-verification.md).

## October 2026 — Stop at the unmet gate

A reusable scene foundation passed bounded correctness checks after a loading-boundary repair. An unclosed request stopped the second comparison arm, so automatic guidance and speed claims remained held. [Retrospective](case-studies/local-3d-starter.md).


## October 2026 — Keep recovery evidence narrower than the promise

A language-admission investigation recovered completed historical items and verified one scoped original-language path. Player selection, asynchronous state changes and a late helper review required separate evidence. Broader fulfillment stayed explicitly open. [Retrospective](case-studies/LANGUAGE-ADMISSION.md#retrospective-distinguish-policy-provenance-and-player-choice).


### Correction to the recovery checkpoint

A later pending-only clarification exposed an unauthorized expansion into previously available items. Narrow rollback preserved all data, and the historical account now explicitly supersedes its earlier assumption. Caption provenance was also corrected from actual comparison. [Retrospective correction](case-studies/LANGUAGE-ADMISSION.md#retrospective-correction-establish-authorization-before-recovery).


### Recurring failures required separate evidence

The earlier stopped-transfer data-preservation statement was limited to that checkpoint. Later legacy cleanup removed the client jobs; retained partial data is unproved, and excluded previously available items were not restored. Progress resets, native import verification and local authentication support distinct bounded repairs. Future defaults, automatic track selection and wider fulfillment require separate live proof. See the [recovery retrospective](RECURRING-MEDIA-FAILURES.md).


### Stable identities needed a durable lifecycle

A retrospective repair carried positive episode identities across different season models and planned existing-entry language changes only within equivalent quality settings. Failed preimage tests and deployment representation holds remained in the evidence. Natural scheduling and later imports passed bounded checks; genuine future approval behavior and broader fulfillment stayed open. See the [retrospective](RECURRING-MEDIA-FAILURES.md#retrospective-keep-identity-stable-across-different-season-models).

A later media reliability investigation separated search acceptance from independently parsed file identity. Narrow acquisition and import guards were reviewed and verified through retained controls and normal scheduled quarantine outcomes; wider availability and subtitle timing stayed explicit limits. [Retrospective](RECURRING-MEDIA-FAILURES.md#retrospective-acceptance-and-file-identity-can-disagree).

A later recovery separated a transfer counter from retained data and a periodic checkpoint from safe shutdown. A shared-scheduler side effect was retained as failure evidence, corrected within the intended scope and reproduced with the actual registry. Protected rechecking recovered valid pieces; real transfer and natural saved-state writes supported narrower claims than complete delivery or universal prevention. [Retrospective](RECURRING-MEDIA-FAILURES.md#retrospective-a-counter-reset-did-not-establish-data-loss).

A retrospective cleanup repair separated absent ETA from measured progress and preserved independent checks. Content hashes later showed why plausible filenames and successful registration were insufficient. Derived-layer verification failures, empty natural cycles and an unactivated shutdown candidate retained their own evidence boundaries. [Retrospective](RECURRING-MEDIA-FAILURES.md#retrospective-eta-did-not-prove-a-stalled-transfer).


A later retrospective showed that acquisition and import could share the same wrong interpretation. Independent edition evidence, byte-preserving retention and exact player associations corrected that collision. Real checkpoint fixtures and partial-intent failures then clarified why unchanged timestamps, file existence and process exit are separate evidence. A runtime-endpoint hold was retained rather than replayed. [Retrospective](RECURRING-MEDIA-FAILURES.md#retrospective-agreement-is-not-independent-evidence).


Another retrospective separated untracked captions from successful delivery. A bounded default change and exact player-served caption bytes established more than an empty missing list or a matching filename. Manual recovery also needed explicit ownership at the cleanup boundary, with negative controls and natural-run limits recorded separately. [Retrospective](RECURRING-MEDIA-FAILURES.md#retrospective-empty-does-not-mean-complete).


A subsequent retrospective separated verified season fulfillment from recurring search-policy failures. Cutoff status was insufficient authority for an upgrade, and an existing-file endpoint could not prove automatic-import admission. Preserved failures, exact runtime boundaries and a normal timed canary made those distinctions reviewable. [Retrospective](RECURRING-MEDIA-FAILURES.md#retrospective-permission-is-part-of-correctness).


A subsequent retrospective followed a qualified import decision through bounded activation and a normal feed scan, then retained a failed diagnostic source retry as failure evidence. Quiet-window state, mutable search bookkeeping and capacity eligibility each needed their own guard. Acknowledged acquisition was still distinct from viable peers or successful delivery. [Retrospective](RECURRING-MEDIA-FAILURES.md#retrospective-activation-was-not-delivery).


Another retrospective retained intentional same-source failure history while resolving a failed acquisition truthfully. Historical locations were re-probed instead of forgotten, and a protected control transition released unrelated work without manufacturing success. Eligibility reporting was corrected independently from acquisition policy. [Retrospective](RECURRING-MEDIA-FAILURES.md#retrospective-preserve-failed-source-identity).


The next checkpoint separated recovery retention from subtitle tracking. A narrow retention rule and a future English-subtitle default were verified while preserving unrelated behavior. A broader discovery query failed to preserve earlier results and was not promoted. Delivery and natural future-request acceptance remain separate unfinished work.


### 2026-10-20 — Recovery phases need distinct evidence

A recovery workflow demonstrated why logical file size, allocated bytes, transfer progress and playable delivery need separate acceptance checks. Reconciliation preserved accepted actions and continued only the unfinished phase. A natural cleanup event also disproved a suspected permanent stall, avoiding an unnecessary new service.


A further retrospective separated embedded-caption qualification from actual player selection, then separated a successful source build from a compatible runtime artifact. Exact content comparisons, emitted assembly identities and durable history exposed different evidence gaps. Held trials were retained and uncertain actions were not repeated. [Retrospective](RECURRING-MEDIA-FAILURES.md#retrospective-qualify-the-selected-track-and-the-deployed-build).


### Retrospective: discovery, throttling and truthful holds

An additive discovery change reached a running service and preserved its original results while finding more candidates. A later ordinary feed completed through that deployment. The next investigation found a different recurring cause: a provider requested slower physical calls, while independent consumers amplified short throttles into long cooldowns. A narrow pacing proposal passed compiled, concurrency, running-fixture and graceful-drain checks; its production acceptance remained a separate unfinished step.

A larger copy recovery also passed byte checks and exact catalog joins. Selected caption text matched the qualified source, but a strict timestamp check retained two failures. Recorded automatic synchronization explained the uniform transformation without proving human-heard correctness. Unknown dates and incomplete request/query bindings were also changed into explicit audit holds. The common lesson was to repair measured causes while retaining evidence that limits the completion claim.


### Retrospective: repair cadence before clearing a cooldown

The qualified pacing artifact was subsequently activated through a guarded replacement with consistent backups, exact running-artifact checks and protected configuration comparisons. The previous code remained available for rollback with current state. Live provider results and an ordinary scheduled feed supported the bounded activation claim. Physical cadence was measured in an isolated real runtime; production dispatch timing was left explicitly unmeasured rather than enabling broad sensitive logging.

One downstream consumer still held an earlier long cooldown. A single supported test succeeded and cleared that block through the normal success path, preserving failure history and provider configuration. A consumer that had already recovered naturally was left unchanged. Positive connectivity and scheduled operation were treated as separate evidence.

Another verifier initially interpreted a missing staging file as missing delivery. Positive import history and a stable retained library file established normal source consumption instead. Existing-source, dangling-symlink and changing-library cases remained rejected. Neither this evidence nor a language label established decoded image captions or human playback. A separate replacement-dispatch durability defect and further natural-run checks remained unresolved. This retrospective is non-deployable and makes no zero-failure guarantee.


### 2026-10-20 — Preparation and recovery were not a performance upgrade

A large-model trial separated successful compilation from runtime qualification. One startup admission correction was source-checked, but a later swap-growth stop ended loading before any prompt. Exact closure and restored incumbent behavior were verified; capability and speed remained untested. The retrospective retained uncertainty and earlier coverage gaps instead of treating a completed build as an upgrade. [Retrospective](case-studies/bounded-expert-model-trial.md).


### Retrospective: preserve work across an uncertain response

Follow-up scheduled observations supported the earlier provider repair. A separate routing omission had bypassed an already configured challenge-solving proxy. Narrowly correcting that assignment and using the normal supported recovery path restored scheduled provider traffic without erasing failure history. The observation did not encounter a new challenge, so it did not establish that the resolver had actually run.

Another failure lived in replacement submission itself: pending work could be removed after a failed call, and a retrying transport could repeat an accepted call whose response was lost. An unchanged baseline reproduced the unsafe behavior. The source repair gives each possible submission persistent ownership before transport, separates single-attempt submission from retryable reads, and commits positive acknowledgement with its tracking records. Uncertain outcomes remain held across restart. Fair deferred visits prevent unavailable dependencies from monopolizing the queue.

Independent review found additional mistakes in the first implementation: an invented monitoring restriction could stall valid season searches, completion reporting could match a different episode from the same series, and interrupted native commands could retain ownership forever. Direct scope, pagination, interruption and restart tests corrected those assumptions. An independent isolated run passed all focused and existing integration checks. This established source behavior; it did not establish production deployment or a completed download.

Packaging raised another distinct boundary. The installed executable used combined precompiled components, so a successful library build was insufficient evidence of compatibility. Substitution was held while exact identity, unchanged payloads and the runtime mode were qualified separately. The isolated lifecycle controller was also corrected to avoid forced-stop escalation, reject late readiness and bind the complete artifact before starting it. Runtime qualification and natural delivery remained open. The engineering lesson is to preserve uncertainty, measure the next layer and avoid turning a passing lower-layer test into a wider success claim. This retrospective is non-deployable and makes no zero-failure promise.


A later isolated startup test initially used an authenticated route before setup and correctly failed its deadline. The process was healthy; a public setup-status response exposed the mistaken test assumption. The failed record was preserved, the fixture exited gracefully, and a separately reviewed readiness check was used for fresh runs. Original and unchanged-repacked executables passed startup and graceful-restart comparisons. The patched executable then passed empty-config startup and additive local-migration checks while retaining the original runtime assets. These observations still did not establish authenticated dispatch, lost-response recovery or natural production delivery. The next acceptance boundary required the application itself to produce every dispatch state from a real local request sequence.


## A retry repair that had to survive its own deployment

A submission can be accepted even when its response is lost. Treating that silence as rejection can duplicate work; discarding the queue item can lose it. The repair persisted authority before sending, used a single-attempt transport, and reconciled an exact accepted command before committing the queue transition and its event together. Interruptions stayed failures, and elapsed time alone never authorized another submission.

Verification included 149 source cases and the real isolated application: five scheduled cycles, two restarts and exactly one physically accepted command across response loss, reconciliation and interruption. Existing public contracts and bundled dependencies were preserved. Compatibility of the previous executable with migrated state was checked with searches disabled. A separate natural import joined an actual file across storage, application and player metadata and checked its audio and caption languages; this was not presented as complete backlog fulfillment.

Deployment exposed a different assumption. An unchanged cleanup service performs maintenance immediately at startup, before waiting for its timer. The first switch stopped when tracking hashes changed. Instead of ignoring those tables, the investigation proved the exact retention predicates, orphan relationships, foreign-key effects and schema equality for every changed row. A new reviewed recovery operation then resumed the retained candidate from current state without replaying the original activation or restoring an old database.

The lesson was to test configured startup behavior and complete operational paths, not just individual guards. The live artifact and persistent settings were verified, and an ordinary production tick completed with a truthful next-run time. It had no eligible work; a genuine eligible replacement, overnight observation and human playback remain clearly separated evidence limits. This is a retrospective account of the method, not a deployment recipe or an assurance that unavailable sources can always be obtained.


### Retrospective: a replacement must survive cleanup

A recovery used positive external episode identities rather than season ordinals, partitioned existing and missing files explicitly, and admitted source metadata while paused. An observer repeated an older immediate-state assumption; its failure was preserved and reconciled without replay. Exact source and file-selection ownership then held competing cleanup, with retained protections, runtime fixture checks and post-activation code/configuration evidence. This established protection, not completed transfer or human playback.


### 2026-10-20 — Verify what the player actually selected

A media-recovery audit exposed an evidence mismatch: the source contained a qualified subtitle track, but the player selected a different external track. Copy integrity remained valid; playback-language acceptance needed a separate check of the selected text and exact media item. Preserving the original receipt and adding a correction made the limitation visible. The next recovery step also tested retained-file paths before extending a partial collection.


### 2026-10-20 — Bind durable protection to the source actually present

A retained-source extension completed its copy and selected-caption checks without replacing earlier files. The next acquisition exposed a subtler control gap: a frozen protection specification was correct, but the activation controller still needed to verify that the current source and receipt matched it. Independent review caught the missing dispatch-time comparison before installation.


### 2026-10-20 — Repair the contract at both ends

A recovery completed another bounded file set with matching copy hashes and preservation checks. Its more consequential lesson came from bookkeeping: a producer wrote numeric timestamps while a consumer expected aware UTC strings, allowing one malformed record to stop unrelated work. Historical catchup repaired the current state; validation before creation and visible per-record isolation prevented the same failure pattern from returning through the normal writer.


### 2026-10-20 — A label was weaker than the selected content

A recovery preserved existing files and verified new copies, then found that a selected caption's language label concealed a timing-bound failure. The repair moved content checks ahead of preservation and rechecked current playback state before accepting a no-write result. Natural scheduled observations demonstrated both replacement of a failed caption and preservation of a valid one. Later content changes and unrelated request-status defects remain separate unfinished work.


### 2026-10-20 — A verified result still needs a change boundary

A one-time caption check could not detect a later replacement. A bounded watcher now revisits accepted targets, records unchanged selections without writes, and gives later changes fresh linked authority. Review corrected mutable-key starvation and a false-change observation after fallback. Natural scheduled revisits preserved both accepted outcomes. Other request-status and fulfillment work remains unfinished.


## October 2026 — Durable progress crossed the scheduling and filesystem boundaries

Request reconciliation needed more than a correct final-state predicate. Realistic rotating visits, provider latency and restart exposed lost progress. Exact wide-integer accounting then exposed a separate full-history scanning limit. A failed storage-only qualification was retained, and bounded incremental accounting was qualified before independently checked deployment. Natural progress was observed while missing identity and wider fulfillment limits remained explicit. See the [recurring media retrospective](RECURRING-MEDIA-FAILURES.md#october-2026--pending-work-needs-progress-across-visits).


### Close sibling consumers and verify delivery separately

An expired-command assumption also blocked television recovery even though authentic completed receipts remained. The reviewed correction validates those receipts, preserves unknown outcomes and blocks new submissions when current ownership or activity is uncertain. A distinct manual-source reservation remains held; it cannot be cleared merely because another request has a different number.

One movie canary then completed an actual download, import and exact player-file join. English audio and subtitle stream tags were measured, and availability changed through normal processing. The first premature status assertion remained recorded as a failure. This is bounded delivery evidence, not proof that every pending title has a usable release or that all subtitle timing is correct.


### An owned partial source should not block unrelated work

A manual reservation originally stopped all recovery because its remaining partial files had no narrow admission boundary. Reconciliation established the source's immutable manifest, original owner and import chain. The resulting disposition keeps the source reserved while allowing only positively unrelated owners through fresh identity, path, capacity and activity checks.

Review caught deadline bypasses, nested mount aliases and a deployment operator that accepted a newer receipt baseline than the reviewed one. Focused caller and installer controls closed those gaps before a source-only deployment. A fresh process passed foreign-owner checks and retained the original-owner hold. No download was submitted by this change; broader retry, mapping and fulfillment work remains unfinished.


### Complete membership before a bounded search

A partial episode mapping could silently omit an unresolved member. Recovery now establishes the entire requested catalogue through positive provider identifiers before selecting a bounded batch. Tests caught a final-check dictionary that hid duplicate rows, and review found provider ambiguity outside the selected subset. Both checks now use the complete raw catalogue.

The deployed correction admitted one independently checked search. The command completed without acquiring a source, so the record distinguishes successful search admission from media delivery. Source availability, wider retries and fulfillment remain unfinished; a completed command is not treated as downloaded content.


### A successful loading fix can still end in an unqualified trial

A mixed-precision model trial exposed a runtime dispatcher that recognized the architecture but missed one declared scale format. It fell back to unquantized loading and could not register a required parameter. A narrowly scoped upstream backport corrected the dispatch without changing checkpoint weights. Isolated checks exercised actual parameter registration and loading while explicitly separating synthetic execution context from real GPU arithmetic.

The next load passed the original failure boundary but stopped at an existing host-paging safeguard before the model became ready. Available-memory readings alone did not explain the stop, and the test produced no model response or throughput result. The incumbent was restored and checked through a real answer; retained configuration and conversation snapshots were compared independently.

This is a negative qualification result with verified recovery. A corrected defect, a successful process exit or a large memory reading cannot substitute for a completed inference test. The remaining paging cause stayed unresolved, and protections were not relaxed to manufacture a benchmark.


October 2026: [physical media evidence and retained reservation transitions](RECURRING-MEDIA-FAILURES.md) separated successful transfer, correct language, player selection and future admission. The broader recovery effort remained unfinished.


### Distinguish an experimental stop rule from model failure

A model trial previously ended during loading because a host-wide paging threshold fired. That result established which rule stopped the experiment, but did not establish that the model could not run. The owner authorized one fresh trial with that specific cutoff removed. Paging telemetry and the other memory, deadline, ownership and recovery checks remained; production settings were not broadly loosened. Functional controls checked both the new continuation path and the retained stopping paths.

The candidate became ready and completed local arithmetic, short multi-turn recall, generated-code execution, a tool round trip and a bounded generation measurement. This qualifies only those short, single-sequence checks; it does not establish long-context correctness, concurrent agent capacity, vision, safety behaviour or general model superiority.

The trial closed and the incumbent returned a real correct answer. Configuration and retained conversation comparisons passed. The distinction between observed host paging, candidate-owned paging and out-of-memory failure remains explicit. This is a bounded retrospective result, not a deployment recipe or a general performance ranking.


### A completion flag needs evidence from the body

[This retrospective](MEDIA-COMPLETION-EVIDENCE.md) explains why a duration header, successful exit or expired command record cannot substitute for physical completion. Bounded checks connect admitted bytes to installed content and validated playback tracks while preserving uncertain actions. Separate request-admission adoption passed real-route tests, authenticated live rejections and natural continuation with retained authority.


### 2026-10-26 — Correcting identity before replacing a video

A movie appeared to offer only a trailer because a same-title catalogue lookup associated it with an unrelated short. The existing full-length media did not need replacement. One scoped metadata correction preserved the media and viewing state, and the owner confirmed full-movie playback.

Verification separated three questions: does the catalogue identify the intended work, is the existing media readable, and can the viewer play it? Sampled decoding and near-end packet checks supported readability without claiming exhaustive decoding. An optional content check timed out and was retained as unqualified evidence. The catalogue updated asynchronously; repeated observation confirmed the result without replaying the write. This is a retrospective lesson about evidence boundaries, not a global matching policy or a guarantee against every playback issue.


## Versioning evidence after a quiet-dialogue false rejection

A fixed sampling plan mistook sparse dialogue for insufficient native-language evidence. The correction used bounded independent fallback observations while retaining the acceptance criteria, and interpreted historical proofs under their original sealed authority. Candidate tests and deployment reconciliation passed; natural new-proof execution and live historical compatibility remained open at the checkpoint. [Retrospective](QUIET-SPEECH-EVIDENCE.md).


### 2026-10-27 — Evidence versions and parser boundaries

A follow-up media reliability case strengthened sparse speech evidence without lowering thresholds, preserved versioned historical proofs, and repaired a second parser layer around filenames. Real storage tests caught a backup-permission mismatch missed by mocks; a guarded single recovery subsequently passed ordinary scheduled verification. Wider delivery remained a separate unfinished outcome.


### 2026-10-27 — Testing the clock used by a diagnostic check

Natural execution and historical-proof compatibility closed two checks left open in the earlier checkpoint. Another false hold came from diagnostic output timestamp rounding. Preserving decoded timing passed real codec controls while deliberately damaged input still failed. Earlier records stayed intact and a naturally created worker used the corrected artifact. A separate startup failure remained unresolved, and the broader delivery backlog was not declared complete. [Retrospective](QUIET-SPEECH-EVIDENCE.md).


### 2026-10-27 — A smaller repair after a valid safety hold

A verifier startup failure exposed exhausted session-accounting capacity. When a frozen cleanup plan became stale, it correctly held before mutation. A prevention-only successor removed cleanup capabilities, preserved approval provenance and used independent recovery plus identity-aware checks. Fresh sessions, one manual first execution and subsequent scheduled checks passed. A bounded metadata wait retained the existing validators; complete delivery and reboot persistence remained open. [Retrospective](SESSION-ACCOUNTING-RETROSPECTIVE.md).


### 2026-10-27 — Physical fulfillment after a misleading quality label

A short asset under a feature-length record was replaced through source qualification, original-byte retention and one supported copy import. Installed equality, preserved viewing state, selected embedded tracks and storage-side delivery checks passed. A proposed custom transfer path stayed unactivated after review. Human playback and the wider backlog remained open. [Bounded record](SHORT-ASSET-REPLACEMENT.md).


### 2026-10-27 — An initial automatic supervisor with explicit limits

A parser-context correction naturally closed a false installed-file hold while preserving strict source and target checks. A bounded automatic supervisor then passed real service authentication and natural healthy-suppression checks. The earlier independent-search prototype stayed unactivated. Actionable escalation, production fault recovery and wider content repair remained unproven or open. [Verified scope and failed approaches](AUTOMATIC-SUPERVISION-RETROSPECTIVE.md).


### 2026-10-28 — Logical incidents and a narrator without tools

Real outage delivery closed an earlier untested alert path and exposed duplicate logical incidents. Stable grouping retained uncertainty; isolated actual-framework qualification rejected fabricated tool calls; typed empty-property reads repaired a recovery-reader failure. The successor was installed and reconciled without replay after an unexplained immediate status failure. Natural scheduling and broader repair remained separate requirements. [Follow-up evidence](AUTOMATIC-SUPERVISION-RETROSPECTIVE.md).


The later natural scheduled execution completed against the installed successor: every observed service responded, importer evidence was fresh, no incident was emitted, the model was skipped and the sole durable delivery record was suppressed with zero attempts. The future scheduled time remained valid. This closes the draft checkpoint’s pending scheduling check; it does not prove an induced production recovery or complete the wider content repair.


### 2026-10-28 — State preservation and a truthful return to supervision

A request-mapping correction separated benign pre-write drift from uncertain actions. Full historical preservation was qualified separately from an unchanged short start gate; early attempts held without application effects. The admitted replacement passed state, runtime, persistence and natural-continuation checks. Supported supervisor resume was followed by an actual quiet scheduled execution and a valid future schedule. Invalid observer assumptions were retained and corrected rather than treated as production failures. Broader content repair and human playback remained open.


### 2026-10-28
Replaced latest-result sampling with restart-safe receipt catch-up and moved routine monitoring outside the long-agent queue. Exact deployed readback and natural scheduled progress through catch-up passed. Backup-contract and phase-history mistakes were caught before activation; unknown actions remained reserved. Broader content-replacement automation remained unfinished.

## Recovery simplification checkpoint — 2026-10-29

An experimental repair engine was stopped before activation. A smaller existing-supervisor search handler passed focused checks, was activated and completed a natural scheduled search. Cooldown and quiet-delivery readbacks passed; a completed download was not claimed. See [the recovery case study](SIMPLIFYING-MEDIA-RECOVERY.md).

## Owner-rejected retry regression retired — 2026-10-29

A real request exposed an episode-versus-parent monitoring regression. The added backlog search branch was retired; existing application request ownership and health/import recovery were preserved. A scoped request repair used normal native operations, and actual storage-side transfers were observed. Completion remained in progress.


### A request handoff stopped before monitoring
A newly approved series reached its library manager but every episode remained unmonitored. A permanent review state in the request handoff prevented further progress. The historical failing assertion could not be established; a generic error label was insufficient to diagnose it.

A narrowly scoped recovery used the approved whole-season authority, preserved the original history and admission policy, backed up state, enabled only the requested episode flags, and verified complete resource readback. A normal application search targeted released episodes while future episodes remained monitored. Actual transfer bytes were observed on the storage server. Transfer start is not completed import, and this recovery does not prove a generic permanent fix. The owner-rejected competing retry loop remained retired.

### Repairing a request handoff without adding another worker
A request adapter converted every failed assertion into a permanent review state. An otherwise approved request could therefore leave every episode unmonitored indefinitely. A separate shortcut also treated aggregate library availability as completion of a newly requested season.

The repair stays inside the existing dispatch owner. Only a known generic hold with confirmed ownership and no uncertain current or predecessor action can revalidate. All original request, provider, admission and episode checks still run. A genuine mismatch remains blocked, while a later valid observation can continue. Uncertain effects retain their reservations and are never replayed. A newly approved season reaches the normal outbox even when an older season is already available.

Before-and-after regressions cover recovery, identity changes, uncertain acknowledgements, restart, future episodes and duplicate searches. The replacement image changes only the two intended sources. Deployment retained the old container and full state backups. Normal job timing did not provide the measured maintenance window, so only the existing timer was temporarily rescheduled through its supported control. A later verification timeout required a separately reviewed stopped-state continuation; the consumed stop was never repeated. This was a rollout failure to correct, not evidence that the application itself had failed.

Live scheduling, preservation and request behavior require separate evidence from isolated tests and image builds. Neither this change nor a successful search guarantees that a release exists or that every subtitle is correctly timed.

A real scheduled run after deployment resumed a previously held request. Protected state and the exact original schedules passed readback checks; the resumed health job completed with delivery explicitly suppressed. New-approval dispatch has isolated regression coverage; no synthetic request or external test notification was created. The original historical assertion trigger remains unknown.

### A smaller request interface

Backend language and title exceptions had accumulated into a confusing quality menu. A [two-choice redesign](SIMPLIFIED-MEDIA-QUALITY.md) kept those policies behind the interface, preserved existing assignments and tested timing failures alongside the phone layout.

### Showing verified partial presence

An all-or-nothing metadata check hid episodes that were already present. A [conservative partial result](PARTIAL-EPISODE-AVAILABILITY.md) kept unknown future slots distinct from verified current files and from completion authority.


### 2026-11-02 — Recovery with separate acceptance boundaries

A [seek-recovery retrospective](STRICT-SEEK-RECOVERY.md) follows a narrow deployed verifier fix and source/history recovery while keeping remaining imports explicitly open.


### Separate title hints from content evidence

An acquisition parser confused a subtitle marker with an audio claim. Sixteen isolated-engine cases and the same live cases validated a narrow correction while retaining physical language checks. A donor's installed and missing episodes were separately accounted for, and an unparseable source went through the ordinary replacement search. Aggregate completion remained open.


### A bundle label became an unintended season constraint

A complete replacement bundle exposed a second parsing layer: its parent label was read as a single-season constraint even though individual episode coordinates were correct. Positive inventory accounting, retained exclusions and verified backups preceded a neutral parent-label correction. A fresh native preview accepted the requested subset; full content qualification continued through the existing pipeline. The earlier failed final check stayed explicit.

A competing complete candidate was retained outside automatic processing after consumer-isolation checks. Once-only metadata changes and full source preservation readbacks passed; normal scheduling continued. Preferred-batch qualification and aggregate delivery remain open.


The recovery progressed from source qualification to actual scheduled admission and completed library availability. A narrow owner-context correction preserved independent identity checks; a bounded program-generation bridge kept all historical journals. Measured closed-proof and transport overhead was removed without raising the deadline or adding another retry job. The final helper passed fourteen focused tests and actual source/library equality checks, followed by the real scheduled import and exact player/request-portal availability evidence. Remaining installed proofs and viewer-track checks are still explicit, rather than implied by availability. See the recovery retrospective for the failed intermediate check and retained limits.


The scoped recovery reached completed availability through the existing scheduled importer and its full source/installed proof terminal. Current native-audio/English-caption pairs then passed two read-only checks. Old byte proofs were preserved across separately measured file-identity changes; selected caption bodies stayed on storage. No playback setting needed changing, no new global watch seed was written, and the redundant finite caller was stopped without losing its proofs or renewing its expiry. General automatic alias/descriptor monitoring and human playback/synchronization remain explicit limits. The recovery case study now describes the measured causes, failed intermediate evidence, final behavior and boundaries together.


### A success report can expose another boundary

Final review reproduced another failure: a valid successful-batch report exceeded the monitor's individual input limit, holding ordinary scheduled catch-up. A narrow compatibility change retained the aggregate, state, count, time and identity limits. Tests used authentic copied history and reports, verified the old failure and preserved the historical prefix. Thirty-seven qualification methods passed. Observed memory and processing time were measured rather than inferred from an exit code.

An initial restart then exposed a listener-readiness race. The failed operation stayed failed and consumed; its source publication was not repeated. A separately reviewed reconciliation started the positively stopped service once and retried only read-only connection readiness within one deadline. Four activation and five readiness methods passed, with isolated tests kept distinct from live evidence.

Genuine scheduled executions subsequently consumed the formerly oversized report and caught up. Execution, journal and durable delivery records were joined, and suppressed delivery was not described as sent. The original scheduling and historical boundaries survived. This repaired one reproduced monitor compatibility issue; it did not establish universal automatic handling of every identity or caption edge case.


## November 2 — Partial collection recovery verified

A bounded repair recovered missing items while preserving existing files, without
a new recurring retry system. Completed-source qualification, installed-file hash
matches and unique catalogue mappings established availability. The existing
natural scan completed the request. Human playback and dialogue synchronization
remain untested.
See [the recovery record](case-studies/partial-collection-recovery.md).

## 2026-11-03 — A refresh control without another control channel

A small browser toolbar request was implemented through the viewer's existing
native input connection. The button reloads the displayed tab, requires a ready
connection and ignores rapid duplicates. Old callbacks cannot modify a newer
view. No new service or backend route was needed.

An isolated real browser test proved a document reload and one navigation under
duplicate clicks. The deployed control and rendered view were checked separately
at desktop and narrow widths. Request delivery remains distinct from website
load completion, so the status text promises only that refresh was requested.


## November 3 — Recovering across a catalogue split

A catalogue boundary hid a missing cohort behind an apparently complete season. Stable episode identities, rather than display numbering, defined the repair. Existing files and shared quality choices were preserved.

Some completed sources lacked complete dialogue captions, so physical admission correctly held them. Exact source replacements and a separately validated alternative for one slow transfer addressed the content problem. A finite pass through the existing verifier then resolved delayed parent validation, followed by one backed-up ordering adjustment. No recurring retry system was added. Closure depends on installed-byte, catalogue and viewer evidence rather than a successful download command.


The final scoped checks established the restored main cohort through installed-byte, catalogue and current viewer evidence. An existing historical-request policy seam and a duration-label discrepancy remained explicitly reported. A narrow verification kept metadata identity and content timing as separate authorities; it did not alter the player, media or shared policy. This outcome does not claim universal watch coverage, uninterrupted playback or human dialogue synchronization.

## November 2026 — Restoring isolated browser sessions and extending choices

An owner-requested catalog addition exposed an existing network-policy ordering
drift. The dedicated rules still matched their approved proof, but another
network service had inserted its parent jumps ahead of the required admission
boundary. The repair moved only the owned jumps using atomic non-flushing
transactions; no rule content or unrelated chains were replaced. Existing stopped
connections were recovered through explicit durable operations, preserving browser
profiles, preferences and paused monitoring. A catalog-only child image added two
choices without enabling them or changing purchase limits.

Qualification compared exact deployed catalogs and browser picker links, checked
phone and desktop refresh behavior, and observed distinct real browser egress
with protected state unchanged. An invalid read-only diagnostic argument triggered
the designed database quarantine. Its marker was retained and explicitly reconciled
only after independent review, consistent backup, integrity checks and unchanged
receipt history; no database was restored or unknown operation replayed.

The repair does not guarantee marketplace login, CAPTCHA acceptance, purchases or
indefinite connection uptime. Those provider-dependent actions were not performed.
Future ordering drift remains a detected hold rather than permission to weaken
policy checks or silently rotate addresses.

### Follow-up: make the next action explicit

The owner then identified an ambiguous attention screen: it offered a finish
action before opening the browser and presented recovery as a competing first
step. The revised interface names the next step from current connection and
control ownership. Its prominent open action shares the existing action guard,
and finishing stays disabled until control is ready. Recovery is secondary and
monitoring still requires a separate explicit start. An empty preview stays hidden
until a real image decodes.

Browser tests covered loading, failed opening and retry, duplicate clicks, another
tab's control ownership, checking state, refresh and phone layouts. Deployed asset
identity and preserved state were verified across the item pages. No provider
login, CAPTCHA acceptance or purchase was performed; preserved stale-frame behavior
was not newly fault-injected.

## November 2026 — Direct browser viewing with safe automation boundaries

An owner rejected a confusing manual-control gate and asked for the same direct
browser interaction as an existing game viewer. The new full-width view connects
automatically at a positively verified idle boundary. Viewing running automation
stays passive until an explicit interaction intent pauses it. Connection identity,
first rendered pixels and single-controller ownership remain enforced. Intentional
release prevents polling from immediately taking control again after verification
or starting work. Failed or uncertain control requests are not silently repeated.

Live qualification exposed a retained profile lock naming a stopped predecessor.
The owner was proved inactive at a stopped-worker boundary, full state was backed
up, and only confirmed stale lock markers were archived. Other saved state remained
unchanged before reopening. Real views and native typing, clicking and scrolling
then passed. A scrolling test initially assumed a large local wheel delta meant a
large remote distance; the pinned remote-display implementation emits one notch
per event. Independent review corrected the stimulus while preserving the original
assertion. No application input guard was weakened to obtain a pass.

The result was verified on the actual item pages and at phone sizes, with original
preferences retained. Provider login, CAPTCHA acceptance and purchases were not
performed. Transport/viewer readiness remains distinct from provider acceptance
and indefinite uptime.

## November 2026 — Real website load exposed a proxy resource ceiling

A browser viewer had passed native input checks on a harmless document, yet the
owner still could not use the actual website. Kernel evidence identified a
threaded proxy exhausting its service task allowance. The next safety-check
subprocess could not start, so the connection correctly failed closed. This was
a capacity defect rather than a provider verification problem.

Qualification reproduced the old ceiling with real concurrent proxy connections
and a failed child process. A bounded service allowance then sustained twice the
connection load while the same check succeeded, keeping memory and security
boundaries intact. Healthy sibling services adopted the new kernel setting without
restarting their connections. The failed route was explicitly recovered; an early
pre-listener attempt remained a failed receipt rather than being replayed.

The public browser subsequently loaded the real website and retained healthy
advancing natural checks without new quota rejections. The interface now states
when its connection is stopped and exposes the existing explicit recovery action,
instead of promising that a page refresh will restore it. Provider login, challenge
acceptance, purchases and overnight reliability were not exercised. The lesson is
to qualify actual website concurrency and monitor-process headroom, not equate a
working remote canvas with a usable connected application.

### Fair turns for request processing

A long request revealed that one phase could use the entire work window before another phase received a turn. The repair records which phase is owed work, so an interruption or restart does not continually favor the same phase. The original identity and duplicate-action safeguards remain in force. The first real follow-up progressed through both phases, while source availability remained a separate limitation.


## November 8 — Restore the requested runtime before expanding orchestration

A native-image restoration demonstrated both functional success and the cost of overcomplicating startup before restoring a known model. Actual daemon probes, preserved failed attempts and bounded classification tests supported the result; they did not establish a continuous notification service. See [the restoration case study](case-studies/native-vision-restoration.md).


## November 9 — Prove event intake and notification acceptance separately

A selective-listing project replaced periodic scans with events and removed stock interpretation after owner corrections. Caption-first decisions reduced unnecessary image work; versioned persistence and immutable send intent addressed stale results and duplicate risks. One approved example was provider-accepted, while natural arrival and phone presentation remained unproven. See [the retrospective](case-studies/live-listing-events.md).


### Follow-up on photo false positives

Two real false alerts revealed that artwork classification could override the identity on a printed card. The correction prioritizes the grading label, uses printed names for matching and preserves the fast caption route for clear titles. See the [listing alert case study](case-studies/live-listing-events.md#follow-up-on-photo-false-positives).


## November 11 — Protect the working assistant while adding capability

A model-addition experiment exposed a preparation interruption, request-budget integration failures and stale readiness evidence. Scoped corrections preserved the recovered primary during qualification; bounded concurrency and actual assistant chat passed, with lifecycle and endurance limits retained. See [the case study](case-studies/co-resident-secondary.md).


### November 11 — Attribute the added workload explicitly

A follow-up corrected unknown GPU attribution for a newer runtime, with separate named memory entries, conserved totals and both resource views tested without model actions. See [the follow-up](case-studies/co-resident-secondary.md#follow-up-make-added-capability-visible-in-resource-accounting).


### November 11 — Recover from an independent model load

An independent loader exhausted shared headroom after an optional trial had reached readiness. Recovery retained the assistant recipes, preserved chat history and disabled only an owner-approved web-chat provider. The remaining access and endurance limits are explicit in the [outage follow-up](case-studies/co-resident-secondary.md#outage-follow-up-separate-loaders-share-the-same-memory).


### November 11 — Qualify an optional writer through the existing chat

A renewed trial preserved working assistant processes, investigated a pre-load CUDA failure and verified actual concurrent generation plus a saved browser conversation. The [writer follow-up](case-studies/co-resident-secondary.md#optional-writer-follow-up-test-the-actual-chat-path) separates the scoped candidate setting from unproven causality, boot behavior, long-form quality and refusal claims.


## 2026-11-11 — Narrow OCR evidence before vision fallback

English-only OCR performed well on grading labels but failed the Japanese-title sample. The accepted hybrid uses a positive-only printed-label shortcut, keeps caption matching first and retains local multimodal inference for everything unverified. Full-photo regression, worker isolation/failure recovery and receipt-preserving live activation passed. Failed larger-reader trials and untested natural-delivery/endurance limits remain explicit. See the live-listing case study and verification record.


## 2026-11-11 — Desktop model memory yields while idle

An idle resident model was using most of a desktop accelerator. A model-specific native timeout now releases its weights and context after inactivity and reloads on demand. The manager and unrelated presets stayed unchanged. Two natural idle cycles and a real wake response passed; cold reload delay, remaining driver allocation and untested reboot/endurance remain explicit. See the workload-memory case study and verification record.


## 2026-11-11 — A standing release topic in the existing report

A requested model-release watch was added to the current daily report rather than creating another schedule. First-party evidence and explicit preview-versus-downloadable distinctions guide the search. Live instruction readback and unchanged job configuration passed. This records a configuration checkpoint only: its next natural run and durable delivery have not yet occurred and remain unverified. No inference service or notification destination changed.

### November 12 — A preference still needs evidence

A subtitle preference exposed a useful boundary: a format label does not prove that a track contains the intended dialogue. Content-qualified ranking was introduced within a frozen retrospective scope. A short validation deadline then exposed redundant extraction; moving the preference upstream and reusing exact completed evidence solved that path within the existing verification workflow. See [verification](VERIFICATION.md#qualified-subtitle-preference).


## 2026-11-17 — Consistent optional-model temperature cutoffs

An explicit owner policy change was applied consistently to admission and running checks for two optional model services. Scope was limited to three constants, with exact source comparisons and installed-code boundary checks. The main inference service stayed unchanged and healthy. The optional services remain stopped, and the policy becomes effective on their next start. No thermal stress, recovery or additional model deployment is claimed.


## 2026-11-17 — A secondary replacement that preserves the client contract

An expert-model replacement retained the established secondary interface and higher-priority assistant. Review caught a context-window mismatch and an interrupted-retention retry defect before final qualification. Exact asset checks, real agent/tools/streaming, restart recovery, conversation preservation and process-bound memory reporting passed. Failed permission and verification fixtures remain recorded rather than silently rescored. Full-window quality, refusal behavior and endurance remain untested. See the co-resident-secondary case study and verification record.


## 2026-11-17 — Exposing an existing secondary through the normal chat app

An already-qualified secondary became selectable through one native connection in the existing chat app. The existing providers, access settings, defaults and conversations were preserved. A real menu selection and saved response proved the route; refresh, duplicate submission and discovery-error recovery were checked at desktop and phone widths. The work reused the current application and resident model. See the verification record for bounds.


## 2026-11-18 — Let a hosted model build an application locally

The owner requested direct file creation and execution from a hosted coding model. A dedicated workspace preserved existing local assistants and private knowledge. Review and live checks exposed network, checkpoint, hybrid-configuration, compressed-response and encoded-header failures before final qualification. [What changed and what remained unproven](case-studies/hosted-model-local-application-workspace.md).


## 2026-11-18 — Restore replies to coding-agent questions

A real user interaction revealed that the coding gateway admitted new tasks but omitted question replies. Two narrowly validated native operations restored routing while preserving the waiting session and existing boundaries. Fixture forwarding and live browser routing passed; no real user answer was replayed. [Evidence and limits](case-studies/hosted-model-local-application-workspace.md).


## 2026-11-18 — Recover a coding session without taking over its application

A request for assistance exposed a backup design that recopied unchanged dependencies at every checkpoint until its bounded storage could no longer admit another operation. The application model also spent repeated attempts acquiring an unavailable browser. A cold, verified data copy preceded bounded filesystem growth; future checkpoints now share validated backup contents while retaining independent version manifests and all predecessors. No live workspace file is linked into backup storage.

Offline filesystem checks and all pre-existing entry comparisons passed. The original coding session survived restart, and a second checkpoint of the same dependency-heavy workspace added roughly a hundred and fifty kilobytes rather than another full copy. Isolated corruption, capacity, race, concurrency and publication-interruption tests preserve fail-closed behavior. Targeted coaching returned implementation to the application model; this is recovery evidence, not proof that its application is finished or that external integrations work.

See [the application-workspace case study](case-studies/hosted-model-local-application-workspace.md) for boundaries and remaining limits.


## 2026-11-18 — Preserve the owner's choices through asynchronous saves

A follow-up requested a grouped list of exact supplied links, with explicit choices and no added purchase cap. The application model kept source ownership while targeted review and real browser checks exposed quantity coercion, late-response overwrites and recovery-path races. The verified chooser preserves unresolved links honestly and does not activate work merely by adding options. [Evidence and limits](case-studies/hosted-model-local-application-workspace.md).


## 2026-11-18 — Separate a checkout simulation from private account login

A sample checkout selected an unintended payment method while the interface offered no real sign-in path. The correction labels fictional payment data and separates owner-operated login from unverified application execution. Native browser tests exposed a blocked image format and a double-close fault that connection-only checks missed. The guest login form was qualified without entering credentials; authenticated account, payment and transaction behavior remain owner-dependent and unproven. [Evidence and limits](case-studies/hosted-model-local-application-workspace.md).


## 2026-11-18 — Simplifying automation without hiding uncertainty

A shopping monitor repair replaced a crowded setup flow with item choices and explicit Start/Stop. The engineering work separated durable user intent from temporary browser readiness, and separated an accepted order from proven payment. Native browser fixtures, restart recovery and the deployed chooser passed. Authenticated merchant checkout and actual challenge-provider acceptance remain unverified; this is a repair checkpoint, not a claim of unattended purchasing success. See [the case study](CASE-STUDIES.md#simple-controls-durable-intent) and [verification limits](VERIFICATION.md#simple-controls-verification).


## 2026-11-19 — Separating observation, verification and usable access

A shopping-monitor follow-up separated passive observation from input control and added item previews without changing run authority. A controlled profile comparison showed why changing network exits alone did not clear a merchant restriction: a stale verification cookie had to be invalidated while preserving the rest of the session. Native tests also reproduced two timing bugs that mistook an unfinished stock panel for unavailability and missed a late account header. These repairs were activated and tested, but provider acceptance remained intermittent and sustained two-item merchant access is still unqualified. See [the case study](CASE-STUDIES.md#observation-challenge-and-recovery-boundaries) and [verification limits](VERIFICATION.md#observation-and-recovery-verification).


A subsequent image-round fallback was activated after native and exact-artifact tests. Recognition stays tied to the existing browser connection and exports only the verification crop. Live endurance remains an explicit open requirement.


Live follow-up caught an expired outer checkbox intercepting image input. Ancestor-frame checks and expiry handling were corrected and tested without replaying the consumed answer. The original uncertain outcome and the open endurance requirement remain explicit.


A further native regression separates interrupted tile selection from final verification, and preserves Stop arriving during a browser read. Only the changed adapter suite was rerun after proving all other source and test hashes unchanged; endurance remains open.


A bounded diagnostic follow-up isolated a dynamic-grid reflow boundary and added delayed-image regressions. A separate owner screenshot exposed a misleading, unreadable reconnect page during a worker update; corrected public assets passed failure/recovery and phone checks without restarting the service. Merchant endurance remains explicitly unqualified.


An owner-requested cadence change exposed session and evidence errors: temporary sign-in cookies were lost across browser relaunch, generic account text was insufficient login proof, and Start could select an old anonymous challenge tab. Bounded native regressions now cover session continuity and fresh signed-in product views while preserving Stop, account and financial boundaries. The earlier authenticated-session claim was corrected; live acceptance remains explicit.


November 19 update. An unsuccessful verification now leaves a clear pause that survives reopening the application. The owner chooses when to try again.


## 2026-11-19 — An additional printed-certificate watch rule

A card-sale listener gained an owner-selected certificate-suffix criterion alongside its existing character-family interest. A previously valid negative shortcut became incompatible: a different character in a caption could still have an interesting certificate in the photo. The change preserves positive caption shortcuts and the existing event and delivery boundaries. Printed-label recognition remains local; numbers in prices and card identifiers do not qualify.


## 2026-11-19 — Verification across several image rounds

A verification integration repair separated intermediate progress, temporary image loading, unused answers and unknown side effects. Real browser inspection also found clipped challenge content and delayed picture replacement. The delivered changes retained native input guards and durable paid-task history. Bounded live solve checkpoints succeeded; a later repeated-read probe re-challenged the browser, so lasting merchant access and purchasing remained separate, unqualified outcomes. See [the case study](CASE-STUDIES.md#verification-across-several-image-rounds) and [verification](VERIFICATION.md#image-round-integration-verification).


The next checkpoint distinguished a confirmed provider refusal from an uncertain submission. Only the former gained a finite human retry with a durable preimage. A later same-browser read requested verification again, and a separate partial-selection visibility failure remained unresolved. The engineering record preserves those limits instead of treating a successful short solve as consistent access.


Longer testing exposed owned partial selections that could not recapture and a frame-destruction race after acknowledged verification. Both gained bounded recovery with retained input and ownership guards. The evidence distinguishes real upstream-control testing, complete accepted challenges, later merchant verification and historical unknown outcomes. The delivered follow-up accepted 3 complete challenges in one browser; later verification and long-running shopping remain separate qualifications.


## 2026-11-19 — Challenge-only authority and pending evidence

A game verification integration separated permission to answer a challenge from permission to run the game helper. The native form handler bound each answer to its original image, document and preference revision. Manual input invalidated that authority before reaching the browser. Durable provider receipts retained task intent and unknown acknowledgements so interruptions could not silently rebill or replay an answer.

Browser tests covered a disabled Claim control, stale images, manual takeover, duplicate input and unchanged helper Stop. Real viewer testing caught a signed capability-message length that the new activity detector initially rejected; a bounded parser correction restored the connection. Phone layouts, stale preference responses, retry and refresh recovery passed. A real provider read a synthetic code correctly. No live game challenge was available after maintenance, so game acceptance remained unproven and the helper was left stopped.

Continued merchant verification testing also overturned a premature stopping point: three successful challenges did not establish consistency. An expiry-priority repair passed native regression checks, but a longer trial still stalled at a different expired-widget state. The record keeps that investigation open and does not infer a connection-reputation cause from repeated challenges alone.


## 2026-11-20 — Human continuity and verification tied to a request

Continued merchant trials motivated explicit human task continuity after a bounded comparison, with the longer deployed trial still open. Game verification gained checks for its exact form and response contract, including late manual interruption and durable retry limits. Synthetic provider and browser checks passed; natural game acceptance remained unproven and the helper remained stopped.

See [the case study](CASE-STUDIES.md#verification-tied-to-a-human-task-and-a-game-request) and [verification limits](VERIFICATION.md#human-continuation-and-game-response-verification).


## 2026-11-20 — Empty challenge pages and bounded recovery

A five-challenge trial exposed an empty verification page after earlier accepted solves. The repair used prior positive context to authorize a limited read-only refresh, preserved pending-answer and manual-control barriers, and aligned the caller wait with the bounded operation. Native and delayed-response reproductions passed; the next deployed live trial remained open.

See [the case study](CASE-STUDIES.md#a-challenge-that-never-rendered) and [verification limits](VERIFICATION.md#empty-widget-and-delayed-response-evidence).


## 2026-11-20 — Owned expiry and client-specific timing

Continued live testing exposed expiry during a partially applied image round. The repair retained normal reopening, added a bounded refresh for an ignored opening and checked widget identity again immediately before navigation. Scope checks also restricted a timing extension to its intended client. All final native and retained suites passed; the new live qualification remained open.

See [the case study](CASE-STUDIES.md#retiring-an-owned-expired-question) and [verification limits](VERIFICATION.md#expiry-recovery-and-shared-client-scope).


## 2026-11-20 — Acknowledged loading-document handoff

A closed three-solve trial exposed a missing recovery handoff after a successful navigation reached another empty loader. A bounded, document-bound permission now connects those phases while retaining the existing retry allowance. Exact-image native and retained tests passed, and the activated source was checked. A new live qualification remains open.

See [the case study](CASE-STUDIES.md#carrying-recovery-across-a-loading-document) and [verification limits](VERIFICATION.md#acknowledged-loading-handoff-checks).


## 2026-11-20 — Expiry after an acknowledged verification

A closed zero-solve trial revealed a terminal-result boundary after an acknowledged verification reached a fresh but expired question. A narrowly bound retirement path now feeds existing recovery while preserving uncertain-action and input fences. Exact-image native and retained checks passed, followed by activated-source verification. Live repeated qualification remains open.

See [the case study](CASE-STUDIES.md#expiry-after-acknowledged-verification) and [verification limits](VERIFICATION.md#acknowledged-verification-expiry-checks).


## 2026-11-20 — Independent chapter modes, phase ignition and usable browser size

Added manual, short and conditional balance chapter choices plus an independent once-per-phase consumable preference. Durable intent and positive observations protect against repeat toggles after lost replies, restarts or manual extinguishing. A small-browser report prompted measurement of the genuine remote canvas inside its embedding and a corrected layout. A separate verification investigation retained its unresolved live limits while adding narrowly bounded pre-upload name-lookup recovery.

See [the case study](CASE-STUDIES.md#independent-game-controls-and-observed-phase-actions) and [verification limits](VERIFICATION.md#chapter-phase-and-transport-qualification).


## 2026-11-20 — Reassessing a repeated verification failure

A longer trial showed healthy provider transport alongside repeated verification rejection and expiry. It was stopped at a proved unused-task boundary, all paid outcomes were reconciled and the owned browser closed. A bounded human-only continuation comparison replaces an indefinite unchanged paid loop; its hypothesis and live acceptance limits remain explicit. That comparison completed one full solve, then closed at its rejection limit; later page visits still required verification.

See [the failure study](CASE-STUDIES.md#stopping-a-repeated-recognition-failure-safely) and [verification limits](VERIFICATION.md#transport-success-does-not-establish-verification-success).

The qualified continuation adapter is now active with unchanged runtime configuration. The longer installed-policy test has one complete acceptance so far; repeatability remains under observation. A premature manual-comparison request also led to a concrete readiness check: the closed owner browser was opened, then actual interactive pixels and a passive phone view were verified without starting shopping.


## 2026-11-20 — Six accepted challenges, continuity still open

An activated continuation change completed a finite six-solve test with every paid outcome reconciled and the diagnostic browser closed. Each accepted challenge allowed a fresh product read, but another read requested verification again. The resulting record separates repeated acceptance from sustained access and does not claim the entire reliability problem is solved.

The visible-browser workflow was also corrected: a home page was not a usable manual verification test, even when real pixels were arriving. Normal navigation exposed an actual product checkbox, then released control while shopping remained stopped.

See [the measured case study](CASE-STUDIES.md#six-accepted-challenges-with-a-separate-continuity-failure) and [the verification limits](VERIFICATION.md#repeated-acceptance-and-access-continuity-measured-separately).


## 2026-11-20 — Registered location panels and a corrected recurrence hypothesis

Game settings now follow a fresh location identity and load each supported location through an independent module. The first module preserves the existing chapter and consumable behavior; global hunting and reward controls remain independent. Unit, browser, full remote-view integration and actual deployed checks passed after a backed-up owner-approved update, with hunting left stopped.

A separate verification investigation reproduced the recurring challenge through ordinary refresh input in the original browser. This corrected an earlier diagnostic-cache hypothesis without inventing a new cause or claiming sustained access.

See [the modular panel study](CASE-STUDIES.md#modular-settings-follow-the-current-game-location) and [verification evidence](VERIFICATION.md#modular-location-panel-qualification-and-activation).


## 2026-11-20 — Follow the image through the native application boundary

A reward automation failure involved three distinct boundaries: the wrong screenshot region, hidden submit-button labels and an inactive retained success message. Correcting recognition alone could not repair the full flow. Source-pixel capture, visible-label validation, active-message observation and bounded paid recovery were qualified and activated. The current reward cleared and owner-authorized hunting resumed.

An event-driven pause watcher now resumes promptly after clearance while preserving explicit Stop. Original uncertain confirmation remains honestly recorded; future natural event coverage is still open. A wrong-target candidate was withdrawn without deployment, and a separate network experiment makes no unsupported claim about verification improvement.

See [the application-boundary study](CASE-STUDIES.md#correct-recognition-can-still-fail-at-capture-and-application) and [verification evidence](VERIFICATION.md#reward-pixels-visible-labels-and-prompt-resumption).


## 2026-11-20 — Follow the HUD's live state and inspect the obstruction

An automatic consumable action waited despite valid supplies and the correct phase. The investigation found both a stale data source and the automation helper covering its own target. Live-source selection and a narrowly filtered element stack repaired those boundaries while preserving native game input and foreign-overlay guards.

Browser qualification and deployed readiness checks pass; the owner's manually completed episode remains untouched. Default chapter behavior was retained, and the next natural automatic ignition remains an explicit limit.

See [the stale-state and obstruction study](CASE-STUDIES.md#a-valid-automatic-action-blocked-by-stale-data-and-its-own-controls) and [qualification evidence](VERIFICATION.md#live-state-and-layered-overlay-qualification).


## 2026-11-20 — Separate initial equipment setup from continued enforcement

Phase-specific equipment now has independent durable completion for two requested slots. Exact owned-item selection, normal native handlers and recorded intent deliver the initial setup; owner changes afterward remain respected. An already-correct slot was left alone during the qualified live setup, while the other change was acknowledged and confirmed.

Native-library, application, UI and gateway checks passed, including restart recovery, partial stock, unknown outcomes and phone widths. A new natural phase was not forced merely to produce a completion claim.

See [the phase equipment study](CASE-STUDIES.md#equipment-setup-once-per-phase-with-manual-changes-preserved) and [verification evidence](VERIFICATION.md#native-equipment-contract-and-durable-slot-completion).


## 2026-11-20 — Extend once-per-phase equipment to normal writing

The existing story equipment controller now selects a separate owned cheese and charm for normal writing and retains its final-phase setup. Per-slot durable handling preserves later manual changes, and already-correct gear is left untouched. Native, application, UI and gateway regressions passed.

See [the phase setup study](CASE-STUDIES.md#two-phase-specific-setups-through-one-equipment-controller) and [verification coverage](VERIFICATION.md#writing-phase-equipment-and-retained-final-phase-behavior).


## 2026-11-21 — Make the displayed countdown follow the pending action

A frozen approximate delay was replaced with a ticking total countdown. One random delay is shared by the prediction and eventual wait, and the active display follows the action deadline. Cooldown, offset and minimum gap are included without weakening Stop, verification or readiness checks. Fourteen browser cases and live ticking-display checks passed.

See [the countdown study](CASE-STUDIES.md#tie-a-live-countdown-to-the-scheduled-action) and [verification coverage](VERIFICATION.md#countdown-deadline-and-cancellation-coverage).


## 2026-11-21 — Balance bait contributions as well as chapter choices

The story planner now evaluates page totals, resulting percentages and genre progress together when choosing a writing bait and offered chapter. The stronger bait can improve a missing genre or dilute another one; the weaker bait sometimes wins. A separate final-phase gain corrects the earlier coupling to current bait.

Eighty-one focused and retained cases pass. A durable per-chapter setup respects later manual changes, uses only the two approved owned baits and retains uncertainty without replay. Live activation preserves the current story and settings while confirming the chosen bait and restored running intent.

See [the story-mix study](CASE-STUDIES.md#choose-writing-bait-from-the-whole-story-mix) and [verification coverage](VERIFICATION.md#joint-bait-chapter-and-page-share-verification).


## 2026-11-21 — Complete a writing setup without replaying its bait change

A per-chapter bait choice now selects its matching charm as an independently recorded setup. Existing completed bait work is retained while only the newly requested component changes. Later manual choices and uncertain outcomes remain protected. Forty-five focused and retained cases pass, and the live charm-only change is acknowledged without altering the earlier bait record.

See [the dependent equipment study](CASE-STUDIES.md#pair-a-dependent-charm-with-the-recorded-bait-choice) and [verification coverage](VERIFICATION.md#paired-equipment-and-independent-completion).


## 2026-11-21 — Isolate uncertain imports

A failed import no longer blocks unrelated episodes. Exact-target exclusion preserves duplicate protection; eight regression checks and the repaired library entry passed. See [the engineering record](IMPORT-FAILURE-ISOLATION.md).


## 2026-11-21 — Correct the objective before defending a planner choice

A measured common-work bias was removed from a bounded chapter planner. Joint unlock chance is now divided by additional next-writing and Postscript catches, with an explicit shortfall fallback when every visible plan has zero chance. Ninety checks and live served-panel verification passed. The current choice remained the same for a defensible conditional efficiency reason.

See [the scoring study](CASE-STUDIES.md#remove-common-work-credit-from-a-bounded-game-planner) and [verification](VERIFICATION.md#corrected-scoring-qualification).


## 2026-11-21 — Put the decision and its trade-off first

A chapter planner now displays its chosen chapter, bait, chance, catch cost and page-mix reason in one readable card. Comparisons and setup controls expand on demand. Seventeen focused and retained tests plus twenty-one location checks passed; the live static update preserved game state and automation.

See [the interface study](CASE-STUDIES.md#make-a-planner-explain-its-choice-without-crowding-the-game) and [verification](VERIFICATION.md#decision-explanation-and-compact-viewer).


## 2026-11-21 — Keep unused work recoverable without replaying uncertain input

A duplicate paid verification request came from discarding a correct unused answer after browser capture invalidation. Fresh account-and-image binding now recovers that answer, while a separate identical-challenge fence prevents a second charge. Forty-six regression and retained checks pass, with the live update preserving paid history, preferences and running intent. The next natural challenge remains unobserved.

See [the recovery study](CASE-STUDIES.md#reuse-an-unused-answer-instead-of-paying-twice) and [verification](VERIFICATION.md#unused-answer-and-duplicate-charge-regression).


## 2026-11-21 — Remove the polling wait after a chapter update

Read-only transition and rendering notifications now wake the guarded equipment worker immediately. Timed browser tests show the poll delay removed while manual choices, completion journals and uncertain inputs remain protected. Sixty checks pass; live listener connection, current equipment and running intent are verified. The next natural transition is still an observational limit.

See [the notification study](CASE-STUDIES.md#wake-equipment-setup-when-the-chapter-changes) and [verification](VERIFICATION.md#chapter-transition-latency-and-retained-authority).


## 2026-11-21 — Prefer short chapters within a whole-run reroll budget

Native chapter rerolls now validate the three-unit cost, prefer Short and accept Medium when resources are tight, while avoiding automatic Long chapters. The reserve labels its unknown-odds assumption. Durable intent and matched acknowledgement prevent uncertain spending from being replayed. One hundred thirteen checks pass; the live free Short offer is observed without spending. A necessary real charged reroll remains unobserved.

See [the budget study](CASE-STUDIES.md#budget-chapter-rerolls-without-pretending-the-odds-are-known) and [verification](VERIFICATION.md#reroll-budget-paid-acknowledgement-and-no-replay).


## 2026-11-21 — Apply the requested writing pair after genre unlock

Unlocked writing now uses its requested ordinary bait and charm once per chapter, while the later reward phase keeps its special pair. A versioned policy context corrects the old fulfilled choice once and preserves manual overrides and unknown-input protection. One hundred nineteen checks pass; the actual equipped writing pair and running intent are verified.

See [the equipment study](CASE-STUDIES.md#separate-unlocked-writing-equipment-from-unlock-optimization) and [verification](VERIFICATION.md#phase-specific-gear-and-one-time-policy-correction).


## 2026-11-21 — Recognize a completed reroll without replaying it

A successful resource spend had been blocked as unconfirmed. The actor now recognises a new owned native journal entry with the exact deduction and unchanged action context, while retaining network acknowledgement and unknown-result barriers. Two observed historical attempts are reconciled with preserved preimages. Forty-eight final checks pass after broader qualification. Two live rerolls are automatically acknowledged, followed by a suitable target selection and no further spending.

See [the confirmation study](CASE-STUDIES.md#confirm-resource-spending-from-the-native-outcome) and [verification](VERIFICATION.md#native-journal-acknowledgement-with-exact-resource-binding).


## 2026-11-22 — Reserve later-phase resources and keep a private night audit

The game helper now protects a later-phase resource reserve in planning and native input, applies the requested phase equipment, and records overnight decisions and actual journal events. A separate sandboxed morning report uses durable fixed-recipient delivery receipts. Broad qualification and final boundary checks pass, and live collection is observed across midnight. The first scheduled delivery and next natural reward-phase transition remain explicit future checkpoints.

See [the audit study](CASE-STUDIES.md#protect-later-phase-resources-and-explain-overnight-actions) and [verification](VERIFICATION.md#overnight-audit-and-future-delivery-checkpoint).


## 2026-11-22 — Qualify a looped model behind an existing assistant alias

The owner selected a new uncensored multimodal model as the secondary assistant. Architecture and template support were qualified before replacing the old backend at an observed idle boundary. Actual assistant tool use, restart, concurrent replies and truthful resource attribution passed; a concurrent scheduled session was distinguished from transcript loss. [Evidence and limits](case-studies/co-resident-secondary.md).


## 2026-11-22 — A specialist writer, a failed load and a bounded recovery

A story-only model needed its native prompt contract carried through the client. The first accelerated load interrupted both assistants; recovery and a CPU-only alternative were verified separately. [Evidence and limits](case-studies/story-completion-contract.md).


## 2026-11-22 — Queue optional GPU model loading

The owner rejected CPU mode and chose a resident primary with two specialists sharing one queued accelerator slot. Loading and inference are serialized, with actual device allocation, writer closure and secondary restoration checked. [Evidence and limits](case-studies/optional-model-gpu-queue.md).


## 2026-11-22 — Recover settled missing imports automatically

The existing importer now safely retries a verified missing target without repeating uncertain submissions or blocking unrelated work. A live failed episode recovered on the first natural attempt, with complete installed-byte verification. See [the recovery record](AUTOMATIC-IMPORT-RECOVERY.md).


## 2026-11-22 — Recover a missed report and narrow its content

A natural morning report failed before transport because application ownership validation did not match the protected service credential. A measured permission-aware repair passed the actual credential-loader preflight and recovered delivery with a verified receipt. Known pre-network failures may retry within a fixed budget; accepted and uncertain sends cannot replay. The owner requested decision-only reporting, so ordinary hunts and idle progress are omitted while underlying evidence remains private and intact. The future scheduled run remains an explicit checkpoint.

See [the credential study](CASE-STUDIES.md#qualify-credentials-in-the-real-scheduled-sender) and [verification](VERIFICATION.md#scheduled-credential-repair-and-decision-only-reports).


## 2026-11-22 — Repair phase acknowledgement and isolate a sidebar failure

A guarded ignition adapter now checks actual handler readiness and stable current state across the measured first-party action contracts. Focused regression checks and a controlled real native ignition passed after activation, while uncertain attempts remain non-replayable. The next natural phase entry is still a future checkpoint. A separate request comparison isolated a third-party header rejection behind a sidebar error; diagnosis did not silently become an extension modification.

See [the phase-action study](CASE-STUDIES.md#acknowledge-a-phase-action-from-stable-game-state) and [verification](VERIFICATION.md#guarded-phase-ignition-and-request-shape-diagnosis).


## 2026-11-22 — Recover a frozen verification submission

A provider-solved challenge had left the game frozen in sending state after a network error. Bounded native challenge replacement now permits recovery without replaying the consumed answer or erasing uncertain history. Thirty-two focused cases passed, and the existing live stall cleared through one fresh paid task with normal running restored. Rollback preserves current history and compatible receipt readers.

See [the recovery study](CASE-STUDIES.md#replace-a-failed-challenge-without-replaying-its-answer) and [verification](VERIFICATION.md#frozen-verification-recovery-qualification).


## 2026-11-22 — Reconcile equipment at a policy boundary

A correct mode selection had left equipment owned by the previous optimizer marked fulfilled. Equipment ownership now includes the policy boundary, applies the new pair once and preserves later manual overrides. Thirty-two focused cases and live current-chapter correction passed, with authentication, preferences, paid history and the provider process preserved.

See [the mode-boundary study](CASE-STUDIES.md#a-mode-change-creates-one-new-equipment-decision) and [verification](VERIFICATION.md#equipment-policy-boundary-qualification).


## 2026-11-23 — Keep the last-used specialist warm

Eager restoration of another model caused avoidable cold starts. The optional GPU queue now retains its last-used model until a real competing request arrives, with residency and explicit switching verified. [Evidence and limits](case-studies/optional-model-gpu-queue.md).


## 2026-11-23 — Verify a resident model pool

A targeted clean-cache measurement and revised ordered loading made a resident pool work in a finite local trial. Queueing now controls execution rather than swapping models, with contexts and GPU execution retained. [Evidence and limits](case-studies/optional-model-gpu-queue.md).


## 2026-11-23 — Connect the selected local assistant to host tools

An explicit owner request added a private execution path, verified by model-created file contents and saved native chat. Existing user authority and scope boundaries remain explicit. [Evidence and limits](case-studies/local-assistant-host-access.md).


## 2026-11-23 — Fix writing resources without disabling chapter planning

The owner replaced optional premium writing optimization with one fixed writing pair in every chapter mode. Planning projections, fallback behavior and native dispatch now share that policy, while chapter optimization and later-phase rules remain available. Thirty-three focused cases and current live equipment, forecast and running-state checks passed. The earlier mode-boundary fix remains historical; this explicit policy change supersedes premium writing permission.

See [the policy separation study](CASE-STUDIES.md#separate-chapter-optimization-from-writing-equipment-authority) and [verification](VERIFICATION.md#fixed-writing-equipment-policy-qualification).


## 2026-11-23 — Apply the operator-selected memory reserve consistently

A measured soft-reserve shutdown prompted an explicit operator policy change across the resident pool. Boundary checks, primary process-preserving supervisor adoption and actual restored replies qualified the change. [Evidence and limits](case-studies/operator-memory-reserve.md).


## 2026-11-23 — A model is portable only after its runtime is qualified

Moving a local specialist between machines exposed a compatibility gap: the destination engine was older than the model architecture. The solution preserved the existing manager and startup workflow, retained a reversible engine backup, and added one model choice after validating a compatible GPU runtime.

Qualification covered real replies, structured tool use, streaming, a synthetic vision input, idle memory release and wake-up. A previously selected model was checked after the upgrade. The browser path was also exercised through an actual response, refresh and a narrow layout. These were bounded integration checks, not claims of superior model quality, full-context accuracy or indefinite stability.

The most useful failures were in assumptions about state. An unloaded catalog differs from a sleeping process; a control acknowledgment can precede actual closure; and a persistent event stream can keep a correct page from ever becoming network-idle. Tests were revised to observe the native contract while retaining the failed evidence. A concurrent authorized change elsewhere was documented rather than undone.

The engineering lesson is to preserve the user's workflow while checking model identity, runtime compatibility and lifecycle separately. A model appearing in a dropdown is the beginning of verification, not the end.


## 2026-11-23 — Recover unusably slow transfers without deleting partials

The scheduled monitor now distinguishes sustained unusably slow progress from healthy movement. A natural handoff preserved the old partial and continued with a faster source;29focused tests passed. See [the recovery record](SLOW-TRANSFER-RECOVERY.md).


## 2026-11-23 — Automatic local context compaction for long tool sessions

Measured context overflow led to aligned capacity and client metadata, local summaries that preserve saved history, and lossless repeated-log compression. Above-threshold continuation, browser tool use and preserved resident engines were verified. [Evidence and limits](case-studies/automatic-context-compaction.md).


## 2026-11-23 — Qualify the frontend, execution identity and context lifecycle

A local specialist reached the expected browser workflow with real owner tools, a read-only reference boundary and automatic context checkpointing. Native routing and normal-account permission tests corrected gaps that engine-only tests had missed. [Evidence and limits](case-studies/frontend-tools-and-context.md).


## 2026-11-23 — Add native web search without changing host authority

A free native search capability was qualified in the existing local-model interface, with actual structured sources and preserved host tools/context. Existing account and conversation state were retained. [Evidence and limits](case-studies/frontend-tools-and-context.md#web-search-as-a-native-capability).


## 2026-11-23 — Expand application authority with explicit owner scope

An owner-approved expansion replaced historical reference-only restrictions with file and application tools. Synthetic configuration access and real local-model application creation were verified, with retained account boundaries, conversation content, context and search. A thirty-minute idle policy was confirmed in the worker configuration; full-duration expiry remained unobserved. [Evidence and limits](case-studies/frontend-tools-and-context.md#owner-authorized-application-access-and-idle-retention).


## 2026-11-23 — Recover output-limited automatic summaries

A real long-context task exposed an immediate-abort summary boundary. Bounded regeneration from original source, completed-only chunk caching and realistic model tests qualified recovery; unsuccessful continuation and reasoning-control candidates remained unactivated. [Evidence and limits](case-studies/summary-output-limit-recovery.md).


## 2026-11-23 — Replace unreliable generated summaries with recoverable excerpts

A real recurrence superseded the earlier summary-recovery claim. Deterministic excerpts, private exact archives and distinct full-source/deployed/native-interface tests qualified a replacement without model churn or historical action replay. [Evidence and limits](case-studies/extractive-context-archives.md).


## 2026-11-24 — Add short-first planning with conditional community evidence

Added a fourth selectable strategy that favors short chapters and requires a clear forecast efficiency advantage for longer ones. Community page-balance and reroll references were checked against their assumptions, with a new-mode-only reserve estimate and existing equipment and later-phase policies retained. Forty-five focused cases plus an installed interface check passed. Activation preserved the selected strategy and restored normal running; natural gameplay under the new strategy remains unobserved.

See [the strategy study](CASE-STUDIES.md#add-a-conservative-short-first-strategy-without-replacing-existing-modes) and [qualification](VERIFICATION.md#short-first-strategy-and-conditional-guide-qualification).


## 2026-11-24 — Repair strategy saves through the real front door

A user recurrence exposed a duplicate mode allowlist omitted from the earlier strategy implementation. One relay value was added without weakening request boundaries. Six regression cases and real authenticated relay-backed interface save, reload and stale-write checks passed; the actual planner now uses the selected strategy. Earlier isolated tests are retained with an explicit end-to-end coverage limit.

See [the relay failure study](CASE-STUDIES.md#a-mode-is-not-saveable-until-the-front-door-relay-accepts-it) and [qualification](VERIFICATION.md#front-door-mode-save-regression-qualification).


## 2026-11-24 — Repair missing-identity and slow request admission

Independently verified provider linkage now handles omitted optional metadata without inventing it. Guarded complete-series admission and fair new-request turns restore progress;98tests and real transfers passed. See [the admission recovery record](REQUEST-ADMISSION-RECOVERY.md).


## 2026-11-24 — Add a daily local-time automation hold

Added a daily quiet window across horn, chapter, equipment, fuel and verification automation. Enabled intent remains separate from the clock hold, so manual Stop prevents later automatic resumption. Known external answers that expire during the hold use bounded fresh recovery afterward. Forty-nine cases and deployed current-time status checks passed; actual overnight entry and exit remain unobserved.

See [the quiet-time study](CASE-STUDIES.md#scheduled-quiet-time-must-preserve-intent-and-fence-every-action) and [qualification](VERIFICATION.md#quiet-window-authority-and-resumption-qualification).


## 2026-11-26 — Qualify a successor local video model

A smaller publisher checkpoint reused existing components and produced a fully decoded audiovisual clip. Separate owner approval resolved a stale optional-service admission assumption while retaining fail-closed collision checks. Saved-interface persistence, narrow-view usability, state preservation and owned resource release were verified. [Evidence and limits](case-studies/local-video-workflow-qualification.md#qualify-a-successor-through-the-existing-interface).


## 2026-11-26 — Full-weight video with a protected resident assistant

Qualified the larger video checkpoint while retaining the primary assistant. Phase-aware loading corrected an early budget-placement failure, and optional workloads were restored through existing ownership controls after decoded output and owned release were verified. [Evidence and limits](case-studies/local-video-workflow-qualification.md#full-weights-while-preserving-a-resident-assistant).


## 2026-11-26 — Preserve permanent model retirement across recovery

Retired an optional model across bootstrap, demand and native-owner start paths while retaining other warm workloads and histories. Real rejected starts and a shared-gateway restart verified that stop alone was not the final control. [Evidence and limits](case-studies/optional-model-gpu-queue.md#permanent-retirement-includes-bootstrap-and-demand-paths).


## 2026-11-26 — Reverse optional roles while preserving active work

Applied a revised role choice through independent lifecycle intent, preserving the primary and historical state. Waited for an unrelated render and released its cache only after approval and output verification, then qualified the restored model and the retired route. [Evidence and limits](case-studies/optional-model-gpu-queue.md#reversing-a-role-decision-without-restoring-old-state).


## 2026-11-30 — Compare assistants at the actual application budget

Matched deployed reply allowances before comparing local assistants, retained failed calibration, and tested generated artifacts beyond API success. Browser behavior and separate cold/cache controls produced a task-dependent recommendation rather than an automatic promotion. [Evidence and limits](case-studies/practical-model-qualification.md#match-real-output-budgets-before-comparing-assistants).


## 2026-11-30 — Qualify the actual recurring image workload

An archive replay exposed output truncation hidden by generic assistant tests. Exact caller limits, strict parsing and shared caption rules led to retaining the established route for this task. No live delivery replay or routing change was made. [Evidence and limits](case-studies/practical-model-qualification.md#replay-the-actual-recurring-job-before-recommending-a-replacement).


## 2026-11-30 — Test a dense candidate against the recurring image caller

Pinned publisher assets, preserved the active primary and replayed the actual structured-image workload. The bounded result did not establish a replacement; setup failure, recipe-dependent latency and sample limits remained explicit. [Evidence and limits](case-studies/practical-model-qualification.md#validate-a-benchmark-favored-dense-candidate-on-recurring-image-work).


## 2026-11-30 — Qualify a larger multimodal candidate with scoped restoration

Verified public assets and storage admission before an explicitly approved pause, tested the actual short-output image caller, and restored original services and forward delivery history. Cache accounting, failed preparation and sample limits remained visible. [Evidence and limits](case-studies/practical-model-qualification.md#test-a-larger-multimodal-moe-without-treating-preparation-as-a-result).


## 2026-11-30 — Stop a trial without inventing a quality verdict

Two supported loading strategies crossed a protected reserve before any application answer. The owner kept the primary-residency boundary; original optional services were restored and forward history preserved. No candidate accuracy result or promotion was claimed. [Evidence and limits](case-studies/practical-model-qualification.md#stop-a-vision-model-trial-at-the-protected-residency-boundary).


## 2026-12-01 — Scope container cleanup separately from image cleanup

An owner-requested cleanup removed stopped container instances only after a local compressed recovery archive passed source comparison. Exact running process identities, image inventory and volume inventory remained unchanged. Shared image size was not counted as reclaimed space. [Verification and recovery limits](case-studies/stopped-container-cleanup.md).


## 2026-12-01 — Reclaim local model storage with explicit recovery boundaries

The owner accepted re-downloading unused image-generation weights and requested an age-bounded image cleanup. The work preserved active services and application files, distinguished recorded usage from complete history, and measured net capacity with explicit recovery limits. [Evidence and limits](case-studies/stopped-container-cleanup.md#extend-the-cleanup-with-separate-owner-authority).


## 2026-12-01 — Apply an explicit numbered model selection

An immutable inventory bound the owner's choices to exact local download groups. The cleanup preserved every unselected model and shared blob, measured reclaimed capacity and recorded re-download recovery limits. Future unpromoted trials now require an explicit retention question. [Evidence and limits](case-studies/stopped-container-cleanup.md#apply-an-explicit-numbered-model-selection).


## 2026-12-01 — Test a fast recipe against the actual caller from local storage

Verified direct local downloads, tested the published GPU recipe and replayed the same short-output image workload against the established baseline. Faster median replies did not offset missed targets; original roles and forward delivery history were restored. [Evidence and limits](case-studies/practical-model-qualification.md#test-a-fast-recipe-without-trading-away-target-recall).


## 2026-12-01 — Close the unpromoted trial's retention decision

The owner approved deletion after restoration and result reporting. Both inventoried download copies were removed while preserving another archive and all evidence. The interpretation also distinguishes a speed preset's result from model-wide capability. [Evidence and limits](case-studies/practical-model-qualification.md#close-retention-without-overstating-the-model-verdict).


## 2026-12-01 — Close an owner-stopped reduced-refusal trial

Verified a narrow checkpoint edit, separated output-budget compatibility from partial image accuracy and latency, and honoured a permanent secondary-disable reversal throughout cleanup. The owner stopped further testing, then approved deletion of only the new download. [Evidence and explicit limits](case-studies/practical-model-qualification.md#separate-reduced-refusal-from-workload-qualification).


## 2026-12-01 — Keep the workflow gate authoritative for a larger candidate

A larger fidelity-oriented candidate completed the application fixture but regressed the installed-reader replay. The trial retained the established model, repaired its own monitoring/measurement defects without changing production guards, restored forward-only service state and completed owner-approved download disposal. [Evidence and explicit limits](case-studies/practical-model-qualification.md#test-a-larger-multimodal-candidate-without-changing-the-caller).


## 2026-12-01 — Close an owner-rejected distilled-checkpoint trial

A distinct checkpoint matched the reader replay but increased image latency; the owner stopped unfinished agent work and approved removing only the new download. Protocol corrections, partial denominators, unchanged incumbent processes and exact disposal are preserved. [Evidence and limits](case-studies/practical-model-qualification.md#stop-a-distinct-distilled-checkpoint-trial-without-changing-the-incumbent).


## 2026-12-02 — Compare looped and non-looped execution

A controlled two-pass adapter improved the non-looped reader replay to the incumbent score, with higher image latency. Matched agent tasks, independent artifact/browser checks, retained harness failures and verified forward-only recovery distinguish measured benefit from promotion. [Evidence and limits](case-studies/practical-model-qualification.md#compare-loop-passes-without-changing-the-live-model-selection).

Owner-approved disposal removed ten verified trial weight/pack files after recovery; metadata, runtime and evidence remain. Existing serving models were preserved.


## 2026-12-02 — Activate a monitored temporary primary

An owner-approved observation window followed the matched loop-adapter regression. Real assistant tools and protected cancellation passed; a measured dependency conflict was corrected through a reversible runtime unit. Natural activity was observed while final reliability and timed return remained pending. [Activation, failures and limits](case-studies/practical-model-qualification.md#activate-a-bounded-primary-trial-with-auditable-return).


## 2026-12-02 — Correct native primary resource attribution

Read-only owner and process identities restored the primary memory label after an engine change, preserving totals and live inference epochs. [Evidence and limits](case-studies/practical-model-qualification.md#attribute-native-workers-to-their-live-role).


## 2026-12-02 — Restore the retained primary and verify shared batching

A measured interactive latency regression ended the temporary trial early. The retained backend was restored with forward history preserved, and mixed text/image requests proved native concurrent execution. Owner-approved trial disposal retained all evidence. [Restoration, tests and limits](case-studies/practical-model-qualification.md#restore-a-batched-backend-after-an-interactive-latency-regression).


## 2026-12-02 — Delegate coding to a host-capable local worker

A messaging assistant gained an automatic coding handoff with independent host execution, backups, durable jobs and a truthful completion boundary. Actual edits and mixed-workload checks passed while the existing models and monitor retained their processes. [Design, evidence and remaining limits](case-studies/host-capable-coding-delegation.md).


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


## 2026-12-02 — Faster decoding, failed coexistence, verified recovery

[A local coding-model trial](case-studies/faster-local-decoding-and-coexistence-recovery.md) measured a fourfold short-generation gain without successful task superiority. A reload interrupted a protected serving workload; restoration, approved recovery of fifteen failed classifications, and approved disposal of trial weights were verified. No promotion or clean-availability pass was claimed.


## 2026-12-02 — Coding gains and a persistent image regression

A bounded comparison passed the same four repair checks about four times faster, then exposed why a better aggregate image score cannot by itself qualify a critical classifier replacement. Both raw inference and conductor paths were tested; actual reader replays included both repeat passes and preserved baseline failures. [Methods, results and limits](case-studies/warm-coding-speed-and-image-regression.md).


## 2026-12-02 — A model transition preserves concurrent requests

[Transition, evidence and limits](case-studies/concurrent-primary-context-transition.md). The owner selection does not erase prior quality regressions; supported context and real overlapping cancellation are separate requirements.


## 2026-12-02 — Actual-thread latency and bounded foreground priority

[A measured short-message repair](case-studies/short-message-context-and-foreground-priority.md) separates 113 seconds of observed messaging latency from a small model replay, preserves full task context, and verifies that queued memory work resumes after foreground inference.

Caller-side follow-up: the actual memory SDK retained an older served-model name. Its explicit mapping to the fixed primary now passes from both caller containers; the case preserves the failed compatibility probe and repair.


## 2026-12-02 — Remove phrase shortcuts and retain the real context

[General caching and a separate private web-chat profile](case-studies/general-cache-retention-and-private-web-chat.md) replace the rejected greeting workaround. Ordinary full-context turns, stored API sidecars, cross-activity cache reuse, multi-user isolation and hardened public-web access were measured separately from messaging transport.

## 2026-12-02 — Relevant research and recoverable failed questions

A real catalog question exposed gaps hidden by a successful easy lookup. The repair qualified a supported search route across unrelated topics, corrected the final-answer protocol and saved input before fallible work. Installed replay returned useful catalog links in about five seconds. [Evidence and limits](case-studies/web-search-relevance-and-failure-retention.md).

## 2026-12-02 — Preserve useful work when a tool batch exceeds its allowance

A real multi-turn lookup exposed a batch-handling gap after the general search repair. The wrapper now limits execution and returns explicit skipped-call receipts instead of failing the whole question. Twenty-four unique checks and actual retained-history/unrelated batched lookups qualify the correction.

## 2026-12-02 — Return the model while keeping the chat product

The owner ended an experimental primary after a natural multi-turn timeout. The retained model resumed with the separate chat product and forward histories preserved. Actual local lookup,concurrent image work and service attribution were verified;strict file-formatting limitations remained visible. [Evidence and limits](case-studies/retained-model-return-with-continuing-chat.md).

## 2026-12-02 — Complete answers and narrowly scoped visuals

A silent short-answer policy was removed. Automatic continuation and durable part receipts now distinguish a generated answer from delivered parts;public photos and fixed local graphs were added without host execution tools. [Retrospective](case-studies/complete-answer-and-visual-delivery.md).

## 2026-12-02 — Preserve media actions after source discovery

A fixed research-round cutoff stranded a requested visual despite functioning transport. Independent action availability and a clearer page-source contract repaired the actual retained-history photo workflow. Generated catalog completeness remains separately unqualified.


## 2026-12-02 — Chronology: required actions and source transformations

A no-tool draft bypassed working media capabilities and generated an unsorted catalog. Local requirements validation now checks executed actions; strict source-header projection feeds deterministic sorting, filtering and identity-preserving galleries. Fifty-nine distinct cases and the installed failed-history replay passed. Source quotations remain distinct from independent factual certification; new gallery delivery was not externally tested. See [the case study](case-studies/required-actions-and-source-table-transforms.md).


## 2026-12-03 — Local inference trial: speed and task reliability

A current native-runtime retest improved cold long-input latency while worsening warm and short coding response times. The exact classification caller exhausted its output allowance; larger-budget capability results stayed separate. Allocatable device memory, artifact acceptance and restored production state were verified independently. No promotion followed. [Evidence and limitations](case-studies/local-runtime-speed-versus-task-reliability.md).


## 2026-12-03 — Small GPU readers and field verification

An isolated detector/OCR-VLM qualification showed that evidence-preserving tight-field rereads can repair a blind fallback. The final small-only reader passed the diagnostic image and derived stress cases using a much smaller measured device footprint. Failed blank/dim cases, corrected annotations, separate memory counters and limited test provenance are retained; production routing stayed unchanged. [Results and limits](case-studies/small-gpu-readers-and-evidence-preserving-fallbacks.md).


## 2026-12-03 — One-way small-reader shadow observation

A bounded resident GPU observer now compares only the images classified by the established business path, with no notification authority or feedback into its decisions. Capture, native inference, duplicate/restart recovery and protected forward state were verified. Independent natural-image quality and the observation interval remain pending; no model promotion was performed. [Activation evidence and limits](case-studies/one-way-small-reader-shadow-observation.md).


## 2026-12-03 — Small-reader promotion with preserved delivery authority

After limited live shadow agreement, an owner-authorized image-reader promotion replaced trial expiry with persistent readiness-aware GPU inference. Queue cancellation, restart recovery and the actual deployed caller were verified while preserving the original business delivery path and forward state. Broader accuracy, endurance, actual reboot and a new natural post-cutover alert remained unproven at initial verification. [Promotion evidence and limits](case-studies/promoting-a-small-reader-without-moving-delivery-authority.md).


## 2026-12-03 — Cached speed and concurrent responsiveness

A local vision assistant passed four diagnostic image checks and replied quickly with cached context, but cold and mixed concurrent arrivals produced long delays. A file-only fixture also exposed a verification-tool mismatch, so artifact success was separated from full agent acceptance. The original model was restored and an obsolete residency approval gate was corrected after its protected dependency became independent. [Comparison, failed checks and limits](case-studies/cached-speed-does-not-prove-interactive-concurrency.md).


## 2026-12-03 — Large-model qualification and reader recovery

A current GPU assistant recipe ran successfully after separate owner-authorized memory-policy and dense-image reader repairs. Cached replies were fast, but cold latency and memory cost did not demonstrate an overall upgrade. Failed admission attempts, two recoverable-error restarts, one uncertain retry and incomplete native coding acceptance remained explicit. Original inference was restored and the repaired reader stayed stable through the final comparison. [Evidence, recovery and limits](case-studies/large-model-qualification-and-recoverable-reader-errors.md).


## 2026-12-03 — Whole-project qualification and precision diagnostics

A large local assistant completed GPU admission and concurrent chat, but whole-application, reservation and image checks exposed limits that small utility tests would miss. Conservative precision diagnostics, checker corrections and caller-readiness failures were retained separately from model quality. The established assistant was restored, with protected forward state preserved. [Results, test boundaries and remaining limits](case-studies/whole-project-qualification-and-precision-diagnostics.md).


## 2026-12-03 — Owner-approved trial retention closure

Verified unused model shards and a matching partial download were deleted after explicit owner choice, reclaiming about 68.5 GiB. Small evidence was retained; recovery requires public re-download. Actual missing-model preflight now fails before healthy services can be paused. [Cleanup boundaries and proof](case-studies/whole-project-qualification-and-precision-diagnostics.md).


## 2026-12-03 — Controlled framework-adapter qualification

A matched base and low-rank adapter passed adapter-application and image-input probes, but full-precision generation was too slow for interactive work. The owner cancelled the remaining coding comparison. Numerical adapter proof, honest partial results, checker corrections and positive rollback were retained; no coding-superiority or promotion claim followed. [Evidence and limits](case-studies/framework-adapter-controlled-qualification.md).


## 2026-12-03 — Owner-approved adapter trial cleanup

After cancellation and verified rollback, forty-four unused public base and adapter downloads were deleted after fresh identity and active-use checks, recovering about 52.4 GiB. Results and runtime were retained; recovery requires public re-download. Existing services and a separate retained model stayed unchanged. [Cleanup proof and boundaries](case-studies/framework-adapter-controlled-qualification.md).


## 2026-12-03 — Optimized assistant complete-project qualification

A retained multimodal assistant was tested through native whole-project coding, independent browser/API grading, actual images and mixed long/short requests. Verified baseline reuse and positive cancellation metrics separated evidence from completion claims. The established assistant was restored and protected forward state retained. [Outcomes and limits](case-studies/optimized-assistant-complete-project-qualification.md).


## 2026-12-03 — Completing the assistant promotion contract

A qualified candidate was selected after persistent ownership, cancellation, monitoring and memory controls were verified through a new live runtime epoch. Independent business state was preserved; warm and uncached latency were reported separately. [Evidence and limits](case-studies/local-assistant-promotion-contract.md).


## 2026-12-03 — Connecting a desktop local client to the selected primary

A stale model catalogue, retired route and native tool-format mismatch were resolved through a narrow local connection. Actual client text, tool, image and reasoning controls were checked while independent business processes stayed running. [Evidence and limits](case-studies/desktop-local-primary-connection.md).


## 2026-12-03 — Execute a reserved once-per-run extension

Closed a gap between retaining resources and actually using the requested end-phase extension. A fixed native confirmation now uses durable intent and the game once flag to prevent repeat spending through polling or restart. Twenty-three cases passed. Installed live terms and waiting behavior were verified while the run was still writing; the first natural purchase remains unobserved and has a local read-only outcome observer.

See [the reserve/action study](CASE-STUDIES.md#a-resource-reserve-needs-its-own-guarded-action) and [qualification](VERIFICATION.md#once-per-run-extension-qualification).


## 2026-12-04 — Hold the recipe fixed when comparing checkpoints

A derivative checkpoint was tested with the qualified engine unchanged, including real desktop tools and a successful return to the stock checkpoint. A socket-readiness race was corrected from measured evidence. [Retrospective](case-studies/checkpoint-replacement-with-preserved-recipe.md).


## 2026-12-04 — Keep dates and payment events distinct in a ledger

A transaction tracker surfaced a common design mistake. The newest statement and the earliest unpaid bill can have different dates. Tests started checking both alongside month-to-date spending. A repayment reduces what is owed, while the purchase affects spending. Charging both against the same spending view would count one purchase twice.

The retrospective also separated seeing a ready notification schedule from proving a notification arrived. Test delivery outcomes and browser observations are documented in [the verification record](VERIFICATION.md#2026-12-04--bookkeeping-interface-retrospective).


## 2026-12-04 — Preserve the difference between gross pay and cash received

A bookkeeping extension introduced a separate gross-pay entry backed by dated contribution rules. The receipt retained gross pay and the employee deduction. Existing income and savings calculations used the net amount. The earlier entry method remained available for an already settled deposit. [Verification](VERIFICATION.md#2026-12-04--dated-payroll-rule-boundaries).


## 2026-12-04 — Treat a published recipe as a hypothesis

A migration exercise exposed a capability-table mismatch, a retiring socket and a monitoring-initialization failure. Its retrospective distinguishes successful connectivity from uncompleted quality comparison. [Retrospective](case-studies/hardware-aware-model-recipe.md).


## 2026-12-04 — Remove a discovery cutoff that blocked legitimate analysis

A managed hook blocked focused reading independently of prompt instructions. The scoped repair lets analysis finish while preserving separate protections. [Evidence and limits](case-studies/discovery-guard-read-only-analysis.md).


## 2026-12-04 — Verify the process behind a harness upgrade

A preview-version migration required adapting custom controls, preserving local providers and correcting socket-triggered reactivation plus a changed authentication redirect. The real browser checks established the resulting UI. [Evidence and limits](case-studies/custom-harness-version-migration.md).


## 2026-12-04 — Separate model speed from a usable memory footprint

A bounded local installation paired native generation with independent coding checks, exposed a host-memory loading problem, and retained rollback. [Evidence and limits](case-studies/memory-limited-desktop-coding.md).


## 2026-12-04 — Background tests and live generation feedback

A coding workflow moved tests away from the interactive desktop, retained conversations and gained a qualified live speed display. [Evidence and limits](case-studies/background-tests-and-live-feedback.md).


## 2026-12-04 — Confirmed phone power controls

A private dashboard gained delayed shutdown and cancellation with durable intent, duplicate protection and truthful uncertain outcomes. [Evidence and limits](case-studies/phone-power-acknowledgement.md).


## 2026-12-04 — Separate reply speed from completed coding work

A quantized assistant and a local terminal harness were qualified through real file work, images, concurrency and preserved operating state. [Evidence and limits](case-studies/quantized-primary-terminal-qualification.md).


## 2026-12-05 — Wake signals and independent power observation

A private dashboard gained a fixed-target wake control with durable receipts and independent online checks. [Evidence and limits](case-studies/truthful-wake-observation.md).


## 2026-12-05 — Separate old power receipts from current activity

Aged power receipts no longer masquerade as ongoing work, while uncertain shutdowns retain cancellation. [Correction and evidence](case-studies/receipt-activity-expiry.md).


## 2026-12-05 — Phone pairing and execution lifetime

A phone companion now reaches the same private coding server; its existing SSH lifetime remains explicit. [Correction and evidence](case-studies/paired-owner-lifetime.md).


## 2026-12-05 — Independent background execution ownership

A supervised coding server now outlives terminal clients while preserving phone pairing and conversation history. [Correction and evidence](case-studies/persistent-owner-handover.md).

## 2026-12-06 — Raw card recognition under realistic lighting

Independent camera photos tested exact printing confirmation and refusal when evidence was missing. [Evidence and limits](RAW-PHOTO-DECISION-EVIDENCE.md#production-evidence-from-photographed-cards).

## 2026-12-06 — Learning from a second raw-card catalog

A separate Japanese card experiment measured how retrieval learned on scans transferred to real photos. Real reprints and graded examples exposed where ranking needed independent evidence. [Training findings](RAW-PHOTO-DECISION-EVIDENCE.md#training-on-a-second-card-catalog).

The follow-on trial compared a trained encoder with basic image matching before using geometric and text evidence for an exact decision. [Verification findings](RAW-PHOTO-DECISION-EVIDENCE.md#verifying-more-than-the-artwork).


## 2026-12-06 — Check the original attachment before requesting a retake

A clear holder label was available in the uploaded image even though the number on the card itself was obscured. Matching the label to separately verified artwork resolved that photo. A masked version still withheld. [Verification notes](RAW-PHOTO-DECISION-EVIDENCE.md#the-label-can-supply-separate-print-evidence).

## 2026-12-06 — Attach exact-print evidence to completed sales

An independently read promotional number resolved a close match to a different printing. Four real-photo checks paired exact artwork with grade-matched sale evidence, with a separate narrow-browser rendering check. [Case notes](RAW-PHOTO-DECISION-EVIDENCE.md#use-the-printed-collector-number-when-artwork-overlaps).

- Traced missing completed sales on clear grading labels to the association check. Verified short set-code agreement against the pictured card and replayed the earlier failures through the client.

- Simplified identification of graded photos by using the holder's set and collector number, then requesting completed sales for the grade read from that label.

- Replaced an irrelevant retake prompt with an explanation when a readable slab label fell outside pricing coverage.

### Measuring the experience of a long-context trial

A trial showed how quickly a resident model can start a short reply and how differently it behaves on a nearly full context. The evaluation measured both delays separately and ended without a rollout.

### Recovering local inference after a guard exit

A local model stopped after crossing a memory guard. Recovery verified the old execution had closed, checked the deployment boundaries, and demonstrated a correct reply through the application's original route.

### A successful scanner test did not prove the chat could use it

The scanner could recognize a card when invoked directly, but a real chat upload exposed a missing handoff and a tool that could not start from its own runtime. The repair linked recognition to the current message and checked both the tool invocation and the visible reply on the original photo. A follow-up without a photo tested that an earlier attachment could not silently supply the answer.

### Testing a photo feature across conversation boundaries

A photo feature accidentally answered ordinary chats in a shared workspace. Recovery verified that normal text replies resumed, then limited the feature to the intended conversation. Testing covered an image-only message where recognition belonged and an ordinary text message elsewhere, both through the application.

### Narrowing a model benchmark to the requested workload

A smaller export matched the two-request concurrency needed for a comparison. It reached a usable server after the full-capacity build progressed slowly. The comparison measured short replies, request overlap, synthetic vision and time to first output on a long input.

### Releasing a completed trial's storage

Verified the alternate runtime had stopped and checked shared file references before removing its model payload. The benchmark results remained available and the primary responded after cleanup.

### When a half-million-token follow-up feels fast

An isolated candidate returned the expected markers from a half-million-token prompt. It took about 44 seconds longer to start answering the identical cold prompt than the incumbent. On a longer follow-up that reused 98% of its prompt from cache, it started answering in about four seconds. The faster follow-up shows how much a reused prefix can change the experience. The incumbent remained selected.

### Giving the coding chat an image tool

Added a project-scoped tool that sends a prompt to a local image renderer and returns the generated file. Building the renderer was a one-time step. The first meaningful integration check used the chat tool to request an image and verified that the returned file was a valid image. The renderer released its allocation when the request finished. The primary assistant remained available throughout the rollout.

### Qualifying a faster image preset from the browser

Ran a publisher's eight-step image graph on a compatible side-by-side runtime. The exported adapter node skipped slices of a fused weight in the quantized checkpoint. The documented model-only loader attached all mapped parameters, and a new browser submission finished all eight steps and returned a valid image. An isolated restart preserved the workflow and output, while the original services kept their existing process identities. Checking the actual adapter-load log prevented treating an image from the partial first run as proof.


## 2026-12-09 — Add a shared seasonal progression panel

Added manual, companion-only and progression controls across changing event locations. Decisions use current eligibility and owned supplies, with explicit reasons and durable no-replay handling. Real integration caught request-metadata and content-policy gaps beyond the fixtures. Deployed saves, responsive layout, travel and free control changes passed; a complete natural return cycle remains pending independent observation.

See [the shared seasonal controller study](CASE-STUDIES.md#one-seasonal-controller-across-changing-locations) and [qualification boundaries](VERIFICATION.md#seasonal-control-and-evidence-boundaries).


## 2026-12-09 — Correct an empty-ammunition fallback

Replaced an unconditional combat-area fallback with ammunition-aware farming and recovery. The captured predecessor failed; fifty-six retained/new checks passed. Actual automatic departure and dashboard explanation were verified, while the natural replenishment return remains pending. Added a permanent project regression suite and an explicit prevention rule.


## 2026-12-09 — Preserve restart intent and stop failed-dialog loops

Separated browser availability from manual automation intent, verified no-view automatic recovery after a real service restart, and confirmed a natural hunt. A later seasonal golem workflow revealed a decorated-label mismatch and unbounded preflight retries. Typed destination checks and durable unchanged-state holds address those measured causes. Earlier stopped-on-full-restart policy is superseded; manual Stop and explicit Close retain authority.

See [the case study](CASE-STUDIES.md#preserve-intent-across-restarts-and-bound-failed-ui-checks) and [qualification](VERIFICATION.md#restart-intent-and-seasonal-dialog-qualification).


## 2026-12-09 — Separate programme identity from byte continuity

A recovery imported a mislabeled programme despite successful integrity checks. Scoped reversible containment and actual closed-file title/scene checks recovered a verified subset; complete-series recovery remains open. See [the evidence-boundary retrospective](PROGRAMME-IDENTITY-RECOVERY.md).


### Programme recovery follow-up

The requested file/player inventory was subsequently verified complete, including fresh source-to-installed checksums and settled caption defaults. Missing upstream episode links still hold the catalogue badge. See [the follow-up and retained limits](PROGRAMME-IDENTITY-RECOVERY.md#follow-up-complete-file-and-player-recovery-separate-metadata-limit).


## 2026-12-10 — Make usage and cost comparisons traceable

A usage dashboard replaced one blended estimate with three independent price comparisons. It also added recorded usage from a second device using aggregate counts. Comparing each rate against the same totals exposed the effect of reference pricing, while per-source coverage showed where measurements could be incomplete. Verification compared retained usage against the live dashboard and exercised period changes, recovery and narrow layouts.


### Track video and language workloads in their own units

A video workload could be active while the dashboard's language usage was zero. The dashboard gained a live job count and a separate history view for recorded completed jobs and processing time. The live display was checked against an active workload and the text pricing math was verified independently.


## 2026-12-10 — Scope automatic resource use to one event area

Narrowed an existing seasonal resource preference to the owner's chosen combat area, with off-before-departure ordering and retained reserve/manual/boss guards. Thirty-nine policy/runtime/browser checks and eight responsive UI checks passed. Activated the small source pair and saved the existing preference through the authenticated dashboard without changing the separate cannon choice.

See [the resource-scope study](CASE-STUDIES.md#restrict-a-seasonal-resource-to-its-chosen-location) and [qualification](VERIFICATION.md#location-scoped-resource-policy-qualification).


### Natural departure proof for the location-scoped resource rule

The next unforced hunt depleted ammunition, after which the resource was observed off before automatic departure and off in the gathering area. This supersedes the earlier natural-departure limit while retaining the unobserved reentry limit.


## 2026-12-10 — Add shared-map awareness to seasonal travel

Added a bounded current-map reader and one-or-two-mouse location priority within the existing seasonal controller. Fresh shared catch status, pre-dispatch map checks and a visible reason prevent following completed goals. Permanent tests and the live completion-suppression branch passed; a real active-map priority trip remains unobserved because the current map finished before activation.

See [the map-priority study](CASE-STUDIES.md#use-a-current-shared-goal-to-prioritize-event-locations) and [qualification](VERIFICATION.md#treasure-map-event-priority-qualification).


## 2026-12-11 — Isolate unknown upgrades without freezing event work

Preserved an uncertain companion-upgrade record while resuming unrelated event decisions through an independently journaled path. A separate free resource-off and dry-area exit protects recovery even if another resource becomes uncertain. Actual exit and resumed normal observations/decisions passed; upgrades remain held, with no replay of uncertain spending.

See [the independent continuation study](CASE-STUDIES.md#continue-independent-work-without-replaying-uncertain-spending) and [qualification](VERIFICATION.md#independent-dry-area-recovery-qualification).


## 2026-12-11 — Make seasonal raid readiness and resource choices visible

Added explicit raid inclusion, live fleet and ammunition status, and an owner-selected two-area consumable policy while keeping prior single-area semantics and manual intent. The deployed panel and restart recovery passed; full automatic battle progression remains a stated live-test limit.

See [the seasonal raid study](CASE-STUDIES.md#expose-a-seasonal-raid-without-inventing-game-controls) and [qualification](VERIFICATION.md#seasonal-raid-controls-and-consumable-scope).


## 2026-12-11 — Add explicit map opening and saved teammate invitations

Added separate purchase/open and invite controls with saved identifiers, per-person outcomes and recovery that avoids repeating uncertain spending or invitations. Actual identity and external-entrypoint checks corrected synthetic assumptions and missing relay validation. Deployed UI and safe live checks passed; material map actions remain fixture-qualified.

See [the explicit-action study](CASE-STUDIES.md#keep-purchase-and-invitations-as-separate-explicit-actions) and [qualification](VERIFICATION.md#explicit-map-controls-and-staged-effect-recovery).

## 2026-12-11 — Retain state when retiring an unused interface

An unused interface was stopped after a health probe mismatch was
diagnosed. Retaining the original deployment and data kept reactivation
available. Independent checks confirmed the listener closed and adjacent
services stayed healthy.

## 2026-12-11 — Verify shared authorization after maintenance

A targeted service restart reduced an elevated memory footprint. Checks
confirmed authorization still responded and active inference and alert
services retained their processes. The immediate improvement and the
unresolved cause were recorded separately.

## Independent event equipment

Added a location-scoped encounter equipment switch with distinct ordinary and exposed-boss loadouts, preserving unspecified slots and later manual adjustments. Exact inventory measurement resolved an ambiguous weapon variant with the owner. Durable phase records prevent repeated or uncertain equipment input. Installed and retained regression suites passed, and the actual dashboard proved the saved switch and absence of changes outside the target area. The unobserved production encounter transition remains explicitly separate from fixture evidence.

## Correct the scope of a near-completion threshold

Corrected a location-selection rule to activate only when one or two distinct goals remain across the entire collection, rather than within an individual area. Counting precedes regional filtering and deduplicates shared goals. The dashboard now states the whole count and threshold status. Installed tests and actual dashboard checks proved that a four-goal collection no longer triggers the override, while the independent scheduler continued running.

## Extend an ordinary event preset while preserving its exception

Expanded a separately controlled event equipment preset to additional event areas, preserving unspecified weapon and bait. The special exposed-boss preset remains limited to its original encounter. The existing journal schema and ambiguous-input safeguards were retained. Installed and retained tests passed; live dashboard and current-loadout checks passed, while the added-area transitions remain explicitly fixture-qualified.

## Reduce dashboard clutter without changing behavior

Moved repeated explanation and infrequently changed controls into labeled disclosures while keeping next action, encounter statistics and progress visible. Same-state desktop and phone layout checks showed a shorter panel, and a real deployed save proved hidden fields were retained. Static activation preserved the running automation and service processes.

## Add guarded messaging controls and repair boss resource priority

Added a dedicated private command channel with global map actions and reusable location groups that delegate existing controllers. Durable intents fence duplicate or uncertain actions and replies; private setup remains write-only. Natural owner messages confirmed the connected workflow. A formatting correction replaced dense status text and clipped explanations with spaced headings and labelled details, verified in the owner's chat.

Separately, a user correction expanded an interim single-encounter resource fix to all event bosses. The exception now precedes ordinary reserve and area rules while overall manual and safety guards remain. Tests and a natural encounter qualified the change; unobserved transitions and live chapter controls remain explicitly limited. The running hunt intent survived activation.

## Add explicit pending-map acceptance

Extended the private command channel with pending-invitation listing and explicit acceptance, including identifier selection when several invitations exist. Fresh identity and membership guards prevent replacement of an existing map; durable intents prevent uncertain joins from being repeated. Installed behavior tests passed, and a natural owner command was confirmed by both the reply record and independent membership inspection. The running hunt intent survived activation. Fixture-only branches and test-harness failures remain documented.

## Expand manual invitation acceptance to trusted-team automation

The owner authorized automatic acceptance from the saved teammate roster. Identity is verified from first-party captain data rather than a display name, and roster edits invalidate prepared joins under a shared lock. Existing-map and uncertain-action fences remain. Installed regressions and a natural background deferral passed while running automation state was preserved. A new eligible automatic join was not observed and is explicitly distinguished from the earlier manual-command qualification.

## Keep required production-area hunts useful

Replaced a production stock ceiling with recipe-normalized allocation while retaining the reserve used for travel decisions. The owner correction addressed hunts taken for a separate remaining objective after the reserve was already met. Installed regressions passed, and the actual limiting maker was enabled with a positive receipt and native/display confirmation. Future harvested output and later natural rebalancing were left as explicit limits. Running automation state and protected receipts survived activation.


### Finite worker lifecycle recovery

Replaced indefinite terminal worker retention with evidence-first exact retirement. Existing abandoned workers were archived and removed while service and data boundaries were verified. [Case and explicit limits](FINITE-WORKER-LIFECYCLE.md).

## Add automatic reward collection before the next team invitation

Added a separate completed-map reward actor ahead of the existing invitation watcher. It requires explicit completion, durable intent and positive claim confirmation; it never buys another map or opens the awarded chest. Live verification caught and repaired scan starvation under frequent browser activity. Final natural polling and active-map suppression passed, while the first eligible real claim remains explicitly unobserved. Running automation and private receipts survived activation.


### Repair scratch retirement

Retired abandoned filesystem scratch after reference and hardlink checks, preserved registered payloads through native relocation and added post-import alias cleanup. [Case and explicit limits](REPAIR-SCRATCH-RETIREMENT.md).


### Physical storage reclamation

Retired explicitly discarded experiments and validated redundant download sources, preserving installed library identity, pending work and rollback provenance. [Case and explicit limits](STORAGE-RECLAMATION.md).

## Add explicit next actions to confirmed completion notices

Introduced an owner-bound completion notice with open-map and team-invitation buttons. Confirmation receipts, durable delivery state and per-button effect records keep notifications and purchases distinct. Historical completions are excluded at activation. Candidate and installed regressions plus natural scanner checks passed; actual future delivery and phone interaction remain clearly scoped live limits.

## Manage the saved team through the existing private bot

Added owner-only roster commands backed by the dashboard's canonical team list, with revision guards, private preimages and no-repeat command handling. First-party names improve readability while numeric identities remain authoritative. Reproduced and fixed an owner-approved status regression. Final installed checks, preserved running state, shared roster readback and natural named replies were verified; real mutation effects remain explicitly scoped fixture evidence.

## Sequence controls and stop restoring a rejected helper

Moved each next map action beneath its confirmed result and added an explicit, guarded rarity upgrade. Existing invitation results now supply the next control without another invite interaction. Normal delivery was confirmed; an initial attempted upgrade was correctly fenced during manual control change, and a later explicit click was positively confirmed by the game and independent same-map rarity state. A separate owner request exposed a copied-extension loader that undid removal. Targeted native uninstall, startup exclusion and verified source quarantine survived two actual starts without losing retained automation. Both changes retain distinct evidence limits and reversible state.

## Finish invitations with scoped UI cleanup

Closed a stuck map panel at the owner's request and added a guarded invitation finalizer that dismisses only the matching panel. Cleanup and material invitation receipts remain separate, so a display failure cannot cause duplicate invitations. Installed checks and actual closed-camp state passed; the next natural invitation trigger remains an explicit live limit. Running automation and private state survived activation.

## Extend equipment preferences beyond initial setup

Added an owner-selected stock priority within the seasonal controller, keeping unrelated location rules unchanged. Positive stock wins over phase defaults; depletion and later acquisitions are checked without resetting other manually chosen gear. Final dispatch enforces the same hierarchy, with separate confirmation identity for each action. Installed tests and the actual normal-phase charm-only change passed; natural depletion and boss transitions remain fixture-qualified.


### Bounded monitoring over growing history

Replaced eager history enumeration with streaming readers after repeated monitor memory kills. Resource limits and media ownership remain intact. [Failure, correction and verification boundaries](MONITOR-HISTORY-MEMORY.md).

## Respect encounter-specific weapon preferences

Extended the ordinary seasonal setup with an explicitly chosen weapon while retaining the boss exception and charm priority. Already-handled phases can update the weapon without resetting other slots. Canonical names come from the game, and inventory ambiguity blocks input. Candidate and installed checks passed; live recognition of the already-equipped owned weapon was verified without a duplicate arm. Future natural encounter transitions remain an explicit verification limit.

## Route to a map's one remaining location

Added a second seasonal map trigger while preserving the existing whole-map threshold and resource guards. Unique-location proof is derived before area filtering and bound to fresh native travel validation. A real four-goal map qualified the positive route after activation; compact and expanded summaries expose why it was prioritized. Regression coverage includes unknown, shared and outside-area goals to prevent false concentration.

## Replace a misleading cleanup fixture with native evidence

Corrected recurring post-invitation window cleanup using the full map overlay's own close control. The previous test incorrectly modeled a different controller call as removing that window. Matching-target guards and no-replay invitation receipts remain separate from cleanup; final visibility prevents stale success. The actual existing map was closed without resending an invitation, and future new-invitation handling retains qualified fixture coverage.

## Refresh the game from the private command chat

Added one fixed owner command and help entry using existing authentication, pairing, cursor and no-replay journals. A shared bounded reload preserves hunt preferences and only touches the current signed-in game tab. Native live document change and retained state qualified the handler; command transport and uncertainty cases passed integration checks without sending an unsolicited test message.

### Complete the remote-refresh delivery check

The owner exercised the installed command, saw the reload and received the reply. A matching completed command and sent-delivery record corroborates that report; the earlier transport qualification limit is closed.

## December 2026 — Measure the work that finishes

Changing how a model generated text improved coding speed while keeping its learned weights. A small test also exposed a difference between correct content and exact formatting. The evaluation kept both scores so an answer that looked fine to a reader could still fail a parser.

## December 2026 — Proving simultaneous work

A capacity experiment raised the number of conversations a local model could serve at once. The test paired distinct answers with a live count of running requests. That combination ruled out a queue quietly processing the examples one at a time.

## A successful reply can still be late

An image request disappeared when it arrived behind a long document. A follow-up experiment used a shorter document and allowed more time for the image transfer. The answer arrived intact, but the image and an unrelated short request still finished almost together with the long read.

That changed the acceptance test. Measure when a new request first gets a turn, alongside whether it eventually completes. Include requests that arrive after work has started. Starting every client together can hide a scheduling problem.

## Let a late arrival take a turn

A model server could advance conversations already in progress while reading a long document. A question arriving a moment later had to wait until the reading finished. An experiment preserved the reader’s position and checked for waiting work between sections. The short answers arrived first, and the long answer still contained both requested details.

Two other responses failed strict answer checks, even when each was run alone. Keeping those failures in the report helped separate response quality from scheduling.

## Prove the switch from the client side

A faster scheduler still left a question open. Would each client understand the replies? The replacement engine spoke a different streaming protocol, so the handover included a translation layer and checks through the same interfaces people use.

Overlapping requests returned distinct results. A chart reading and a tool call also passed. The previous setup remained available for recovery. Those checks establish a working handover, while the earlier exact answer failures remain part of the record.

## When a single request was slower than a pair

An ordinary chat generated more slowly than a short benchmark. The clue was a counter showing that the engine accepted no draft tokens when a request ran alone. A sampling default had taken that request down a different path.

Holding the prompt fixed and changing that default restored the faster path. Checking a request that omitted the setting then verified what a client actually received. Reading long inputs still took time, and a separate evaluation would be needed to judge answer quality.

## Follow the role when the model changes

A dashboard made the main assistant look tiny after a model switch. It recognized the vision worker and missed the engine doing most of the work. Grouping processes by verified ownership kept the measurement useful across model changes.

Token accounting followed a different path. Tracing the existing counters through to the displayed totals showed that the work already counted. Adding a second collector would have counted it twice.

## Follow an explicit simultaneous-production preference

Replaced lowest-stock-only part production with all funded producers, keeping resource and authority guards. Actual native switches and final all-enabled state were verified alongside running hunt intent. Prior optimization lessons were marked superseded. Dependency and resource checks allowed an isolated application restart while leaving the required assistant serving path untouched; health probes and process identity were rechecked.

## What a rollback can prove

Repeated actions during a coding task prompted a return to a familiar runtime. The recovery checks covered overlapping replies, image interpretation and structured tool requests. They showed the earlier runtime could serve clients again. Explaining the original behavior would require replaying the task under controlled conditions.

## Undo changes without rewinding history

An experimental reader competed with an existing service. Recovery traced the experiment’s writes and reversed only those changes. Checks compared the restored output with what the user could see and confirmed that earlier delivery records survived. A successful check could establish the current state, but could not reconstruct messages missed during the conflict.

## Recover safely when preferred equipment runs out

Replaced merge-only inventory refresh with a validated snapshot for the affected equipment category. Added exact missing-item dialog cleanup and confirmed-rejection-only fallback recovery. Actual fallback equipment, fulfilled receipt, clear screen and running hunt automation were verified. Uncertain effects remain held. Separate serving health and process identity were checked without host service-manager, model or network changes.

## Measure the overlap

Increasing concurrency raised a practical question. Would an individual reply slow down even when the service was quiet? Short, tagged requests established a baseline. After the change, the test repeated that workload before adding more requests. The engine reported simultaneous activity and the client checked each answer. Solo performance stayed similar in that sample. Total throughput increased under load while each active stream slowed. Long conversations still needed separate capacity planning.

## Make unlimited upgrades explicit

Added a genuine unlimited preference across both upgrade paths and existing controls, preserving game eligibility and owned-resource guards. Removed the owner's saved finite ceiling through the supported settings interface and verified a natural planner tick, running hunt automation and unchanged other preferences. Backward-compatible finite limits remain available. No level gain was forced or claimed.

## Separate historical receipts from current equipment authority

Updated one boss-specific loadout and its explicit charm priority, retaining the normal seasonal setup. A versioned equipment context migrates settled old presets without discarding uncertainty. Historical names remain readable but cannot authorize new dispatch. Live inventory and the current normal setup were verified; the future boss transition remains integration-qualified until it occurs naturally.

## Check a conversation boundary without disrupting work

A longer conversation allowance required changing how much space the client reserves. Testing the decision function on both sides of the boundary showed exactly when summarization would start. The running service reported the new setting while an active session stayed available.

## Check the reply people actually see

A greeting exposed a gap between a display preference and the text an assistant produced. A short test compared visible replies with separate reasoning enabled and disabled. The first wording change still produced a long greeting. A more direct instruction passed the follow-up checks. The sample was small, so future replies can still vary.

## Give delegated work a different reasoning setting

An assistant can keep routine replies brief while assigning more reasoning effort to delegated work. A small test followed a task from the main conversation to each worker and checked which settings took effect. That distinction matters because a valid configuration alone cannot prove a worker used it.

## Recover useful work while preserving uncertainty

Added a narrowly guarded exit around an uncertain resource-off request, keeping that original request unreplayed and allowing disjoint work to continue. The live exit succeeded, but the resource flag remained on and was reported honestly. A separately requested intermediate equipment tier was added at both planning and final dispatch; live inventory and a fulfilled single-slot effect confirmed it in use. Both changes preserved existing settings and the separate boss preset.

## Recover invitations without repeating uncertain actions

Added explicit dispatch-boundary tracking, bounded retries only for positively unsent attempts, and read-only reconciliation from current membership. An approved native retry joined the intended team; a subsequent natural watcher check resolved the stale record without another join. Retained history distinguishes present membership from an unproven earlier request outcome.

## Restore progress after a missed travel confirmation

A missing response check and a conservative stop left a game assistant in a depleted area. A narrowly approved free travel retry now requires a fresh game view and persists its limit across restarts.

## Keep location selection consistent during recovery

Shared destination rules removed an unconditional supply detour. Tests now cover missing and restored map information, late stock changes and destination checks before recovery.

## Reliable invitation feedback

Separated read failures from uncertain sends and kept duplicate protection in place.

## Check consumable use on arrival

A destination check restored automatic resource control after a missed acknowledgement while retaining duplicate protection.

### Testing a memory by asking it later

A fresh report looked like proof that an assistant remembered its work. The writer and reader had resolved different locations. The useful test was to start a separate conversation and ask for a saved decision without supplying the answer. It returned the original reference.

The notebook keeps sources beside excerpts and preserves the history of corrections. A small maintenance pass handles selected material. A successful lookup establishes that recall is possible. Whether an assistant remembers to look remains a separate question.

### Keeping progress when a checklist moves

A familiar checklist gained a library of related lists. The browser that held the original entries treated the new page as a separate place. A preview let the reader see how many items would carry over before confirming. Keeping the higher count for each item made importing the same progress again harmless.

### Sharing items across lists

A transfer feature made it easier to move a checklist, but the copies could still drift apart. The next iteration treated each item as part of a single collection. A short list could show a requirement as complete while a longer list still showed the missing quantity. Opening an older checklist also had to respect a deliberate reduction made elsewhere.

### Recognizing the right item and the right state

An empty checklist could mean that someone owned nothing or that the preview could no longer find its saved progress. A better check was to open a separate copy and compare it with a known populated collection. The same attention to ambiguity improved the list itself. A picture identified each item, and an amber dash distinguished a partial set from a green check for completion.

### Showing the age of a price

A collection could stay in sync while the cost to complete it quietly went out of date. The display now separates when a market observed a price from when the application checked for changes. A reader can see how old an estimate is even if the most recent check succeeded.

### Giving new arrivals a fair turn

A slow queue taught me to measure the time between an item finishing and someone being able to use it. [The queue experiment](CASE-STUDIES.md#the-delay-after-completion) explored how to shorten that gap without abandoning older work.

### When a list disappears

A changing recommendation can affect what someone still needs without changing what they already own. A checklist once relied on the current recommendations to decide which saved quantities were valid. Keeping earlier item identities and quantities valid meant a list could now disappear and return with the reader’s progress intact.

### Retiring a service without losing its work

A seemingly idle model still powered memory search. Another application shared its lifetime with a preview. Checking those relationships before shutdown made it possible to keep the dependency and preserve the workspace.

Stopping a worker and preventing its return at boot required separate checks. A saved request also needed a replay warning so that a future restart would not silently repeat old work.

### The hidden cost of a short history

A browser monitor kept only a few recent events, yet the automation library retained objects for unrelated requests. Reloading the page left those objects in place. The first alternative reduced memory in the controller while increasing it in the renderer.

Measuring both processes revealed the tradeoff. A smaller diagnostic buffer preserved full responses for the application and reduced memory use in repeated synthetic tests. The active session stayed untouched. Measuring the benefit in everyday use had to wait for a normal restart.

### Testing a move without moving an account

A browser workload looked portable until the new environment assigned an old numeric identity to a different user. Testing both an accepted and a rejected connection exposed the mismatch before any real account was involved.

Blocking outbound traffic also revealed a gap in the test setup. One browser tab used simulated pages while a second tried to navigate outside the lab. Applying the simulation to every tab kept the test honest. A separate viewer could reconnect, while the original session remained in place. Real account continuity and recovery after a host restart still need independent proof.

### Testing whether a stop stays stopped

A useful recovery test began with the operator turning automation off. After the test process restarted, the browser remembered the choice and left a ready action alone.

A simulated delivery raised a related question. What if a reply arrives but fails to confirm the intended recipient? Repeating the report check left the outcome uncertain and avoided a duplicate send. Both experiments used synthetic data. Live account continuity still needs separate evidence.

### A handover has to preserve decisions

Moving a browser session involved more than keeping a user signed in. The application also had to remember which commands it had already handled and which reports it had already delivered. A rehearsal found that a backup could be readable to the administrator while remaining inaccessible to the worker that needed it.

After the old worker stopped, the transferred files matched, the viewer reconnected and command polling resumed. The previous copy was kept out of the launch path. A later scheduled report still needed its own receipt before anyone could call that part verified.

### Checking a move against the original evidence

A monitoring move raised a deceptively simple question. How could we tell whether a missing reading was new? We recorded which sources answered before the move and repeated a query for the same moment afterward. The readings matched. The silent source had already been silent.

An early transfer also failed because a helper was unavailable in the execution environment. Restoring the earlier service gave us time to correct the transfer. The exercise showed why a recovery plan and a precise comparison belong together.

### A reversible shutdown

Two idle tools held work worth keeping. We checked for active jobs before closing the interface and checked again before stopping its controller. We also found an unrelated listener using the same port number on another address. Checking ownership let us stop only the intended processes and verify that the saved work remained intact.

### Why a valid choice failed to save

A manual switch kept failing because the form also sent an unchanged setting. The interface and application agreed that zero meant unlimited. A check between them still required a positive number. Aligning that single rule let the choice through while preserving the checks against invalid values and stale updates.

#### Comparing models without disturbing live work

A heavily compressed model still needed substantial temporary memory while loading. Reading weight files sequentially reduced the size of the staging buffers. Comparing untouched regions byte by byte helped separate deliberate edits from accidental changes.

Replaying the reference answers through the scoring pipeline checked whether the comparison would be fair. Only a separate run with the candidate could establish its performance.

The storage review also exposed a difference between a folder's size and the space its removal would free. Counting shared files and checking dormant recovery paths helped identify which downloads could be retired, and which previous versions would need downloading again.

#### The tie that hid a regression

A compressed candidate tied the incumbent on complete programming tasks. Looking at individual examples changed the decision. One solution handled interval boundaries better but another crashed when a cancellation was followed by a revision. Keeping the original test alongside a separate per-example check showed exactly where the risk moved.

Both systems answered the sensitive prompts in this small comparison. One still left part of a translation in the wrong language. Measuring response quality separately from willingness to answer helped explain why the slower candidate was set aside.

#### Faster generation and the same mistake

Drafting shortened a repeated workload while preserving the answers exactly. It accelerated an incorrect accounting routine just as readily as a correct one. A broader test separated choosing a tool, reading its result and calculating the right amount. Success on the first task said little about success on the others.

The comparison also caught a scoring issue. A shared text prefix put a data extraction exercise into the programming category. Testing the category boundaries with both correct and deliberately incorrect answers let us verify the fix before comparing the systems.

#### When a model loads but cannot answer

I made part of a large model reclaimable by backing selected weights with local files. The accelerator read the samples correctly and the server listed the model. The first question still failed before it produced a word.

The prompt processor lacked support for a weight format present throughout the model. I restored the previous service and checked that it could answer. I now test the range of formats a checkpoint actually uses against the code that will process the prompt.

I checked the rebuilt prompt processor against every expert projection, then checked the executable itself for the new accelerator code. Both checks passed. The remaining proof is a successful answer to the question that exposed the problem.

The question that once failed finally got an answer. During longer use, weight pages kept moving in and out of memory. The candidate took longer on every matched request. It passed more whole programming tasks, yet both systems passed the same number of individual checks. The difference was where the mistakes landed. I kept the existing service and verified it could answer again.

The weights fit until the server needed room to answer. I also tried keeping a lookup table on disk. Every sampled row matched, but startup ran out of safe working space before the engine could confirm the change. Neither experiment produced a reply. The next useful measurement is how much memory the loader needs while it converts each part.

### Checking what travels with a change

A file review can miss information that travels with a change. I learned to check the author and committer fields as well as the text. Moving that check ahead of publication lets me catch mistakes while they are still local.

### Untangling two memory decisions

An old setting coupled the amount of working memory a task could use with permission to page data to disk. We separated those decisions so the assistant could draw on available memory while keeping the original restriction on paging. A rehearsal showed that the two choices could coexist.

### When a retry is safe

A failed start once looked like a rejected request. We traced when work could actually begin and limited recovery to the interval before that point. Each fresh attempt has to meet the same safety checks. After work can begin, the system leaves the decision to repeat it with the user.

### Seeing a long task through

A long series of visual checks could stop a task even though each screenshot was valid. An earlier improvement covered a single project. Moving that behavior into the shared client made it available across projects. The conversation keeps the original images while the assistant works with recent visuals and descriptions of earlier ones.

### When a single picture was enough to fail

A long visual task continued past its earlier stopping point and then failed on the next image. Trying just that picture format exposed the cause. The reader could handle the same colors in a different encoding. Preparing a compatible copy in memory let the original stay exactly as it was.

### Looking inside the picture

A fix for a single picture format left other valid pictures behind. We changed the reader to inspect the image content even when the label was misleading. It can prepare a compatible copy while keeping the original intact. A damaged file no longer hides the rest of the pictures beside it.

### Keeping the deck someone finished

A stale ranking page stopped the library from looking for newer tournament lists. I separated the two checks so the library could show the date of the last trusted ranking and continue looking for new lists. Once a collector finishes a deck, the library keeps that exact list and links it to a newer version.

### Waiting for the right reason

A long conversation sometimes seemed to stop just after a successful command. The assistant was still reading the input for its next answer when the client gave up and tried again. We taught the client to look for evidence that this particular request was moving forward before extending the wait.

## Retiring a default without losing history

A fallback change exposed the difference between recognizing a previous choice and offering it again. Keeping those decisions separate let a running workflow adopt a new preference without replaying past actions.

## Giving an idle workflow a path to recovery

A stalled task exposed two different reasons for missing confirmation. A cancelled click can safely prompt a fresh check. A request with an unknown result needs reconciliation before another attempt. The distinction restored progress while preserving duplicate protection.

### When retrying wastes work

The client kept giving up while a long input was still being read. An earlier fix looked for progress, but a busy queue made it hard to tell which task was advancing. We simplified the decision by letting the component doing the work reach its own deadline first. This removed the need for the client to guess which task it was watching.

### When saved settings and live behavior disagree

A phone showed a computer as offline while its owner had left access enabled. Looking at the running process explained why the connection was unavailable. The evidence could not explain what had changed it. We limited recovery to that specific mismatch and checked for changes in consent before acting.

### A quieter handover between desktop assistants

An assistant that watches a screen and listens to speech has an unusual testing problem. A normal trial can interrupt the person using the computer. We kept the new assistant asleep and separated the connection test from the question of whether it could interpret an image. The previous application stayed recoverable throughout the switch.

### A phone conversation that can finish a task

A greeting was a poor test of a new chat interface. It proved that the assistant could reply but said nothing about whether it could do the same work as the desktop client. We switched to the existing coding workflow and tested a file edit, then asked the assistant to read a short value from an attachment.

### When sign-in is only the first step

Copying a familiar interface looked straightforward. The harder requirement was deciding who could read material while it was being processed. A separate name and a fresh sign-in page could not answer that question. We kept sensitive functions unavailable and made the limitation visible before anyone could submit content.

### A sign-in screen needs somewhere to go

The first version verified the person and stopped. The privacy question was real, but the result left the user staring at a close button. After the owner decided who could administer the environment, the next version opened a separate conversation space. We kept the distinction between sharing a machine and sharing a conversation explicit.

### Following the work between screens

An attachment could leave someone staring at a quiet page for minutes. Showing which tool was active helped answer a simple question. Was the work still moving? A speed estimate gave immediate feedback, while completed counts gave a firmer basis for comparison later. A second screen needed to continue the same conversation without asking the person to copy their request.

### A correction while work continues

A person who forgot an attachment once had to choose between waiting and stopping the task. We kept the file picker available and showed when a follow up was still waiting to be read. We also gave each conversation its own effort choice. A change takes effect at the next step, so the controls explain when a correction can be used.

### A spreadsheet is not just a filename

A reader kept trying to open a workbook with the wrong tool. The useful diagnosis came from looking at the file format and recognising when an unlocked copy was necessary. We also tested the other end of the task. A short request for a report had to produce an editable document, a legible table and a clear recommendation.

### The handoff should feel ordinary

A helper produced a useful file and then told its reader the filename. That left the person looking for a way to open it. We changed the handoff so a finished document comes with a link that asks the reader to sign in. We also gave the writer a visible choice of assistant while keeping the familiar default.

### Who answers next?

During a long reply, a reader could still adjust reasoning but could no longer choose who would answer next. We made both choices visible and explained when a change would take effect. Steering stayed with the assistant already working. A separate cancel action let the reader withdraw the change without interrupting the answer.

### Check the recipient before moving the file

An older page kept showing a familiar assistant name even after the conversation moved on. The message was declined, but only after the attachment had travelled. The repair checked the recipient early and kept the draft ready for a deliberate choice if the conversation changed.

### Reading the documents inside a folder

A successful upload once produced an inventory when the reader needed the actual contents. We kept the path of each document alongside the text and gave every member a separate working name. Two reports with matching filenames could then be distinguished by folder, and a damaged document could be named without dropping its neighbours.

### A delivery is more than a list of links

Readers wanted to save a complete packet in one step. The browser could already retrieve each approved document, so it gained a way to collect the documents from a single reply. Earlier responses benefited too. When names collided, each file kept its own place in the packet.

### When scrolling hid a working download

The download passed its first test, yet a reader could no longer find it after the conversation continued. A visible action beside the message box kept the latest set within reach. A short list also let the reader save individual files.

### The right file behind the button

A download button worked perfectly and delivered the wrong revision. An earlier set still looked complete when evidence for a newer set went missing. We changed the reader to check which set the person selected and stop when it could no longer verify the choice. Separate projects in the same reply also gained separate downloads.

### Letting the reader clear the desk

Keeping the latest documents close to the writing area solved a discovery problem. It also left a prominent reminder in the way long after the reader had finished. We added a small close control to each group. A compact link brings the shortcuts back, while the original files remain in the conversation.

### Seeing who did the work

An assistant said it could divide a task between a writer and a reviewer. A direct test worked, yet a new chat opened with delegation turned off. We fixed the starting choice in the composer and tried an ordinary request. Watching the writer finish and the reviewer pick up the same file gave us evidence that the handoff happened.

### When a successful demo hid a missing handoff

A team of assistants looked convincing in a demonstration. A later request stalled before a writer ever picked it up. We changed the workflow to look for evidence that the writer had saved a file and the reviewers had opened it. That made a missed handoff visible to the person who asked for the work.

### How the phone reads a pairing address

A pairing address looked like something a browser could open. The mobile app read it only through its own scanner. That detail changed the design. We gave the person holding the phone a code to scan on another screen and a manual path for the times they had only the phone.

### When a finished job still needs work

The job list said a run had finished. The reviewers had asked for changes. A rule meant to prevent loops had also stopped useful progress. We made the next decision depend on the unresolved finding. A new problem deserved another attempt. The same problem coming back after a revision deserved a pause and an explanation.

### A reply can still mean try again

We retired a collaboration experiment after too many requests needed manual attention. The useful part was a question that fit the existing coding workflow. What would convince a reviewer that a proposed fix was wrong? Separating correctness from regression testing made it easier to give the author a concrete example and to explain when another attempt would simply repeat a mistake.

### Looking past a running process

A program seemed responsive until I checked the window a user would see. An error dialog had taken the place of the opening screen. I added a check for the intended window under an ordinary account.

### Retiring a library tool

A reader can have a large collection in view while owning only a small catalogue. When we retired a library tool, the first question was which records it actually owned. That distinction let us preserve the collection in place and keep a separate recovery copy of the catalogue.

### When a running computer appears to be off

A new virtual desktop was already displaying a setup screen while its management page reported that the guest was down. The page relied on a helper inside the operating system to populate a list of addresses. That helper was unavailable during installation. We checked the actual display before deciding whether to intervene.

### Retiring a completed experiment

A long finished experiment still started automatically. A quiet application alone would have been a poor reason to discard its data. The owner confirmed the retirement and chose to keep no backup. We first checked that the storage belonged exclusively to that experiment.

### The desktop behind the welcome screen

A welcome screen can be a misleading finish line. In a new desktop experiment we watched the focus move while an input window was opening. Checking the target again prevented us from relying on keystrokes that had gone to the wrong window.

### Giving a voice interface a keyboard

A remote desktop had no microphone. Its assistant had a text panel, but that panel only displayed messages. A small input field could reuse the same request handling as speech. The new control keeps a draft when the connection is missing and gives a clear indication when the assistant is asleep.

### A precise question before an action

A desktop assistant could describe an action before it had actually run. Remote use made that gap particularly confusing. The new conversation flow separates the proposed steps from the result. A person sees what would happen and can accept or reject that specific proposal. A casual yes in the conversation cannot authorize a change.

### When a form rejects its own submission

A setup page loaded correctly and refused the person who opened it. The browser had been asked to hide where requests came from, even on a submission back to the same page. The receiving side needed that information to check the request. We changed what the page shared with itself and kept the check.

### Keeping meaningful questions visible

Repeated requests for permission to navigate can make the important requests harder to recognize. The assistant can now take common browsing steps on its own and still pause when an action may send something, spend money or remove data. Uncertain actions remain a question for the person in control.

### When a question gives no context

A desktop assistant offered a person a choice between approving and rejecting a click. It showed the point on the screen and left out what the choice meant. The missing detail was a request for permission to use personal data. The experience led us to replace that interaction with a simpler way to work directly from the keyboard.

### Keeping a familiar name visible

A replacement desktop app had a new name, but the computer still appeared under the old one. A shortcut that mentioned only the new name left people guessing what to select. We put the name they would see next beside the action they needed to take. The final choice stayed in the familiar console menu.

## Keeping a seasonal switch consistent

A new event reward was visible before its corresponding product appeared in the shop. This made it important to check availability separately from the active selection and keep the previous product out of the purchase path.

### Watching a game agent make choices

An animated screen made a poor test of decision making. A scene could move while the player did nothing. An existing game viewer already showed a history of choices. Adapting that history to the new player made it possible to compare a choice with the next visible change in the game.

### Who found the route?

A player that picked destinations still relied on software to plan the walk. A follow-up experiment gave the player nearby terrain, game text and access to a reference collection. It had to select its reading, write a guide and choose the buttons itself. The display separated the guide from the record of what actually happened.

### Remembering a wrong turn

A player kept visiting a character for a reward. The objective sounded plausible, but an earlier summary had changed the source of the reward. The player needed to keep its guesses separate from what it had read. It also needed a record of which doors it had actually taken.

### Taking away the answer key

A player that could pick a destination still had a hidden advantage. Someone else had marked the doors. In the next experiment the player started with a screen and a controller. It predicted what would happen when it tried an action and compared the result with the prediction. Sometimes the only thing that changed was an animation. Learning to distinguish motion from progress became part of the exercise.

### When the player vanished overnight

An experiment left running overnight looked dead in the morning. The browser showed a connection error. The last recorded move, game snapshot and learning history were still there. The computer had restarted and the player had never been told to start again. The repair distinguished an interrupted game from one the player had deliberately paused.

### Can the player see what changed?

A score can go up while the play area stays black. We tried a tiny game where pressing a key or tapping a surface moves a light. We captured the board before the action, after it and after restarting. Looking just at the board kept the changing score from fooling the test.

### A finished game needs more than a count

Our editing guide let a developer use a fixed number of attempts to improve a game. The same choice appeared in the helper that saves progress. Changing only the guide could leave the player with an unfinished feature when work resumed. We aligned both defaults with the goal of delivering a playable result.

### A notebook for a new player

What if a player could study a guide before touching the controls? We kept the notes separate from the player and let it choose what to look up. A picture from the guide can help the player recognize a landmark. Only the current screen can tell it whether it has arrived.

### Decide what the motion should explain

A changing total and a drawer opening over a page serve different purposes. The total needs a stable place for every digit. The drawer needs to show what moved while keeping the controls reachable. We wrote guidance that starts with the action a person needs to follow and checks whether the product already has a suitable component.

### What would make you take another turn?

Imagine a diver deciding whether to surface with a small haul or stay down for more. The next dive could be a personal challenge or a chance to try a different route. We built a creative guide that asks what would change the decision, how a player might exploit the rules and which idea is worth trying first. A chosen design stays in place when work resumes.

### Give the visitor a reason to look

A page for booking a pottery class can begin with the clay or with the date of the next available seat. We added two guides that help a designer try those alternatives and explain which one better supports the visitor. Existing tools keep their familiar layout when the task is a small fix.

### When a note became another task

A game assistant recorded the result of a failed play check. The tester treated that note as a new build, wrote a new report and gave the assistant another result to record. We took the progress note out of the comparison. The failure stayed visible until someone changed the work.

The same distinction helped with a second dashboard. A missing observation gets a visible gap. A fresh rate needs a pair of readings. We kept the familiar controls available so people could try the new view without losing their usual route.

### A reading list was easy to mistake for a lesson

A game project still ran its browser tests after a handoff. The summary mentioned the right guides. Neither observation showed whether the next assistant could read their instructions. We changed how the project supplies reference material so that a continuing task keeps its guides and a new task can draw on different ones.

### A game brief implies a design brief

A request for a playable simulator described what the player should do. The assistant received instructions for testing the controls, yet missed the guidance about making those controls readable. We changed the selection rules to recognise visual work even when the player never names a design discipline. A focused repair to the rules of play can still stay focused.

### A fast demonstration can look like learning

A scripted player reached its goal before the observer could follow the action. It knew the route and could advance the game much faster than someone holding a controller. The first design showed only an occasional still frame. An independent display loop made it possible to watch play without forcing an experiment to run at viewing speed.

The useful test came later. A learner, its starting version and a simple rule set faced the same saved position. Only the learner reached the goal on that trial. The experiment recorded who chose each move so an intervention could never pass for a clean victory.

### What counts as progress

A successful early exercise revealed a missing piece. An episode stopped the moment it won, with no way for its successor to inherit the actual game. The next design passed along a verified save at each milestone. A demonstration and an independent attempt now travel separate paths. Each can advance only from its own earlier success.

### Why the last move can be misleading

A game could end in victory because help arrived much earlier. Looking only at the final battle sent the teaching effort to the wrong place. We went back through the decisions to find where help first became necessary. That point now guides which clean examples receive extra attention. The next attempt still has to pass the same test.

### When a request leaves out the engine

Someone asking for a playable game should be able to describe what they want to play. The earlier approach expected a technical name before it would bring in specialist guidance. The revised approach keeps an explicit choice and makes a sensible default when the brief leaves it open. It also carries the chosen guides into the next turn after a long conversation has been summarized.

### When a fair test can end early

Two games kept going long after the group had lost its chance to pass. The fix was to ask whether winning every unfinished game could still change the outcome. When the answer is yes, play continues. When it is no, the remaining games can stop and the learner can study the mistakes. The next attempt faces the same test.

### Faster practice and better play

A larger batch can process more examples each second while giving the learner fewer opportunities to correct itself. We kept the example order fixed and measured both speed and mistakes on unfamiliar examples. We also let the existing run finish with its original settings so its result would remain meaningful.

### Winning battles while walking in circles

A learner looked busy because it kept winning fights. The destination stayed out of reach. We gave navigation its own measure of progress and let the learner spend extra time on deliberate practice. When a group could no longer pass, the coach kept the evidence and started another lesson from separate saves.

### A faster decision is different from a bigger lesson

A group of players kept waiting for decisions even though they could think in parallel. We gathered compatible requests together and sent a small description of legal moves instead of moving every score back and forth. The learner posed a different question. A bigger lesson changed how often it could correct itself. We kept that experiment separate.

### When an unfinished answer looks like a refusal

A reader wanted to know if switching assistants would prevent refusals. In a controlled comparison, some answers stopped halfway through useful work. Counting every incomplete answer as a refusal would have rewarded the assistant that wrote the shorter reply. Reading the answers alongside the reason each one stopped changed the verdict. Neither assistant clearly declined the sample tasks.

### The name stayed the same

A familiar assistant can greet someone after a switch even when the old engine is still answering. We kept the familiar name and checked a different detail behind the scenes. The running process had to point to the exact file we had tested. We also kept the earlier version with the information needed to bring it back.

### When a headline loses its context

A research brief made a speed improvement sound useful for everyday conversation. The biggest gain actually came from generating structured data under specific conditions. We kept the original reference beside the finding and gave a suggested comparison its own line. Readers could then decide whether the result applied to their work.

### Measuring the right part of learning

A faster player could make more decisions while leaving the learning process unchanged. Timing the stages of learning revealed that preparing examples and saving progress accounted for little of the wait. Grouping repeated calculations helped more. The experiment kept the order of lessons and the number of updates fixed so that an apparent gain could not come from skipping practice.

### A little boat beneath the lanterns

A painted valley became the setting for a small river game. We wanted the artwork to survive the journey from a conversation into a playable scene. We gave the workshop a way to match each finished picture to its request and kept its animation and map tools usable offline.

### Give a browser a clear end to its job

A reader can often find the useful part of an article in the first response. Some pages need to run scripts before their text appears. We taught the reader to make that distinction and to close the browser as soon as the work ends. This keeps a short research task from leaving a browser running for the rest of the day.

### Why the learner kept turning back

A teacher could walk most of the way to a destination, handle an interruption and carry on. The lesson collector kept the final success but discarded the earlier approach. A learner arriving at the start of that route saw only examples of leaving. Looking at where the learner first went wrong helped explain why repeated practice had made so little difference.

### Knowing when to leave the player alone

A player kept walking between two rooms. Another kept visiting the same patch of grass. They looked equally stuck until we replayed their decisions. The second player had been getting stronger and was about to win.

The lesson was to look at what changed while the player was repeating itself. A real increase in level earns a short window to return to the objective. Merely changing direction or switching goals buys no extra time. That distinction now matters in practice as well as in the exam.

### Keeping the useful starting point

A player had already crossed a difficult stretch of a game. It could learn more by trying different moves from the next room than by proving it could get back there. We separated the saved position from the choices made after loading it. That made it possible to repeat a useful lesson without repeating its entire lead up.

### When a win is hard to repeat

A player beat a difficult opponent and the training set gained dozens of useful decisions. Its successor answered every short control question correctly. Then it stalled on the very route the previous player had won. Tracing the two journeys back to their first different move showed how much a short quiz can miss.

### The familiar floor with a different exit

A player found the way out of a cave several times. Each time, the learning system quietly discarded the useful move. It recognised the floor and assumed that returning there meant going backwards. We followed the player through the next door. That short stretch of the journey distinguished a real shortcut from a loop.

### Two answers to a simple question

A training dashboard needed to answer both “Which computer did I choose?” and “Which one is playing now?” The answers can differ while a game finishes. Showing both let the player request a change without losing a round or guessing whether the change had taken effect.

### Which address belongs to the device?

A connection map used to tell you which devices were online but left you searching for their addresses. Selecting a device now reveals the addresses it reports. A virtual guest showed why this distinction matters. Traffic reached the guest through another machine, and displaying that machine’s address would have sent the reader to the wrong place.

### Practising the difficult part

A player could answer familiar questions correctly and still lose a game it had won before. A better exercise was to return to a place it had reached on its own, try different decisions and compare the consequences. We kept whole games in practice and gave the final exam a separate set of starting positions.

### When an agent keeps taking the same door

A player was getting stuck before it reached the challenge it was supposed to practise. We compared the actual routes and found that different attempts often led to the same detour. We kept an ordinary attempt for comparison and let the other attempts explore different legal moves. A successful route had to earn its place through play.

### Hearing the result

A video test looked convincing until someone tried to listen. The player counted every frame, yet a remote listener could still get silence. The missing check was at the far end. A short reference tone gave us something specific to measure there.

We checked the pitch, muted it, then brought it back. That sequence made a much stronger case for working sound than an icon next to a volume slider. We kept a separate question open for the new viewing method. Would the same person actually hear the clip on their own computer?

### When a shortcut goes away

Removing a button leaves a question for anyone who bookmarked the old destination. Can they still get in? We tried the previous viewer before and after removing access. The first attempt drew the desktop. The second gave a clear denial. The owner kept working through the chosen viewer throughout the change.

### Sharing a scarce resource

Two workloads needed the same graphics hardware. Before changing ownership, the team made a recovery copy and measured a small, repeatable video conversion. Sharing a narrow slice left the existing workload in place. Repeating the conversion verified that the original user could still get useful work from the hardware.

### What a wrong turn can teach

An early player kept walking in circles. A failed journey might still contain a useful decision, and a winning journey might contain a detour. We changed the way the player learns so it can give credit to a useful step and discourage a repeated mistake when separate attempts tell the same story. The earlier player stays available for comparison.

### A narrower way to reach a desktop

Opening a desktop for remote use can unintentionally widen who can reach it. A small change limited access to selected devices and preserved the original settings for recovery. The work also separated two questions that often look like a single problem to the person connecting. Can the client reach the right destination, and can the person sign in?

### The turn before the wrong turn

A player kept ending up in the same trap. Correcting the move at the dead end left an earlier question unanswered. Which choice had led there in the first place?

The next experiment carried a share of the final result back through the game. A move made long before the finish could now earn credit. When the player revisited the same place repeatedly, those visits no longer gave that game extra votes in the comparison. Earlier successes remained available for practice.

### A stone for two different games

The same weathered stone can sit beside a path in a rocky landscape or appear as a small prop in a side view. We tried keeping the source in a private collection and deriving only the views each project needed. The second use worked with the original catalog disconnected.

### When doing nothing is the lesson

A player kept making the same mistake. A review of its training examples explained why. The selection process favoured decisions that changed something, so a move that left the player standing still could vanish from the lesson entirely.

We added a separate place in practice for mistakes repeated across independent starts. A successful alternative earns credit when the player actually moves past the problem. If the evidence shows only that an action failed, the lesson stops there. Nobody supplies an invented correct answer.

### Learning from a breakthrough

The player had found a way through a difficult section, yet it kept starting there again. The practice schedule made a discovery wait for the same evidence needed to call it reliable. Splitting those questions let the group explore beyond an earned save and return to the difficult section for independent checks.

Practice branches share what they learn about familiar moves. The planner still chooses where to go when the evidence is thin. Each branch keeps its family history so a collection of retries from the same position cannot be mistaken for independent successes.

### When practice looked like starting over

A check of an earlier skill took every available seat. It looked as though the learners had lost their progress. We gave practice and assessment separate places in the schedule so that learners could explore newer challenges while earlier skills were checked. A short exercise could still help without counting as a complete win.

### Remembering a small win

A learner found its way through a difficult section but had to rediscover it during the next practice attempt. We let it carry an earned position forward while another learner tried again from farther back. We traced each position to its origin so that repeating a loop could not masquerade as a new achievement.

### Sharing a workload

More games were waiting for the same decision maker. We split the work and made each game keep its assigned player while it ran. Spare places went to practice when there were too few independent starting positions for a fair test. A learner could explore farther without getting credit for passing an exam it had already seen.

### What the switch really means

A training dashboard used a saved preference to describe work in progress. Once the work could be shared, that label told only part of the story. We separated the choice from the activity display and showed how many games each participant had been assigned. That made it easier to see the difference between a quiet participant and one that had stopped reporting.

### The missing part of a conversation

A player kept agreeing to help and then asking the same question again. Its view of the world skipped the conversation between moves. We gave it a short memory of what it had just heard and let it consult relevant notes during practice. We kept the notes out of independent play so we could tell whether the player had learned the lesson.

### Letting a second player join late

A game session could start on a busy machine and stay slow long after the pressure had passed. The first player had already decided how much help was available. We moved the check away from the path that handles each move. The player can keep working while a helper gets ready. A handoff also needs the right lesson and the right rules for that round.

Free memory alone did not make the helper available. It could still be busy with another job. We separated the number of games from the number of moves that need an immediate answer. The games can take turns in a queue while the player demonstrates how much work it can handle.

### Teaching the move that worked

A player activated a machine and then walked away. The game recorded the success late enough to make the walk look like the solution. We checked what the game had already told the player and which change lasted. That let another player practise the interaction without having to copy an entire run.

### A longer journey that lost earlier wins

In a game experiment the new player reached a room the previous player had missed. It also got stuck talking to the same person in a familiar building. When we replayed the same starting positions, it lost every route the earlier player could finish. We kept the earlier player and saved both sets of results.

### The staircase that sent a player back

The player knew the name of the next floor and still spent a long time climbing up and down. Several staircases led to different parts of that floor. We started keeping a record of where each staircase actually led. We also learned from conversations that started a winning battle, so that arriving at a destination could lead to a useful next step.

### When winning the battle wastes an opportunity

A game agent kept defeating the very creature it needed to recruit. The interesting question was what the team would be able to do after the encounter. Practice began checking for missing abilities and supplies before attacking. A catch earns credit when the new teammate appears in the party. That distinction keeps a failed throw from becoming an example of success.

### What happens after the door opens

A player solved a puzzle and walked straight back out. The room described a character by appearance while the objective named that person. Matching words alone missed the connection. The revised practice player checks the room and the live objective together, then chooses an available interaction. A separate game result determines whether that choice helped.

An unexpected lesson came from the next training cycle. A new kind of successful action reached the trainer for the first time, and the trainer refused it. The repair kept the recorded examples and checked the action and its outcome together.

### The choice to stay

A game agent kept opening a team selection screen even when its current fighter was the only one able to battle. It then tried strings of directions and buttons. The practice player now distinguishes an offer to change fighters from a mandatory replacement. It can decline the offer, close an optional list or choose a healthy reserve.

### The ladder that looked like a wrong turn

An agent climbed a ladder and appeared to return to a floor it had just visited. It had actually entered a different room on that floor. Recording the arrival point made that distinction visible. Practice could then resume beyond the ladder. Repeated trouble along the way also suggested places to rehearse shorter stretches.

### A shorter answer with a way back

A long listing could crowd out the next step in a conversation. The assistant learned to keep a compact view and point back to the full result. When the same test kept failing, the useful response was to preserve the assertion and point out the repeated attempt.

The same principle helped with task tracking. A readable summary made progress easier to follow, while the original board kept ownership of the work. Editing the summary paused the next refresh so a personal annotation could survive.

### When a full queue still ran one game at a time

A group of virtual players shared a decision engine. One side could have a crowd waiting and still pick up a single question. An old rule kept exploratory retries separate, even though each game already had its own random draw. Another delay was less obvious. A player that needed a short battle choice had to wait while a neighbour worked through a long sequence of button presses.

Some winning games had used those long sequences. Cutting them short would have changed what the players could do. Instead, a completed choice was checked and handed back while the rest of its group kept working. A second check compared it with the final answer. The comparison used the same saved positions and kept the speed trials out of the learning history.

### What happens to the empty seat?

A short answer could reach its player quickly and still leave the next player waiting. The group kept every seat until its slowest member finished. Letting a new player take a free seat helped, provided each returning player kept the right history. We checked the answers as well as the clock.

In the game, the harder question was whether an action actually helped. Trying to clear a path sounds promising. Seeing that the character can now reach the other side is stronger evidence. We kept both observations separate from the final test of whether the player could finish on its own.

### Independent choices can share a queue

We had made practice quicker, then noticed the queue filling again whenever a test joined the session. The test needed to stay independent, but our scheduling rule made unrelated players wait as well.

Giving each player a separate stream of random draws let them share computation. We tried moving players to different seats, changing who sat beside them and leaving seats empty. We also checked that the games in progress kept moving after the switch. That last check matters because a busy queue on its own says very little about what a player actually experiences.

### What a busy counter tells us

A full roster of games can coexist with a surprisingly small number of decisions in flight. Some games are moving through an animation. Others are waiting for a choice. This time the queues also had a ceiling left over from a smaller roster. We brought the queues into line with the workload and checked that each answer still reached its own game. The handover revealed a race when a final game registered just as new starts were put on hold. We let it play and checked the saved outcomes before switching. The lesson was to measure both the work waiting and the work actually being served.

### Make repeated work cheaper without weakening the test

A learner had two different ways to waste time. It prepared examples while the accelerator waited. It also reread a growing history to decide who should play next. Increasing the number of players would have left both delays in place.

We prepared one group ahead and kept the same order of updates. A failed move and a better alternative could be scored together while keeping their original lengths. The scheduler remembered how much progress a game had earned, but still checked the underlying evidence before trusting it again.

The most useful test was to train both ways for a short stretch and compare each held decision. Both versions missed the same example. The numerical results differed slightly, and the runtime still warned about possible waiting between streams. Those findings made a stronger case for keeping the regression check than any single utilization reading could.

The longer run showed why that distinction mattered. Updates arrived sooner and the practice roster filled, but the candidate lost answers the previous learner had handled correctly. The check kept the stronger learner in place. We could keep the scheduling improvements without adopting a weaker result.

One delay survived the first fix. Replacements still waited while the learner processed earlier games. Giving the scheduler more frequent turns reduced those waits on a fixed set of past games. We checked both the selected starting points and the resulting lessons before accepting the change.

### Learning to repeat a win

A player could reach a new part of the game and then struggle to get back there. We had been asking a single result to answer two questions. Where could practice go next? How often could the player repeat the journey?

We kept the reward for exploration and gave repeatability its own test. Earlier challenges returned to practice. When a player repeatedly chose a dead end, a successful game could supply an alternative if the circumstances matched. We kept the test games separate and counted players who fell short along the way. That made progress easier to interpret while leaving the real question open until fresh games could show the effect.

### Who actually wrote the code?

A polished answer can hide an incomplete handoff. We wanted to see whether a proposed implementation had made it as far as a working file. A small engineering exercise followed the work from a brief through the first draft, independent testing and review. The result kept that evidence together so someone returning later could tell which revision had passed.

### What does a pause button promise?

The dashboard used a single preference for two different decisions. Where should games ask for their next move? Where should the next round of learning run? Splitting the choices left room to show which work was actually happening.

A pause introduced a similar distinction. A player could still be finishing an attempt after the coach stopped assigning games. We gave that interval its own visible state. In a rehearsal we paused, changed both choices, reopened the page and resumed. The choices survived, and no new work entered during the pause. We let the ongoing assessment continue during release.

### The meaning of a pause button

A person pressed pause and watched the games keep moving. The scheduler had stopped accepting work, but every game already in progress was free to finish. We changed the test to ask whether the frame counter actually stood still and whether the very same game continued afterward. We also made the slowest participant answer before the display could say that everyone had stopped. That small wording change exposed an important design choice. Keeping a game in memory preserves the moment, but closing it still loses that moment. The interface now explains what needs to stay open.

### Where did the memory go?

A loader kept a temporary copy of a large table long after it had finished using it. Preparing that file once and checking its contents before each use let us keep the working copy fast and release the extra space.

The first reading looked especially good because the cache was still cold. Repeating the same workload made it easier to separate the saving from the effects of a fresh start. A second experiment sped up repetitive text while slowing down some coding examples, so we kept the simpler option.

### Paying for a cache up front

Saving memory and making usage predictable can pull in different directions. A cache that grows only when needed keeps more space free while a system is quiet. Other work might then rely on space the cache will need later. Reserving the same capacity at startup made that cost visible immediately. The trade was less free memory at idle for fewer surprises during long conversations.

### When the default goes missing

Two ways to start the same task produced different decisions. A manual choice carried a label that an inherited choice omitted. Replaying both paths exposed the gap. Short technical questions also deserved more care than their length suggested. The correction preserved manual control and left simple conversation alone.

### Where training time went

A utilization chart suggested that a training job could do more work. Tracing a single update showed why it was slow. Examples meant to be learned together had been processed individually, and each correction required a second look at the same choices. Grouping compatible examples and computing the correction directly saved time. We checked the change by starting both trials from the same saved state. They passed the same small set of checks and missed the same example. The first accelerated step was expensive, so we reported startup separately from steady performance. A longer gameplay test still matters.

### When a visit did not count

A player kept walking the same long road after losing a battle. It remembered visiting a town, but the game only changed where the player would return after a specific interaction. A healthy party made it easy to skip that interaction. The revised player checks the return location on arrival. Replaying old situations showed that the interaction worked and that the player could move on afterward. Those replays supplied the required choice directly. They tell us what the rule accomplished and leave open whether the player would learn that habit alone.

## A fast answer can still miss the deadline

A duration parser exposed a weakness in a speed comparison. The faster candidate ran through its entire allowance without delivering working code. Its rival produced a shorter answer that passed the tests. Keeping the incomplete attempt in the results changed how we read the speed chart.

## Making the default easy to find

The effort picker gave people several ways to override automatic behavior. Once someone chose a fixed level, the picker offered no obvious way back. Giving the automatic choice its own place in the list made the original behavior easy to recover.

### Count work while it starts

Several conversations can ask for help at the same moment. If each checks how many helpers are busy before any new helper starts, they can all see the same empty space. We counted work as it entered and tested a burst from separate conversations. We then let the helpers finish and tried again to make sure the slots were available again. Explaining why all helpers were busy also mattered. The first version showed a storage error, which gave the person asking for help little reason to expect that waiting would solve the problem.

## What an empty answer means

A coding assistant can spend its entire allowance reasoning and return an empty answer. Counting that as a refusal makes it hard to choose a useful remedy. We kept the first result, repeated exhausted questions with more room and tested the code that actually arrived.

The faster writer left more exercises unfinished. The slower writer submitted every program, but reversed the dimensions of a table used to plan journeys. Swapping those dimensions fixed the failing examples in a separate diagnostic. The original score still reflects what the assistant delivered.

## When a faster reply makes the batch slower

A smaller group of workers let each answer stream faster. Some requests waited for a place. Letting more work start together finished the whole batch sooner, even though the typical individual request took longer. For an interactive tool, both the wait to start and the wait to finish matter.

## A release label that lagged behind

The startup message named an older release than the one we had tested. We compared the executable with the tested copy, traced it to the source tag and checked which features actually loaded. That resolved the discrepancy without changing the banner or trusting it as evidence.

## The invisible repair cycle

A build looked frozen while the workers were revising code and testing it again. The chat grouped those steps into a single row. A temporary heading made the current step visible even with the row closed. The final review still determined whether the work was ready.

### When the conversation ends before the work

A repair that took too long once lost its chance to start another revision. We separated the work from the window that displayed it. A reader could leave and return to see what had passed, what had failed and whether an attempt was still active. Repeated defects called for a fresh diagnosis. A change could earn acceptance only through evidence from testing and review.

### Matching progress to the work

A useful board needs a definition of finished that fits the work. A playable build needed a report matching the files under review. A collection of illustrations needed distinct, readable outputs. A coding change needed a test after the edit. Keeping the boards separate let each workflow keep its own rules while sharing a familiar way to check progress.

### Making quiet periods legible

An empty board could mean that nothing was running or that a reading failed. We gave those cases distinct treatments. Older builds kept their own label and could be hidden. Opening a card showed the recorded checks behind its status. A work stage could remain visible after an interruption without making a claim about whether anyone was still working.

### Keeping the useful part of a failure

A failed build still contained useful work. Asking to continue led to a progress report, then a rejection when a draft was offered as a finished product. We separated the right to resume a draft from the evidence needed to publish it. The next attempt could start with the saved files and the failing check. It still had to earn a fresh review.

### Finding a second error behind the first

Once a missing library became available, a test exposed a different mistake. It had replaced a valid example with the empty result of a negative lookup. Keeping the examples separate revealed another assumption. The test depended on the date it happened to run.

### When a changing test looks like a loop

A build stopped because the application files had stayed the same across several attempts. The checks were changing, though. A missing library and two mistakes in sample data had all looked alike to the retry logic. Including the checks in the comparison made those differences visible.

### When resume had nothing to wake up

A pause button exposed a subtle assumption in a learning experiment. Removing a pause worked only while the program responsible for continuing the work was alive. After an interruption, the button could succeed while progress stayed frozen.

We tested recovery with a disposable worker and checked the saved progress separately. The useful sign of recovery was a later completed step in the same experiment. That distinction also made it easier to explain when waiting for capacity was the correct behavior.

### Let ordinary conversations stay ordinary

A short greeting and a stubborn defect used to share a surprisingly similar path. I wanted the assistant to spend more effort where a mistake mattered. I gave the everyday workspace an automatic default and tested what happened when a tool failed halfway through a request. The assistant can reconsider its approach without making the person choose another setting.

### Moving a learning experiment without starting over

A device picker remembered a new selection while a paused experiment kept waiting for the old machine. Keeping work in place had protected progress, but the interface gave no clue about the mismatch.

The experiment gained a way to carry its learning history along with its learned parameters. An early trial exposed a missing detail. The receiving machine also needed its own execution settings. Testing a return trip on a separate copy helped distinguish what should travel with the work from what belonged to each machine.

### What repetition displaces

An agent spent most of a lesson revisiting mistakes from a single stretch of its journey. On a separate check it forgot routes it had once handled. The overlap was worth investigating, even though it could not prove what caused the losses. We kept the hard examples and varied the surrounding practice. We also found that part of the wait between lessons came from preparing the next exercise. Doing that work earlier helped only when the evidence stayed the same. We checked that the resulting plans matched before trusting the shortcut.

### Verify who actually played

The experiment said a new learner was on trial. The game records showed the familiar player taking every turn. A refresher had captured the slot, leaving a stale label behind. We learned to verify who received the work before judging a lesson. We also found that a route planner could choose a familiar staircase before consulting the guide. Checking what the player still needed first made it possible to distinguish arriving on the right floor from reaching the right side of the room.

### An honest status between rounds

The last games had ended and the next ones were being prepared. Both facts were true, yet a single finished label made the experiment look abandoned. We separated the last result from current activity and gave each an appropriate clock. The screen can now say when it last saw a decision change and when it last heard from the coordinator. Silence leads to a warning about uncertainty. A reported blocker gets its own explanation, because silence and a known reason to wait call for different responses.

### When the right item was already selected

The player knew which item would open a blocked road. It often tried too early. Even from the correct spot, the menu remembered where the cursor had been left. The player scrolled past the item and reported success because it had finished pressing buttons.

Replaying the same saved position made the mistake visible. The revised player checks where it stands, reads the cursor, and waits for the game to change the objective. It cleared the obstacle in controlled replays. A replay can show that a repair works at a particular obstacle. It cannot tell us how reliably the player will reach it on a fresh journey.

### Show what a retry is trying to fix

A game experiment kept reporting that it was preparing to start. Each retry hid the reason the last attempt failed. The revised display carries the last obstacle forward while the next attempt prepares and points out when play resumes.

A nearby control also took effect on a single tap. It now previews which task will move and which will stay where it is. Tests covered cancelling the change and pressing confirm twice. The pause button still works immediately.

### A second opinion that can actually stop delivery

A team can agree on the wrong answer. I separated the person writing a change from the person designing its checks. Both start with the same requirements, but the test writer works without seeing the proposed answer. The reviewers see the assembled result. A failed review prevents delivery even when the author sounds confident.

### When the worker disappears

I wanted a conversation to survive a broken connection without making someone repeat an entire brief. I separated the saved assignment from the window showing its progress. A replacement can pick up a finished draft, run the checks again and leave the final decision with the original reviewer.

### The missing assignment

A coding assistant kept asking for help without saying what the helper should do. I changed the handoff so an incomplete request explains exactly what is missing before another worker starts. A short confirmation also gets interpreted alongside the task it refers to, so approving a difficult repair can receive more attention than a greeting.

### Giving drafts their own space

A rough idea often starts with a verb like build. In a writing space that verb belongs in the brief for the next reader. We separated drafting from execution and gave the author a complete prompt to copy whenever they were ready. The author kept control of where it went.

### Remembering the brief

Writing a polished request still left the author remembering which specialist guidance existed. The drafting step now checks relevant prior decisions and draws on available guidance. The resulting brief asks the next reader to check what is actually available before starting work.

### Making a design brief useful

A polished checklist could still leave a designer wondering what a person should see first. We changed the writing process to follow a person through a task, including what happens after a mistake. A separate reading challenges the proposed solution before the final brief is written.

### Recognising an implied interface

A request to track expenses does not have to mention a screen to benefit from design guidance. We taught a drafting workflow to recognise the implied interaction while respecting a request for a command line tool. We also reserved deeper analysis for more demanding briefs.

### Asking again

An improvement worked in a new conversation, yet repeating an idea still produced the previous answer word for word. We changed how a retry was presented to the writer while keeping the visible conversation intact. A revision still needs the earlier draft.

### Making room for useful suggestions

A request for a simple product leaves room for judgement. We asked the writer to look for friction in the main task and suggest a small improvement when the benefit was clear. The author retains the choice of whether to include it.

### Going back deliberately

A return to a familiar setup revealed a subtle detail. A preference tuned for a newer option could follow the user back and change how the earlier choice felt. Removing that preference let the earlier choice use its own defaults while keeping the useful improvements to the interface.

### A lost connection is not a lost game

A group of interrupted games brought an entire experiment to a halt. Replaying the round exposed a useful distinction between the question being tested and the attempt to answer it. A replacement can start from the same saved position with a fresh identity while completed results stay untouched. We tested that distinction by delivering a late answer from a retired attempt. It could no longer change the score. The remaining cost is replaying moves since the last save.

### Check where a door actually leads

An explorer kept reaching the right floor through the wrong entrance. The log looked promising until we compared the places where the character actually landed. A staircase and a teleporter led to different sides of a wall. We changed the way practice sessions share what they discover. A new route needs evidence of progress, and a repeated failure can point another explorer towards a different entrance. Replaying an old decision helps catch mistakes before a new attempt. The real test is still whether the explorer can finish from a fresh starting point.

### From a short brief to a moving picture

A creative assistant learned to direct a silent scene and hand back a playable clip. A first draft of the workflow could make a movie on its own but failed when the assistant requested it. That difference made a real conversation the most useful part of the test.

### The last player had already finished

A progress screen kept reporting one busy player while the next task was reading finished games. Its clock was fresh, but its count came from an older summary. We changed the order so the last result appears before the slower work begins. We also moved optional reviews to the beginning of each round. Replaying an old schedule helped us see which late starts that would prevent. It could not predict the length of the next game.

### A different obstacle behind the same score

Two rounds ended without a win. In the first, players struggled to pick up an item. In the next, they circled the stairs in a different building. A score alone concealed that change. We made the learner group repeated moves by location and look for alternatives in successful practice. The display now explains the failure, the proposed response and whether practice has started using it. A better route still has to prove itself in play.

### The space between panels

A storyboard can look convincing in outline while the finished page tells a different story. A direction change between drawings can reverse who appears to be moving. The useful design choice was to write down the action and the viewing angle for each panel, then look at the whole sequence at reading size.

### Letting a learner propose a change without writing its own exam

When a learner kept circling the same rooms, we wanted it to investigate the pattern and try a different approach. Its first draft included a room the players had never reached. That made a useful test for the boundary between guessing and evidence. The learner can propose a move and change the order of practice lessons. A separate referee controls comparisons, protects the exam and can withdraw a change. The display distinguishes a suggestion from a measured result. A plausible explanation of a failure is still a hypothesis.

### Letting a learner revise its own lessons

A learner kept returning to the same obstacle. Changing the order of its moves gave it too little freedom to explore why the training itself was failing. We tried letting it write a new learning rule and choose which experiences to revisit. An independent check caught an interesting result. Prediction error improved on a recent practice sample while one layer changed far more than usual. We kept the original update. A useful experiment can reveal a risk before it produces a better player.

### Give the learner a rival

We had given a struggling player room to adjust a few settings while leaving its basic way of learning fixed. We then let it design another player from the same experiences. The first draft described a useful memory for failures, yet the code never updated it. Showing it the same situation several times made that mistake visible. The next question is whether a different way of learning can improve play from comparable starting points. Keeping the referee separate makes that question testable.

### Moving without getting anywhere

A player can take another turn every few seconds and still fail to find the exit. A single green light hid that distinction. The revised view puts evidence of recent moves beside the results of completed attempts. It also explains why fewer games may be running as a round winds down and what follows the last game. If an exact start time is missing, the clock shows only the wait we can prove. When reports go quiet, the view admits what it can no longer tell.

### The player that never got a turn

A new strategy sat on the bench while practice games kept failing. The schedule treated the whole round as an exam, even though only some games counted toward the official result. Separating practice from exams at the level of each game made room for fair comparisons. The previous player and its challenger can try the same starting position. A report now distinguishes an idea waiting for a turn from a player that actually made a move. Better scheduling still leaves the most important question open. Can the player find the exit?

### The display that changed the outcome

A graphics installer saw an accelerator and still failed. A small test showed that one graphics API was using a software renderer. Adding a display changed nothing until it became the primary screen. The installer then passed, and a mirrored view preserved interactive access. The experiment ended at the application store, leaving game compatibility an open question.

### When the staging space is smaller than the conversion

Keeping both the original tables and a rearranged copy would have exhausted the available disk. Reading paired ranges allowed each group of values to travel with its scales straight into the final layout. This also made the test more precise. An earlier verified copy provided a content fingerprint for the exact layout readers expected.

### The benchmark that never started

An offline build passed its integrity checks. The next question was whether the machine had enough room to run it alongside an ongoing workload. The best measurement during the trial fell short of the entry requirement. That was enough to stop before loading the candidate and return to the previous setup.

### A green light and a stalled queue

A reader could stay connected while a single troublesome item kept winning the next turn. Giving that item a later retry time let other work proceed. Historical items went to review so that recovery would avoid a burst of stale notifications.
