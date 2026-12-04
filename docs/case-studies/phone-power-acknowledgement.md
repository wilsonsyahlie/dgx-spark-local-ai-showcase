# A power button needs more than a successful web request

A private dashboard gained a confirmed delayed shutdown and cancellation control for a desktop. The existing identity boundary stayed in place, and a fixed executor accepted no arbitrary command or destination. The confirmation explained that running work stops and unsaved changes may be lost.

The design stored intent before the external effect, deduplicated requests and preserved uncertainty across restart. A lost acknowledgement did not trigger an automatic resend. A countdown survived page refresh, while its expiry remained distinct from verified power-off. A newer cancellation result could not be overwritten by a delayed status response.

Focused logic and handler tests, simulated remote execution and desktop/mobile browser checks covered duplicate taps, cancellation, refresh, stale replies and error recovery. Live verification exercised the deployed controls and read-only prerequisites without shutting down an active machine. The exact operating-system power effect and physical phone interaction were deliberately not claimed as tested.

The useful lesson is that a destructive control needs truthful state as much as confirmation: accepted, cancelled, uncertain and completed are different outcomes. Evidence should preserve those differences, and rollback should retain newer receipts and unrelated user work.
