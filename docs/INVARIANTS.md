# TOOLSTORE — Architecture Invariants

**Status:** Candidate normative source. Intended to be frozen at Phase 0 step 0.11 under the
`architecture-v1` tag, which does not exist yet.

These are the constitutional rules of TOOLSTORE. This file is the authority. Chat transcripts,
pasted blocks and summaries are not. Until `architecture-v1` exists, conflicts are resolved in
favour of this file in the canonical repository. Once created, the `architecture-v1` tag records
the Phase 0.11 frozen baseline; any later change remains subject to the invariant-change process
defined by this file.

Scope of the set: identifiers A01 through A32, each appearing exactly once.

Changing, adding or removing any entry requires a dedicated ADR and independent review.
Every entry must map to at least one named automated test before Phase 1 opens.

---

## Normative invariants

```text
A01  toolstore-core MUST NOT depend on Tauri.
     Enforced by a CI check on the dependency tree, not by convention.

A02  React MUST NOT perform privileged filesystem operations.

A03  The frontend MUST NOT supply filesystem paths or URLs to privileged commands.
     Only opaque, registry-resolvable identifiers and closed enums cross the IPC boundary.

A04  ToolStore MUST NOT execute any package-provided install/update/uninstall script,
     ever, under any flag, for any trust level.

A05  Cryptographic primitives and TUF MUST NOT be hand-written.

A06  Applications MUST remain independently executable without ToolStore.

A07  Every mutating package operation MUST be journaled and recoverable.

A08  Every filesystem deletion MUST verify ToolStore ownership via marker plus
     canonicalized path containment under a ToolStore-managed root.

A09  PID MUST NOT be persisted as application identity.

A10  Remote HTML/JavaScript MUST NOT be executed.
     Registry data is data — never a path, command, template, or markup.

A11  Protocol-breaking changes require an ADR.

A12  Security-critical behavior requires automated tests.
     Security tests MUST NOT be weakened or removed by an implementation task.

A13  Release, signing and recovery knowledge MUST live in the repository.

A14  ToolStore v1 distributes Official applications only.

A15  app_id is always namespaced publisher_id/app_slug.
     The namespace appears in every relevant on-disk, storage and trust path.
     Both segments obey the frozen identifier rules.

A16  The trust chain MUST be verifiable without contacting GitHub.
     GitHub-issued evidence (attestations, immutable releases) is supplementary only.

A17  No mandatory telemetry.
     Browsing the catalog MUST NOT emit per-app network requests to third parties.

A18  Installed applications MUST NOT require a ToolStore runtime.

A19  Trust level is asserted only by signed registry metadata, never by the app manifest.

A20  Every trusted object MUST be cryptographically reachable from the trusted TUF root.
     The protocol MUST remain transport-independent.
     Objects are NOT required to be direct TUF targets; S1 decides the simplest secure
     chain per object class (registry index, app manifest, artifacts, icons, screenshots).

A21  Clients MUST ignore unknown fields. Any field with security meaning MUST be required.

A22  Artifacts are bound to (app_id, version, target). A valid artifact for one
     MUST NOT be usable for another.

A23  Entrypoints are relative paths that MUST canonicalize inside the install root,
     verified after extraction and before activation.

A24  Staging MUST occur on the same volume as the install root.
     Activation MUST satisfy the atomicity properties established by ADR-008 after S2.

A25  Exactly one process may mutate a ToolStore root at a time.

A26  Blobs are immutable and are never executed from the cache.

A27  Extraction limits derive from signed artifact metadata plus absolute ceilings.

A28  No dependency enters the workspace without human approval.
     Lockfiles are committed.
     cargo-deny and cargo-audit gate CI.
     toolstore-core MUST use #![forbid(unsafe_code)].
     No unsafe exception is pre-authorized.
     Any future change requires a dedicated ADR, independent review and minimal isolation.

A29  Apps have no dependencies on other apps. The manifest MUST NOT express them.

A30  Manifest-derived strings MUST be escaped and length-bounded before entering any OS
     integration artifact (.lnk, .desktop, plist, registry key).

A31  Expired or unreachable registry metadata MUST fail closed for install and update,
     MUST be surfaced to the user, and MUST NOT prevent launching installed apps offline.

A32  Withdrawal is supported at both version and app scope.
     A withdrawn release MUST NOT be newly installed.
     The signed reason MUST be surfaced.
     A safe replacement/update/rollback SHOULD be recommended when available.
     Withdrawal MUST NOT remotely disable already-installed standalone applications in v1.
```

---

## Integrity check

An invariant heading is a line matching `^A[0-9][0-9]  ` inside the normative block.

The set is well-formed if and only if: exactly 32 headings exist, they are the contiguous
sequence A01 through A32, and no identifier appears more than once.

This check should be run in CI once the repository has a workflow.
