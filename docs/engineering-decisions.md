# Engineering decisions

- Treat desired configuration as data and validate it before remote execution.
- Make provisioning idempotent so a retry does not create duplicate resources.
- Separate provider API calls, remote-service actions, local state, and notification delivery.
- Feed health-check outcomes back into an operator-visible workflow rather than performing opaque automatic changes.

These principles are documented without publishing service-specific configurations or bypass mechanisms.
