# Search success must mean relevant evidence

A real catalog question failed despite an earlier successful documentation lookup. Replaying the actual question found two independent causes: default search providers were unavailable or returned unrelated results, and the final model turn lost its answer when tool definitions disappeared but tool-call history remained. The application also saved input only after success, making the failed question unavailable for diagnosis.

The repair selected a tested supported search engine per request within the existing metasearch interface, without changing shared search defaults. It replaced incompatible final tool framing with bounded, explicitly untrusted research evidence in a plain-answer prompt. An attempted disabled-tool setting was rejected after it emitted literal tool markup. Empty replies receive one bounded finalization; unusable output still reports failure. Large catalogs receive a direct source link and concise overview instead of an implicitly complete truncated table. No catalog-specific mapping or phrase shortcut was added.

Incoming text is now committed before fallible work. Failure retains the question and a truthful outcome without an incomplete tool chain; success appends results without duplicating the input. Existing per-user history, reset, invitation and uncertain-delivery rules remain.

Twenty-one unique behavioral checks passed, including three new cases for failed input and retry, tool-budget finalization and empty-answer recovery. In the production-equivalent service sandbox, the actual catalog request produced relevant full-list links in about six seconds. Official documentation took about four seconds, a news request about twenty seconds and an ordinary explanation about five seconds. The news request exercised the complete tool budget and disclosed uncertain dates. Installed-code replay after activation returned the catalog links in about five seconds. Source identity, successful polling and unchanged critical service epochs were verified.

These are local bot-code measurements. No external test notification or production friend enrollment was manufactured; messaging delivery latency and sustained multi-user load remain unmeasured. Public providers and pages can still be unavailable or factually incomplete. Code, state and documentation preimages were retained, with rollback preserving forward conversation data.

The lesson is to qualify relevance across the actual question and unrelated domains, persist requests before network work, and test the complete final-answer protocol. A successful status code or one easy search is only a smoke check.


## Follow-up: a partly consumed budget must accept batched calls

A real follow-up still failed after the search repair. Replaying its prior conversation revealed one successful search followed by three requested pages while only two calls remained. The wrapper raised an exception for the entire batch. Input retention worked, allowing exact diagnosis, but fresh-session and single-call tests had missed the normal batched-tool path.

The correction keeps the same total web allowance. It executes only remaining calls, emits a matching, explicitly unexecuted result for each surplus call, and finalizes using available evidence. It adds no subject-specific route or larger quota. Twenty-four unique behavioral checks pass, including partially consumed, exactly matched and oversized batches. The real follow-up completed in about fifteen seconds; an unrelated documentation comparison completed in about twenty-three seconds while truthfully skipping two surplus requests. Those are application timings, not end-to-end messaging promises. Public pages may still refuse reading, and unsupported precise facts must remain uncertain. Diagnostic conversation fixtures are supplied through private service credentials.

The prevention rule is to qualify complete multi-turn and batched tool contracts, not only independent successful queries. Execution limits should bound work without discarding the useful evidence already obtained.
