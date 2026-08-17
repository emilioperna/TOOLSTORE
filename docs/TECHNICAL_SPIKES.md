# TOOLSTORE — Technical Spike Evidence

**Status:** Phase 0.3 technical-spike evidence. **Non-normative.**

This document preserves the empirical findings of the Phase 0.3 technical spikes after their
disposable code was deleted. It records what was measured and what was concluded. It is **not** an
architecture specification and **not** an ADR.

Architectural decisions become normative only through the later specification, ADR and freeze
process required by project governance. Nothing here is binding on implementation by virtue of
appearing in this file.

Where this document conflicts with [INVARIANTS.md](INVARIANTS.md), **INVARIANTS.md governs**.

Every result below describes **the environment that was tested** on the date stated. Results must
not be generalized beyond that evidence.

---

## S1 — TUF

**Question.** Determine the simplest secure TUF approach for TOOLSTORE v1.

### What was tested

Tested 2026-08-17 against `tough` 0.24.0, using a minimal TUF repository containing the Root,
Targets, Snapshot and Timestamp roles. Exercised over local filesystem and HTTP transport, and
against a real GitHub-hosted static HTTPS repository. Scenarios covered tampering with target bytes
and with signed metadata, metadata expiry, version rollback, missing and unreachable metadata, and
basic `consistent_snapshot=true` compatibility.

### Findings

- **`tough` is the preferred Rust candidate. It is NOT an approved production dependency.**
  Production adoption requires explicit review under **A28**.
- `rust-tuf` remains an alternative. The preference for `tough` is a judgment about integration and
  API maturity — **not** an **A05** compliance distinction. Both are third-party implementations.
- **Every trusted registry object should be a direct TUF target for the MVP.**
- A subordinate digest/index indirection ("Model B") was **rejected as premature optimization** for
  the MVP. It may be reconsidered only if measured registry scale justifies it.
- **GitHub static HTTPS was demonstrated as a viable transport.**
- **GitHub is transport only and is never the cryptographic trust root** (**A16**).
- **Persistent TUF client metadata state across TOOLSTORE restarts is required** for rollback
  protection. In the spike, a v1 repository presented after the client had already trusted v2 was
  rejected with persisted state, while that same v1 repository loaded with a fresh datastore.
- **Target bytes are verified when consumed.** Successfully loading metadata does **not** mean any
  target's bytes have been verified.
- The spike observed that transport and integrity failures can share a coarse outer fetch error.
  Later Core error mapping therefore needs to preserve a distinction between offline/transport
  failures and integrity/tampering conditions.
- Keeping Snapshot offline is a **provisional recommendation only**.
- `consistent_snapshot=true` basic repository and client compatibility was demonstrated, including
  version- and digest-prefixed paths. **Its complete failure matrix was not tested**, and
  `true`/`false` remains unresolved.

### Deliberately unresolved

Final TUF dependency approval and version; metadata expiry values; key counts and signature
thresholds; Snapshot custody; production key storage, rotation and recovery; the final
`consistent_snapshot` choice; the exact registry schema; and whether the core API is async-native or
wraps an async library.

### Disposition

All S1 disposable code, fixtures and generated keys were **deleted** after the experiment. None of
it is production or reference code.

---

## S2 — Windows activation

**Question.** Determine the simplest robust Windows activation strategy for switching an application
between versions while preserving standalone execution and allowing the old version to keep running.

### Test environment

Tested 2026-08-17. Windows 11 build 26100; NTFS; same-volume paths; **non-Administrator**; Developer
Mode off; Defender real-time protection enabled.

### Candidates compared

- **A** — stable `current` directory junction.
- **B** — directory rename/swap.
- **C** — direct version path plus shortcut rewrite.

### Findings

- **Candidate A won.**
- **Candidate B is rejected for the Windows MVP**: renaming the active directory was **blocked while
  the old executable was running**.
- Candidate C worked, but created multiple mutable sources of truth and shortcut churn on every
  update.
- **Candidate A keeps version directories versioned and unchanged during activation**, while
  **`current` is the single mutable junction** pointing at the active version.
- **Activation succeeded while v1 remained running.**
- **The old v1 process remained alive**, and **new launches resolved to v2**.
- **Cleanup of an old running version must be deferrable** — a running executable image can prevent
  directory deletion.
- **Deleting the junction and deleting its target are distinct operations.** In the spike, removing
  the junction left the target version directory intact. Later A08 ownership/deletion design needs
  to distinguish removing the reparse point from traversing or deleting its target.
- **No Administrator privileges were required** in the tested environment.
- **A junction can be created pointing at missing or incomplete content.** Validation is therefore
  **required before activation**.

### Preferred pointer-replacement primitive (candidate for later ADR-008)

```
SetFileInformationByHandle
  + FileRenameInfoEx
  + FILE_RENAME_FLAG_REPLACE_IF_EXISTS
  + FILE_RENAME_FLAG_POSIX_SEMANTICS
```

The successful test observed **zero missing-`current` samples** during the replacement.

This is **empirical evidence only**. **Power-loss crash atomicity was NOT demonstrated and must not
be claimed.**

### Activation success versus commit

**Filesystem activation succeeds when `current` resolves to the fully validated intended version.**

That observation is **not** the definition of the future journal's COMMITTED state, and must not be
treated as identical to it. The recovery principle is unchanged:

- before activation commit → **rollback**;
- at or after committed → **roll forward**.

### Deliberately unresolved

Windows minimum supported version and filesystem compatibility floor; final on-disk layout and
naming; journal format and storage; ownership-marker design; cleanup retry policy; concurrency
implementation; Linux and macOS activation; the final launch-path or stub decision; and
previous-version retention policy.

### Disposition

All S2 code, build output, junctions and fixtures were **deleted** after the experiment. None of it
is production or reference code.

---

## Phase 0.3 boundaries

Phase 0.3 explicitly does **not**:

- create production code;
- approve any dependency;
- establish key-management policy;
- create ADR-008;
- create the `architecture-v1` tag;
- change any invariant A01–A32.

It provides **empirical input** for later protocol, specification, security and release decisions.
