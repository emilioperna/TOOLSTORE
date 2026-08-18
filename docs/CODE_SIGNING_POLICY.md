# TOOLSTORE — Code Signing Policy

This document defines how TOOLSTORE treats code signing: which distinct signing domains exist, what
each one is for, and which rules bind them.

It describes **policy and intended architecture**. TOOLSTORE is pre-release, and **no production
signing infrastructure is in operation**. Nothing here should be read as describing a pipeline that
runs today.

## How to read this document

Statements are of three kinds, and they are never interchangeable:

- **current fact** — true of the project today;
- **policy** — a rule TOOLSTORE has adopted, binding when the corresponding machinery exists;
- **future implementation** — machinery that a later phase will establish.

Where something does not exist, this document says so.

## Scope

[docs/INVARIANTS.md](INVARIANTS.md) is the normative architectural source. Where this document
restates an invariant, the invariant text governs.

This file owns the **separation of signing domains** and the **policy** that applies to each.

It deliberately does **not** own, and must not be extended to define:

- private-key storage locations, custody or authorization;
- secret names, CI configuration, or signing-service credentials;
- HSM or vendor selection;
- backup, recovery codes, or key ceremony;
- rotation intervals, TUF expiry values, or signing thresholds;
- operational emergency-revocation procedure.

Those belong to `docs/KEY_MANAGEMENT.md` (planned for Phase 0.8, not yet written) and
`docs/RELEASE.md` (planned later in Phase 0, not yet written). Neither file exists at the time of
writing.

Key custody is assigned by neither this document nor
[GOVERNANCE.md](../GOVERNANCE.md) — GOVERNANCE.md gives the Security Maintainer oversight of
security requirements around signing once such systems exist, which is not possession of keys.

## The three signing domains

TOOLSTORE has three independent signing domains. They protect different things, use different
mechanisms, and are at different stages of definition.

| Domain | Protects | Trust mechanism | Current state |
|---|---|---|---|
| **1. OS executable signing** | Executable identity and platform trust for the TOOLSTORE client itself | Windows Authenticode; macOS Developer ID and notarization | Planned. Not operational on any platform. |
| **2. TOOLSTORE self-updater** | Authenticity of the TOOLSTORE self-update payload | Tauri updater signature | Planned. No production key exists. |
| **3. Registry and app metadata** | Trust in the TOOLSTORE catalog, app metadata and artifacts | TUF | Architecture partly defined by the invariants. No operational hierarchy established. |

### Separation is policy

These domains are separate, and TOOLSTORE treats that separation as binding:

- **No key is shared between domains.** An OS code-signing certificate, the updater signing key and
  any TUF key are distinct keys serving distinct purposes.
- **Compromise in one domain does not confer authority in another.** Possession of the Windows
  signing arrangement does not permit issuing an update payload; possession of the updater key does
  not permit signing registry metadata; possession of a TUF key does not permit producing a
  platform-signed executable.
- **Verification in one domain does not substitute for another.** A validly Authenticode-signed
  TOOLSTORE binary says nothing about whether a registry object is trustworthy, and vice versa.

This section states separation as **policy**. The technical mechanisms that will enforce and isolate
custody are defined by `docs/KEY_MANAGEMENT.md` in Phase 0.8, not here. This document does not claim
isolation mechanisms that have not yet been designed.

---

## Domain 1 — OS executable signing

This domain concerns the TOOLSTORE client binaries themselves, and platform-level trust decisions
made by the operating system — SmartScreen reputation, Gatekeeper, and comparable mechanisms.

It does **not** concern registry trust, app metadata, or the self-updater.

### What this domain covers, and what it does not

This Phase 0.2 policy defines **project-controlled OS signing for the TOOLSTORE client**. It does
not define OS-signing requirements for the applications TOOLSTORE distributes.

To be explicit, because the distinction is easy to lose:

- **Registry and application trust remains Domain 3.** An operating-system signature on an
  application binary is a platform-level statement. It is not a registry trust decision.
- **An external publisher's OS signature MUST NOT by itself confer Official, Verified, or any other
  TOOLSTORE registry trust.** Trust level is asserted only by signed registry metadata (A19), and no
  OS signature substitutes for that.
- Future OS-signing requirements for first-party and third-party applications belong to the
  application publication and release policy and to the Registry and App specifications — not to
  this file.

The publisher-admission model is deliberately not designed here.

### Windows (Tier 1)

Windows is the primary development and release target
([docs/VISION.md](VISION.md)).

**Current fact: TOOLSTORE does not currently have an operational Windows release-signing pipeline.**
No Windows code-signing certificate or provider arrangement is currently documented or operational
as a TOOLSTORE project asset, and no TOOLSTORE release exists to sign.

**Policy: stable Windows releases should be signed.** Shipping unsigned stable Windows binaries is
not the intended end state — it degrades the user's ability to answer "where did this come from",
which is the point of the project.

#### Preferred route: SignPath Foundation

If TOOLSTORE becomes eligible, the preferred zero-budget route for Windows code signing is the
**SignPath Foundation** open-source code-signing programme.

