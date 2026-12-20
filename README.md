# app-tailscale fork (archived)

This repository is a personal fork of
[hassio-addons/app-tailscale](https://github.com/hassio-addons/app-tailscale).
It was used to submit a single upstream bug fix and is now archived.

## Upstream contribution

- **Issue:** [hassio-addons/app-tailscale#830 — v0.32.0+ breaks incoming tailnet access on IPv6-only tailnets when the LAN interface only has a link-local IPv6 address](https://github.com/hassio-addons/app-tailscale/issues/830)
- **Pull request:** [hassio-addons/app-tailscale#829 — Skip link-local addresses when setting up forwarding](https://github.com/hassio-addons/app-tailscale/pull/829)
- **Merged:** 2026-12-20 by `lmagyar` ([merge commit `5a8f0c0`](https://github.com/hassio-addons/app-tailscale/commit/5a8f0c0579168e196a16c73da2879f092ac54dc4))

The fix rejects link-local IPv6 (`fe80::/10`) and IPv4 (`169.254.0.0/16`)
addresses when choosing the primary interface's forwarding target, preventing
a DNAT rule that blackholes incoming tailnet traffic on hosts whose LAN
interface only has a link-local IPv6 address.

## Use upstream instead

This fork is no longer maintained. Use the upstream repository for the app,
releases, issues, and documentation:

- https://github.com/hassio-addons/app-tailscale
- https://github.com/hassio-addons/app-tailscale/blob/main/tailscale/DOCS.md

The `fix/skip-link-local-forwarding-addresses` branch is retained only for
history.
