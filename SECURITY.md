# Security Policy

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for suspected security vulnerabilities.

1. **Preferred — GitHub Private Vulnerability Reporting:** Open the affected repository under `github.com/Inception-Engine-Systems`, click the **Security** tab, and select **Report a vulnerability**.
2. **Direct Email:** Send reproduction steps, affected version/commit, and impact details to **`contact@jaharoni.com`**.

### Response Targets

- **Initial acknowledgment:** Within **48 hours**
- **Triage & reproduction verdict:** Within **5 business days**
- **Coordinated fix & release:** Prioritized immediately for confirmed vulnerabilities, with full credit in release notes unless anonymity is requested.

## Architectural Security Commitments

- **Zero Telemetry / Zero Phone-Home:** Public CLIs, libraries, and browser micro-apps under `Inception-Engine-Systems` make zero background telemetry or analytics calls.
- **Client-Side Isolation:** Interactive GitHub Pages demos execute 100% locally in the visitor's browser memory without backend uploads.
- **Pinned CI Workflows:** All GitHub Actions workflows pin third-party actions to full 40-character commit SHAs with minimal `permissions` blocks.
