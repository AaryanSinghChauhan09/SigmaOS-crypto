# SigmaOS-crypto

Disk encryption management — LUKS status/info/open/close via cryptsetup+lsblk; luksFormat intentionally not exposed.

## Overview

`SigmaOS-crypto` — Disk encryption management — LUKS status/info/open/close via cryptsetup+lsblk; luksFormat intentionally not exposed. It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
