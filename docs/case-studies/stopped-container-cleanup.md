# Scope container cleanup separately from image cleanup

A storage review found accumulated stopped container instances alongside reusable images. The owner authorized removing unused containers. The cleanup used a fixed inventory of stopped instances and rechecked each one before ordinary, non-force removal. It did not prune images or volumes.

Before removal, a private compressed local archive captured writable overlay files, ownership, extended attributes and container definitions and logs. Archive members were compared with their original files. Temporary socket nodes were excluded by the archive tool; those process endpoints are not reusable backup files. A permission failure in the initial helper occurred before mutation and was corrected by using bounded privileged backup access.

After removal, every previously running container retained its identity, image, process ID and start time. Image and volume inventories remained unchanged, and all successfully removed container IDs were absent. Net host free space was measured after retaining the backup. Shared image sizes were not added to claim savings, and no larger model was launched on the strength of container cleanup alone.

Recovery remains manual: image and mounted application state are retained, and saved definitions and writable-file archives support reconstruction. Historical container IDs and lifecycle state cannot be recreated. Recovery was not rehearsed; archive integrity is not proof of end-to-end restoration. No live service restart, external test message, broad image pruning or network-storage relocation was part of this cleanup.


## Extend the cleanup with separate owner authority

The owner subsequently authorized deleting unused image-generation weights, accepting re-download instead of duplicate weight backups. The cleanup proved the generation queue idle, stopped only that application's runtime, removed the inventoried weight files and restarted the original service. Non-weight files in the model directory retained exact hashes, and the live checkpoint list became empty. Workflows were retained but now require weights to be downloaded again; generation readiness was explicitly superseded. The manifest does not guarantee exact restoration of every legacy download.

A separate request authorized deleting container images without use in the previous week. The selection used retained container creation, start and finish history, protected all running images and recent image creation, and acknowledged that the engine does not retain complete last-used history. The initial image export was cancelled when the owner explicitly waived image-content backups and requested immediate deletion. Private image definitions, tags and usage evidence were retained; locally built images may need rebuilding, and exact recovery is not guaranteed. Dependencies and fresh container references were preserved through ordinary non-force removal.

Running container identities, process start times, images and volume inventory remained exact. Free capacity was measured after removal; image sizes and engine reclaimable estimates were not treated as guaranteed savings. The earlier stopped-container recovery archive was retained, while image-content backups were explicitly waived. A separate read-only cache assessment found model weights, compiled artifacts, browser runtimes and package downloads mixed together, so the entire cache was not deleted. No network-storage relocation or inference-default change was part of the cleanup.


## Apply an explicit numbered model selection

A numbered inventory separated local quantizations, copies and shared-weight aliases before the owner chose what to delete. The implementation froze that mapping, checked for active selected-file mappings and descriptors, preserved small configuration preimages and removed only selected download folders and model manifests. Selected blobs were removed only after proving that no remaining model manifest referenced them. No global cache or blob pruning was used.

The completed cleanup reclaimed about 1.4 TB after its small preimages. Every unselected model file retained its recorded identity, remaining model manifests retained their hashes, every remaining referenced blob existed and running container identities and application readiness were preserved. A refused management API was not interpreted as proof of a stopped daemon; the actual on-disk reference graph and retained embedding process were verified instead. Live behavior through that management API remained unverified. Deleted download bytes were not archived; recovery requires re-download or rebuilding and is not guaranteed to reproduce every legacy conversion. Historical audit evidence remained intact.

The owner also established an explicit disposition rule: whenever a model trial does not replace the primary, report its outcome and ask whether its files should be deleted. A startup failure or inconclusive test is not a quality verdict, and no automatic retention or deletion decision substitutes for that question.
