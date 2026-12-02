# Evaluating a faster local coding model

The owner wanted to reduce the time a local coding worker spent implementing and debugging a small monitor. A public sparse model and its specialized GPU runtime were tested on an ARM64 unified-memory workstation, while an existing serving workload was required to remain available.

## Performance and correctness

The release was downloaded to local storage and verified against publisher digests. The runtime was built for the workstation’s CUDA architecture. Both models received the same frozen collector draft, four immutable checks, tool interfaces, reply allowance and final request/time budgets. Networkless test containers confined writes to the fixture and kept the tests read-only; known-broken and known-repaired controls demonstrated that the checks were meaningful.

In one warmed short-generation sample per model, the candidate produced about 23.9 tokens per second versus 5.9 for the comparator, a roughly fourfold gain. The actual repair result differed: the comparator passed all four checks in about 194 seconds; the candidate reached two of four in about 138 seconds and exhausted its request budget. It repeatedly searched for a literal Unicode escape where the file contained an actual punctuation character. The constrained harness exposed that tool-use failure; it did not establish a universal model ranking. An initial smaller-budget comparator probe was retained, and both final comparison runs used the same expanded budget.

## Coexistence incident and recovery

The initial candidate load ran, and a concurrent request to the existing service succeeded. A proposed coached retry was then stopped before inference: during its reload, GPU telemetry queries stalled. The existing protected service’s supervisor exited on its own monitoring timeout, violating the availability requirement. No measured memory-floor trip or thermal limit was established, and the underlying driver stall remained unconfirmed. A successful first load had not qualified reload reliability.

The trial was ended. The original serving image and configuration were restored through the existing owner, followed by actual inference checks and restoration of the original coding lane. The intake watcher retained its process, but fifteen captured events had exhausted classification retries. After explicit owner approval, a coherent state backup and narrowly guarded requeue sent only those errors through the normal classifier. All fifteen became nonmatches; no alert was sent or replayed for them, and prior delivery records were preserved.

The owner also approved disposal of the trial weights. Exact files were fully hashed and checked for stability before deletion, recovering approximately 93 GB. Results, manifests, source and the reusable runtime were retained. No model was promoted, no safety check was weakened, and no old application database was restored.

## Limits and lesson

This was one constrained repair fixture and one warmed generation sample, not broad coding, refusal, vision, long-context or endurance qualification. The comparator’s task run overlapped asset transfer; the short throughput measurements ran after verification. A coached retry was not a completed quality test. The availability failure remained a failed requirement after recovery, rather than being rewritten as a clean pass.

Model speed, successful tool use and safe coexistence are separate acceptance gates. Recovery must inspect exhausted work queues as well as service readiness; a connected watcher alone does not prove that failed classifications were retried.
