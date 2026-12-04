# A wake signal is not proof of power-on

A private dashboard gained a desktop wake control beside its shutdown controls. Read-only inspection showed the wired adapter already exposed the needed operating-system wake settings, so the feature required no desktop configuration changes.

The backend used a fixed destination and recorded intent before emitting a magic packet. Saved request identifiers and a cooldown prevented duplicate effects. The interface separated packet submission from an independently observed online state. An authenticated newer boot could retire an obsolete pending shutdown without deleting its history.

Logic and handler tests, desktop and mobile-sized browser checks, and live boundary checks covered duplicate taps, stale responses, refresh, lost acknowledgements and retry behavior. A real capture verified the expected outgoing packets. The running desktop was deliberately kept on; actual wake from shutdown and firmware behavior remain unqualified.

The engineering lesson is to preserve distinctions between transport success and physical outcome. Test the packet and the visible receipt, retain uncertainty, and avoid turning a nondestructive feature check into an unrequested shutdown of active work.
