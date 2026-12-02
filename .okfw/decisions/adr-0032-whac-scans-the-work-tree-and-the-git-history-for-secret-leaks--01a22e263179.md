---
x-okfw-id: "01a22e26-3179-7e27-ad78-9a55d4d608af"
title: "ADR-0032: whac scans the work tree and the git history for secret leaks"
type: "ADR"
tags:
  - "adr"
  - "security"
  - "gates"
x-okfw-created: "2026-11-30T14:29:44-06:00"
x-okfw-timestamp: "2026-11-30T14:29:44-06:00"
description: "zmake leaks runs whac on the work tree and on each commit, and .whac/allowlist.cue holds one reviewed fingerprint for each false positive."
---

# ADR-0032: whac scans the work tree and the git history for secret leaks

**Status:** Accepted
**Date:** 2026-11-30
**Source:** The request of the user. ADR-0035 of `sshadowforge` and ADR-0021 of `slsa-provenance-writer` make the same decision.

## Context
No gate of this repository looked for a key, a token or a password in the files or in the history. whac-a-leak (`whac`) is the secret scanner of infrashift.

On 2026-11-30 the first scan of the work tree and of each commit found no finding.

## Decision
- `zmake leaks` runs `whac scan .` and `whac scan --git .`. The second command reads each commit of the history.
- `zmake check` runs the gate.
- A false positive goes into `.whac/allowlist.cue` with its `whac1:` fingerprint and a reason. `whac allow add` writes it.
- Rotate a real secret and remove it from the history. Do not allowlist it.

## Consequences
- A secret in a file that git tracks or does not ignore fails the gate.
- `whac` must be on `PATH`.
- The Linux job of CI downloads `whac` 0.2.0 from the release of whac-a-leak and checks its pinned SHA-256. The job fetches the whole git history, so `whac scan --git .` reads each commit.

## Alternatives considered
- **An allowlist by path.** Rejected: it hides each future secret in that file too.
- **The work tree only.** Rejected: a secret that a later commit removes stays in the history.
