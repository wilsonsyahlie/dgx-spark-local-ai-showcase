# When yesterday's receipt looks like current work

A dashboard showed an old wake request as if it were still running, alongside a cancellation button despite no pending shutdown. Durable history was correct; the presentation confused stored receipts with current activity.

The correction hid cancellation unless a shutdown remained pending or uncertain, expired transient notices, and ended wake waiting when the machine was observed online. Persistent uncertainty retained its warning and cancellation option. A background refresh labelled recent cached information as a previous check rather than creating a new operation.

Existing controller checks passed. Browser tests covered old receipts, reload, timer-only expiry, fresh actions, uncertain outcomes, stale responses and error recovery at desktop and phone widths. Live verification confirmed a clean idle display without issuing power commands or restarting running work.

Fresh-action screenshots had missed the aged-state failure. The revised lesson is to test old persisted history as well as the latest interaction, while keeping durable uncertainty separate from temporary progress messages.
