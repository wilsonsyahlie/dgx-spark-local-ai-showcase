# Warm coding speed does not establish image-workflow reliability

A newer inference engine, quantized expert model and loop-monitor release were evaluated as a possible improvement to a slow local coding worker. The test kept production routing unchanged and used owner-approved temporary pauses for GPU comparisons.

## Coding outcome

The same frozen collector repair, immutable four-check suite, file tools, reply limit, request budget and task deadline were used for both candidates. The original worker passed all four checks in 176.5 seconds. The candidate passed in 43.5 seconds through the raw engine and 41.1 seconds through its conductor. Both candidate paths produced the same repaired code, with five API calls and six tool actions, compared with fourteen calls and fifteen actions for the original. The resulting diff was inspected independently.

This is roughly a fourfold improvement on one warm repair task, not a broad coding leaderboard. No real repeated-tool loop occurred, so the small timing difference between candidate modes does not prove a benefit from loop recovery. Separate loop-cycle, argument-loop and streaming tests exercised those controls. First startup took about eight minutes, including GPU kernel compilation; a later load reused the compiled kernels. Warm response time and cold operational latency remain separate measurements.

## Image outcome

The same image bytes, prompt, output limit, seed, thinking setting, JSON requirement and existing parser were used for eighteen frozen cases repeated twice. All thirty-six paired request hashes matched after excluding the model alias. The original model produced 32 of 36 exact decisions, including one response held for an invalid empty field. The candidate produced 34 of 36 exact decisions with no parsing errors. Neither produced a false alert in this cohort. Median response time was 1.09 seconds for the original and 1.74 seconds for the candidate.

The higher aggregate score did not resolve the operational decision: the candidate persistently misread one target label in both passes, while the original recognized it. The original had two first-pass recognition/schema failures that disappeared on repeat, plus another repeated visual miss that the reader handled through its caption rule. Image-only scores and workflow decisions therefore differ. Replaying both passes through the installed reader logic yielded 20 then 22 of 22 matching decisions for the original, and 21 of 22 on both passes for the candidate. An earlier pass-zero-only replay was preserved before extending the analysis. The candidate therefore did not qualify as an automatic replacement for the image workflow.

## Lifecycle and verification

A shutdown-state assumption initially aborted the trial before model load: an owner process exited during explicit shutdown and the service became failed even though its exact GPU container was closed. The corrected trial required both a stopped owner process and positive closure of the owned GPU container. A transient closing socket also delayed an exclusive port check; no production owner or host safety setting was changed. These failed attempts were retained rather than described as successful model runs.

The runtime used isolated local state and caches. Model and drafter files were pinned and verified against publisher digests, inference stayed local, and image replay could not call delivery or production-state functions. Persistent thermal sampling was initialized before GPU allocation. Existing service recipes and forward delivery history were preserved during restoration; no old database snapshot was replayed. Restoration is checked separately from benchmark success.

## Limits and lesson

The image cohort contains roughly nine underlying real photos plus derived crops, artwork, controls and repeats; neither thirty-six calls nor repeated reader scenarios represents that many independent business posts. The coding result is one constrained task. Long context, concurrent residency, native messaging integration, endurance and broad uncensored behavior were not qualified. No new web interface or production routing was deployed.

Keep the workflow-level gate: a persistent target-specific regression cannot be averaged away by a higher total score. Test repeated runs through the actual caller and decision pipeline, retain the original model's failures too, and separate decoding speed, correct task completion, cold startup and service recovery.
