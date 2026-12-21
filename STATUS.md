# SigmaOS-crypto — Status, Connections & AI Agent Development Rules

> **Last Inspected:** 2026-12-08 | **Component ID:** `sigmaos-crypto` | **License:** `GPL-3.0-or-later`

## 1. Current Working Status

- **Description:** Disk encryption management — LUKS status/info/open/close via cryptsetup+lsblk; luksFormat intentionally not exposed.
- **Working State:** **Implemented (Tests Missing/Unverified)**
- **Component Metadata:** Name `sigmaos-crypto` · Version `0.1.0` · Kind `system_tool` · Category `sigmaos`
- **Declared Maturity:** `Stable` | **Active Registry (`COMPONENTS-ACTIVE.toml`):** Yes
- **Test Evidence:** bash -n clean; usage paths verified
- **Next Milestone:** Tracked under `## What's next` below
- **Primary Language & Build:** `Shell / Config` (no build manifest)
- **Codebase Footprint:** 1 source file(s), 58 non-empty LOC, 0 dedicated test file(s), Unit/Inline Tests: No
- **CI Workflows:** `ci.yml`
- **Git State:** Branch `main` · Remote `https://github.com/AaryanSinghChauhan09/SigmaOS-crypto.git` · Last Commit: `af569c3 (2026-12-07) docs: add wiki/Home.md staging page` · Dirty Paths: 2

## 2. Connection Status (SigmaOS Fleet Interconnectivity)

- **Provides:** `encryption_management`
- **Consolidation / Suite Status:** Standalone (not part of a consolidated suite in `CONSOLIDATION.toml`)
- **Fleet Control Plane (`SigmaOS`):** `tools-sigmaos.sh` Present · `AGENTS.md` Present · `COMPONENTS.toml` Registered
- **GitHub Wiki Staging (`wiki/`):** Present & Clean
- **Reverse Dependents (0):** None
- **Declared Dependencies (1, 0 unresolved):**
- `SigmaOS-system` -> Resolved to sibling `SigmaOS-system` (Maturity: `Implemented`, LOC: 535)

## 3. AI Agent Rules for Future Development

### 3.1 Core SigmaOS Engineering Rules (Mandatory)

- **No Demo & No Stub:** Every scaffold or placeholder must be upgraded to real, tested, production-ready code. Never leave `todo!()`, `unimplemented!()`, or dummy outputs.
- **SigmaOS Identity Only:** Shipped code, comments, UI strings, and docs must carry SigmaOS identity only — never reference upstream/external project names in shipped code or UI.
- **Verification Gate:** Before marking any change done:
  - Run `bash -n` on every shell script and enforce `set -euo pipefail`.
- **Testing Standard (AAA + FIRST):** Write Fast, Isolated, Repeatable, Self-Validating, Timely tests using Arrange-Act-Assert, including deterministic failure-path tests.
- **Security & Git Hygiene:** Single `main` branch (feature branches only for tested work, merged after tests pass). Never commit secrets/keys/tokens; use env vars or SigmaOS secret manager. Maintain `GPL-3.0-or-later` licensing and SOLID/DRY/KISS/YAGNI principles.
- **Registry Sync:** Keep `COMPONENT.toml` truthful and run `make verify` in `SigmaOS` when changing `[contract]` `provides` or `depends_on`.

### 3.2 Domain-Specific Rules (Security, Auth, Access Control, Secrets & Audit)

Architectural and reliability patterns inspired by mature open-source components in this domain:

- **Comparable Open-Source Inspirations:** Linux-PAM & Polkit (pluggable auth & policy evaluation); HashiCorp Vault & age (secret leasing & modern encryption); AppArmor, bubblewrap & ClamAV (sandboxing & threat scanning).

- Fail closed on every policy, permission, signature, or credential check — never silently fall back to permissive mode.
- Never hardcode secrets, tokens, or keys; read from environment variables or the SigmaOS secret manager and zeroize after use.
- Use constant-time comparison for tokens/HMACs and append-only structured logging for security audit events.
- Write explicit negative/adversarial tests (privilege escalation, path traversal, expired/tampered tokens).

## 4. Future Development Plan (Open-Source Inspired Roadmap)

### 4.1 Immediate Actions (Stabilize & Verify)

- [ ] Add AAA + FIRST unit and failure-path tests so working state advances to `Implemented & Tested`.

### 4.2 Architecture & Feature Roadmap (Security, Auth, Access Control, Secrets & Audit)

1. Implement capability-based sandboxing, constant-time secret verification, and tamper-evident audit trails (Polkit/age/bubblewrap pattern).
2. Expand negative/adversarial test suites covering privilege escalation, path traversal, and malformed policy rules.
3. Integrate automated secret-scanning and dependency-vulnerability audits into every PR/CI run.

<!-- sigmaos-whats-next:begin -->

## What's next

- **Declared maturity:** `Stable`
- **Test evidence:** bash -n clean; usage paths verified
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

<!-- sigmaos-whats-next:end -->
