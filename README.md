# Cashew Selfhosted for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/vfyuj/cashew-selfhosted
- Image: `ghcr.io/vfyuj/cashew-selfhosted:1.4.3`
- Container port: 8080
- Persistent data: `/data` in the `cashew-selfhosted-data` volume
- The first browser visit creates the administrator account; no default password is shipped
- Upstream requests an independent security audit; this bundle remains offline-prepared until that review is completed
- Real NAS evidence: `publish/extra100-cashew-selfhosted-runtime-20261203.json`
- Submission status: offline_only_not_submitted
- Feedback: please open a GitHub Issue with the app version, architecture, logs, and reproduction steps.
- App IDs: `cashew-selfhosted-extra-tnas`, `cashew-selfhosted-extra-tnas-arm64`
- Package version: `1.0.0`
