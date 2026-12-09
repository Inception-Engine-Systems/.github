# Contributing to Inception Engine Systems

Thank you for taking the time to report an issue, suggest a practical improvement, or submit a patch.

## Core Engineering Principles

1. **Clean-Room & License Compatibility:** Only submit code you authored or have clear permission to contribute under the repository's SPDX license (`Apache-2.0`, `MIT`, or `LGPL-2.1-or-later`). Never copy GPL/proprietary snippets into permissive or LGPL repositories.
2. **Zero Unnecessary Runtime Dependencies:** Core libraries and CLIs prioritize standard-library implementations (`Python 3.10+` / `Node 20+` / browser Web APIs). Optional heavy integrations belong behind explicit extras (e.g., `pip install "dxf-acis[brep]"`).
3. **Zero Telemetry:** Never introduce analytics trackers, external phone-home requests, or remote runtime script fetches into CLIs or client-side browser micro-apps.
4. **Deterministic Tests Required:** Every bug fix or feature must include an offline unit test that reproduces the edge case and passes cleanly in CI.

## Pull Request Workflow

1. Fork the repository and create a focused branch (`fix/...` or `feat/...`).
2. Run the local test suite (`python3 -m unittest discover -s tests -v` or `npm test`) and verify exit code `0`.
3. Ensure no secrets, personal paths, or unpinned workflow tags were introduced.
4. Open a Pull Request completing the verification checklist.