What is true today:

- SignPath Foundation currently provides free code signing for qualifying open-source projects.
- **Eligibility is not automatic**, and approval is a separate future event.
- The programme expects the project to already be released in the form that is to be signed, and to
  satisfy the Foundation's then-current conditions for open-source projects.
- **SignPath Foundation approval has not been established or documented for TOOLSTORE.**

Consequently:

- **SignPath is not a prerequisite for Phase 1.** Development does not wait on it, and no
  architectural decision may depend on TOOLSTORE being accepted.
- Nothing here asserts that TOOLSTORE currently satisfies the Foundation's conditions, or that it
  would be accepted if it applied.

The sequence TOOLSTORE intends to follow:

1. develop TOOLSTORE to the point where a real release candidate can be produced;
2. establish the release and supply-chain controls the project requires of itself;
3. produce an eligible public release or release candidate when the project is ready;
4. re-check SignPath Foundation's current requirements and apply if appropriate;
5. use that route only if accepted and still appropriate.

**External conditions are not frozen into this repository.** SignPath Foundation's eligibility
terms are set and changed by SignPath, not by TOOLSTORE, and the summary above may be out of date by
the time it matters. **The official external requirements MUST be re-verified against SignPath's own
current documentation at the time of application.** This document does not reproduce that policy and
must not be treated as a substitute for it.

#### SignPath trust boundary

If TOOLSTORE eventually signs Windows binaries under a SignPath Foundation certificate, the precise
nature of that arrangement matters:

- The certificate belongs to the Foundation's programme and is **provider-operated**. TOOLSTORE
  would **not** hold or control that private key, and this document does not imply otherwise.
- It establishes **platform-level identity for a Windows executable**. That is all it establishes.
- **It is not the TOOLSTORE TUF trust root, and must never become one.** No part of the protocol may
  derive registry or artifact trust from an OS code-signing certificate, whoever operates it.

A provider-operated OS signing arrangement is therefore an external dependency of Windows
distribution — not a component of the TOOLSTORE trust chain.

#### Fallbacks

If the preferred route is unavailable or no longer appropriate, these categories remain open. **No
provider is selected today**, and selecting one is a future decision:

- another reputable code-signing service or certificate authority;
- a project-controlled commercial certificate, if the cost is justified at that point;
- unsigned builds for development and pre-release only, **clearly labelled as unsigned**.

The third option is acceptable for development and pre-release artifacts. It is **not** the intended
final state for stable Windows distribution.

### macOS (Tier 3)

macOS is in scope for the planned protocol and package architecture and is **Tier 3** for release
readiness ([docs/VISION.md](VISION.md)). The package specification is not yet written. Tier
reflects release readiness, not architectural exclusion.

**Platform requirement:** public direct distribution of signed and notarized macOS builds requires
the appropriate Apple developer membership, a Developer ID certificate, and the notarization
workflow. That is Apple's requirement, not a TOOLSTORE choice.

**Current fact: TOOLSTORE does not currently have an operational macOS Developer ID or notarization
pipeline.** No Apple developer membership, Developer ID certificate or notarization workflow has
been established as a TOOLSTORE project asset.

This document makes **no statement about any individual's personal accounts, memberships or
certificates**. The question it answers is what TOOLSTORE as a project has established, and the
answer is nothing.

**macOS signing MUST NOT block Windows or Linux development, and MUST NOT gate Phase 1.** A signed
and notarized public macOS release is conditional on the required Apple prerequisites becoming
available to the project. Until then, macOS remains architecturally supported and
release-conditional.

The eventual notarization and CI workflow is deliberately not specified here.

### Linux (Tier 2)

Linux does not impose an equivalent platform-level executable signing requirement, and TOOLSTORE
does not adopt one by analogy. Trust in registry-distributed application artifacts on Linux derives
from Domain 3, as on the other platforms; trust in the TOOLSTORE client's own self-update payload
remains Domain 2, on Linux as everywhere else. Distribution-format signing, where a future packaging
format calls for it, is a packaging question for `docs/RELEASE.md` rather than a trust-chain
question for this file.

---

## Domain 2 — TOOLSTORE self-updater signing

TOOLSTORE updates itself. The Tauri updater mechanism verifies an update payload against an updater
signing key before applying it, which makes this a **high-impact, independent signing domain**:
compromise of this domain could authorize malicious TOOLSTORE self-update payloads to clients that
receive and accept them.

**This key MUST NOT be conflated with any other.** It is not the Windows Authenticode certificate,
not the macOS Developer ID certificate, and not a TUF key. It authenticates TOOLSTORE application
updates delivered through the updater mechanism, and nothing else.

**Current fact: no production Tauri updater signing key has been provisioned or documented as an
operational TOOLSTORE project asset.**

Policy:

- **No updater key is generated during Phase 0.2.** Generating one before custody, storage,
  authorization, backup, rotation and recovery are defined would create a liability rather than a
  control.
- **Private signing key material MUST NOT be committed to the public TOOLSTORE source repository.**
  This is a security boundary, not a storage design. `docs/KEY_MANAGEMENT.md` will define where and
  how each domain's private signing material is actually stored and protected.
