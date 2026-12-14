<p align="center">
  <img src="https://raw.githubusercontent.com/Inception-Engine-Systems/.github/main/assets/ies-studio-masthead.svg" alt="Inception Engine Systems — Clean-Room Software and Interactive Micro-Apps" width="100%" />
</p>

<p align="center">
  <a href="https://inceptionengine.systems">
    <img src="https://raw.githubusercontent.com/Inception-Engine-Systems/.github/main/assets/nvidia-inception-program-badge.svg" alt="NVIDIA Inception Program Member" height="54" />
  </a>
</p>

**Inception Engine Systems LLC** ([`inceptionengine.systems`](https://inceptionengine.systems)) is a New York systems engineering and software infrastructure studio — and a member of the **NVIDIA Inception Program** — building clean-room developer utilities, deterministic AI protocol verification SDKs, CAD/geometry parsers, and zero-login browser micro-apps born directly from real engineering solves.

Every public project runs locally with **zero telemetry**, **zero mandatory third-party runtime dependencies** on its core path, and **automated verification suites** in CI.

---

### Shipped Tools & Zero-Setup Browser Workbenches

| Project | Interactive Browser Micro-App | License | What It Solves |
| :--- | :--- | :---: | :--- |
| **[`mcp-capsules`](https://github.com/Inception-Engine-Systems/mcp-capsules)** | **[Protocol Workbench →](https://inception-engine-systems.github.io/mcp-capsules/)** · **[SEP Spec](https://github.com/Inception-Engine-Systems/mcp-capsules/blob/main/specs/SEP-CAPSULES-DAGS-CLAIMCHECK.md)** | `Apache-2.0` | Zero-dependency Python & TypeScript SDKs for compiled MCP Capability Capsules (~80% schema compression), Kahn parallel-wave DAGs with Saga rollbacks, 4 KB Claim-Check handles, and 100-point purity linting. |
| **[`webmcp-guard`](https://github.com/Inception-Engine-Systems/webmcp-guard)** | **[Origin & Unicode Guard →](https://inception-engine-systems.github.io/webmcp-guard/)** · **[Essay](https://inception-engine-systems.github.io/webmcp-guard/article.html)** | `Apache-2.0` | Zero-dependency Python & Node ESM security guard stripping invisible Unicode/BiDi/Tag-block smuggling in `/.well-known/webmcp.json` and `navigator.modelContext`, enforcing cross-origin iframe opt-in and private-network origin shields. |
| **[`citadel-receipts`](https://github.com/Inception-Engine-Systems/citadel-receipts)** | **[Receipt Verifier →](https://inception-engine-systems.github.io/citadel-receipts/)** · **[JSON Schema](https://github.com/Inception-Engine-Systems/citadel-receipts/blob/main/specs/citadel-action-receipt.schema.json)** | `Apache-2.0` | Deterministic cryptographic AI agent action receipts (HMAC-SHA256 Merkle chain), HITL approval-precedence state machine, entity-boundary attestation, OpenTelemetry GenAI spans, and NIST SP 1800 NHI metadata. |
| **[`proofstack-48`](https://github.com/Inception-Engine-Systems/proofstack-48)** | **[Live Kernel Demo →](https://inception-engine-systems.github.io/proofstack-48/)** | `MIT` | Capability-sliced, zero-copy MCP execution kernel delivering `-84.6%` schema tokens, reverse-topological Saga rollbacks, and offline Ed25519 RFC 8785 Merkle proofs. |
| **[`ies-baseline`](https://github.com/Inception-Engine-Systems/ies-baseline)** | **[Browser Checkup →](https://inception-engine-systems.github.io/ies-baseline/)** · **[Marketplace Action](https://github.com/marketplace/actions/ies-baseline-security-scanner)** | `Apache-2.0` | Offline 5-pillar scanner for AI-era app routes, `.mcp.json` configs, local dev listeners, CI workflows, and post-quantum readiness (Dual-Lens Founder/Engineer report + SARIF Action). |
| **[`aegis-bot-shield`](https://github.com/Inception-Engine-Systems/aegis-bot-shield)** | **[Unicode X-Ray →](https://inception-engine-systems.github.io/aegis-bot-shield/)** · **[Marketplace Action](https://github.com/marketplace/actions/aegis-bot-shield-pr-and-prompt-gate)** | `Apache-2.0` | Sub-2ms prompt-smuggling & invisible-Unicode filter (`U+E0000..U+E007F`, bidi overrides), sliding-window retry detector, GitHub PR sybil/slop gate, and `<=300s` HMAC passports. |
| **[`dxf-acis`](https://github.com/Inception-Engine-Systems/dxf-acis)** | **[3D CAD Inspector →](https://inception-engine-systems.github.io/dxf-acis/)** · **[Marketplace Action](https://github.com/marketplace/actions/dxf-acis-3dsolid-manifold-verifier)** | `LGPL-2.1+` | Clean-room Python parser, watertight manifold mesher (`.glb` / `.stl` / `.obj`), and native FreeCAD `Part` B-Rep importer for Autodesk DXF `3DSOLID` and Spatial ACIS `.sat` / `.sab` solids. |
| **[`nocturne-loom`](https://github.com/Inception-Engine-Systems/nocturne-loom)** | **[Launch Teletext Studio →](https://inception-engine-systems.github.io/nocturne-loom/)** | `MIT` | 1980s World System Teletext (`40×24` mosaic framing + Hamming `8/4` forward error correction) rebuilt as a zero-login incident runbook and broadcast desk. |

---

### Quick Terminal Usage (Zero Clone Required)

```bash
# Lint an MCP tool schema or compile a capability capsule from any workspace
uvx --from git+https://github.com/Inception-Engine-Systems/mcp-capsules mcp-capsules lint --file tool.json

# Run an offline 5-pillar baseline scan on any local repository
uvx --from git+https://github.com/Inception-Engine-Systems/ies-baseline ies-baseline scan .

# Inspect DXF 3DSOLID / ACIS SAT & SAB payloads or convert to watertight GLB/STL
uvx --from git+https://github.com/Inception-Engine-Systems/dxf-acis dxf-acis inspect drawing.dxf
```

---

### How We Work

- **Instant Browser Verification:** Flagship tools pair their CLI/library with a 100% client-side GitHub Pages micro-app so engineers can inspect configs, payloads, or geometry in one click without uploading data to a server.
- **Clean-Room Provenance:** Explicit SPDX open-source licensing (`Apache-2.0`, `MIT`, `LGPL-2.1-or-later`), pinned GitHub Actions (`SHA-256` commit pins), and deterministic unit tests on every release.
- **Privacy by Architecture:** Tools execute inside your own terminal, CI runner, edge worker, or browser tab — never phoning home.

---

**Links:** [inceptionengine.systems](https://inceptionengine.systems) · [LinkedIn](https://www.linkedin.com/in/inception-engine-systems) · [Engineering Field Notes (`@jaharoni`)](https://medium.com/@jaharoni) · [Justin Aharoni (`justinaharoni.com`)](https://justinaharoni.com) · [`@jaharoni` on GitHub](https://github.com/jaharoni) · [Security Policy](https://github.com/Inception-Engine-Systems/.github/blob/main/SECURITY.md) · [Contributing](https://github.com/Inception-Engine-Systems/.github/blob/main/CONTRIBUTING.md)