- Generation, storage, authorization, backup, rotation and recovery are deferred to
  `docs/KEY_MANAGEMENT.md`, planned for Phase 0.8 and not yet written. Whether future signing
  material is offline, hardware-backed, service-held, encrypted at rest, or CI-managed is **not**
  decided here.

---

## Domain 3 — TUF metadata signing

TUF is the trust domain for TOOLSTORE registry metadata: the catalog, application metadata, and the
artifacts reachable from it. In v1 the registry distributes Official applications only
(A14).

The invariants already bind this domain:

- **A20** — every trusted object MUST be cryptographically reachable from the trusted TUF root, and
  the protocol MUST remain transport-independent. A20 also records that objects are not required to
  be direct TUF targets, and that **S1 decides the simplest secure chain per object class**
  (registry index, app manifest, artifacts, icons, screenshots).
- **A16** — the trust chain MUST be verifiable **without contacting GitHub**. GitHub-issued evidence
  such as attestations and immutable releases is **supplementary only**. GitHub is transport, not
  the trust root.
- **A19** — trust level is asserted only by signed registry metadata, never by the app manifest.
- **A05** — cryptographic primitives and TUF MUST NOT be hand-written. TOOLSTORE uses vetted,
  maintained implementations.

**Current fact: no production TUF key hierarchy has been established or documented as an operational
TOOLSTORE project asset.**

### Role baseline

The following role separation is adopted as architectural intent:

| TUF role | Intended posture |
|---|---|
| Root | Offline |
| Targets | Offline |
| Timestamp | Online / automated |
| Snapshot | **Unresolved.** Custody is an open question, decided later. |

### Deliberately not decided here

The following are **not** frozen by this document, and any figure appearing elsewhere should be
treated as illustration rather than policy until it is settled:

- key counts per role;
- signature thresholds;
- metadata expiry durations;
- Snapshot custody;
- hardware or storage mechanism;
- backup mechanism;
- recovery ceremony.

S1 has since evaluated the TUF approach and deliberately left the items listed above unresolved
where they fell to later work. Final custody, threshold, expiry and recovery decisions remain owned
by the later key-management and release work — `docs/KEY_MANAGEMENT.md` in Phase 0.8, as already
planned. See [docs/TECHNICAL_SPIKES.md](TECHNICAL_SPIKES.md) for the S1 evidence.

### Withdrawal is not key revocation

A32 supports withdrawal at both version and app scope, with the signed reason surfaced to the user.
Withdrawal is a protocol-level statement about a release. **It is distinct from revoking a signing
key.** Either may be needed without the other, and neither substitutes for the other. Operational
revocation procedure is out of scope here.

---

## Release and signing principles

These are policy. They bind the release process once one exists; **no release process exists today.**

- **Production release artifacts must come from the documented release process** once that process
  exists. Artifacts built ad hoc are not release artifacts.
- **Signing applies only to artifacts whose provenance is established by the release process.**
  Signing an artifact of unclear origin transfers trust to something unverified.
- **Signing authority must be narrowly scoped** — to the artifacts of a specific release, and to the
  domain concerned, never broader than the task requires.
- **Signing failures fail closed.** A failed or skipped signing step must stop the release. It must
  never silently produce an artifact that is represented, published, or documented as signed.
- **Signatures are not a substitute** for tests, provenance, TUF, or artifact verification. A valid
  signature authenticates the signer and artifact integrity within the relevant signing system; it
  does not establish that the artifact is correct, safe, or trustworthy for another signing domain.
- **Release and signing knowledge lives in the repository**, as required by **A13**.

TOOLSTORE makes **no claim** that reproducible builds, a SLSA level, an SBOM pipeline, or build
attestations are operational. None of them exists today. Any of them may become a requirement later,
in the documents that own release engineering.

## Suspected compromise

Suspected compromise of a signing key, a signing service, or any credential controlling one is
**security-sensitive**.

- Report it through [SECURITY.md](../SECURITY.md), which remains the project's reporting policy.
  **Do not open a public issue describing it.**
- Handling, containment and recovery follow the procedures established by `docs/KEY_MANAGEMENT.md`
  in Phase 0.8. **Those procedures do not exist yet**, and this document does not improvise them.

This file is not an incident-response document and must not be extended into one.

## Related documents

| Document | Owns | Status |
|---|---|---|
| [docs/INVARIANTS.md](INVARIANTS.md) | Binding architectural constraints | Exists; current architectural authority / candidate normative source — freeze pending Phase 0.11 |
| [GOVERNANCE.md](../GOVERNANCE.md) | Roles, decision authority, review requirements | Exists |
| [SECURITY.md](../SECURITY.md) | Vulnerability reporting | Exists |
| [docs/VISION.md](VISION.md) | Scope, platform tiers | Exists |
| `docs/KEY_MANAGEMENT.md` | Key custody, authorization, rotation, recovery | Planned, Phase 0.8 — does not exist |
| `docs/RELEASE.md` | Release procedure and packaging | Planned — does not exist |
