# TOOLSTORE — Vision

## Mission

TOOLSTORE is an open protocol, a headless Rust engine, and a reference desktop client for
discovering, verifying, installing, updating and removing small desktop tools.

## The problem

Installing a small desktop utility today usually means one of the following:

- downloading an executable from a page and trusting it because the page looked legitimate;
- running an installer that executes arbitrary setup scripts with the user's privileges;
- accepting a bundled updater, telemetry agent, or account requirement in exchange for updates;
- having no reliable way to remove the software completely afterwards.

There is rarely a machine-checkable answer to three basic questions: *where did this come from*,
*who maintains it*, and *what will it do to my machine*.

Package managers solve parts of this for developers. TOOLSTORE aims at the ordinary desktop user
installing an image converter or a PDF merger, and treats the answers to those three questions as
the product rather than as documentation.

## Product principles

- **No account.** Using TOOLSTORE never requires registration or sign-in.
- **No telemetry or analytics.** TOOLSTORE v1 does not collect or transmit usage telemetry,
  analytics, persistent user identifiers, or tracking data. Diagnostics are generated locally
  and exported only when explicitly requested by the user.
- **No arbitrary scripts.** TOOLSTORE never executes package-provided install, update or uninstall
  scripts. Installation is download, verify, stage, validate, activate.
- **Applications stay standalone.** An application installed through TOOLSTORE runs without
  TOOLSTORE, and keeps running if TOOLSTORE is uninstalled.
- **Verifiable distribution.** Trust derives from signed metadata and content digests, not from the
  server that delivered the bytes.
- **Recoverable operations.** Every mutating package operation is journaled so that an interrupted
  install leaves either the old working version or the new one, never a mixture.
- **Transparent capabilities.** Each application declares what it needs — network, microphone,
  camera, clipboard, background execution — and TOOLSTORE shows those declarations before install.
- **Small surface.** TOOLSTORE manages distribution. It is not an operating system, a runtime, or a
  sandbox.

## A note on what "verifiable" does and does not mean

TOOLSTORE distinguishes two different kinds of statement, and the interface is required to keep them
visually distinct:

| Kind | Example | Basis |
|---|---|---|
| **Verified** | the package digest matches the signed metadata; the signature chain is valid | cryptography |
| **Declared** | the application states it requires no network access | the publisher's assertion |

A declared property is a claim by the publisher, checked against first-party applications by review
and testing, not enforced by the operating system. TOOLSTORE does not promise a universal sandbox,
because the target platforms do not universally provide one.

This distinction is deliberate. Presenting an unverified declaration as a cryptographic guarantee
would be the most damaging thing this project could do.

## Protocol and reference implementation

TOOLSTORE is two separable things.

**The ToolStore Protocol** defines application identity, metadata, versioning, artifact
descriptors, registry semantics, trust levels, capability and privacy declarations, storage
conventions, and the install/update/uninstall lifecycle. It does not define an application's user
interface, language, framework, internal storage, or business logic.

**TOOLSTORE Desktop** is the reference implementation of that protocol: a Rust core
(`toolstore-core`) that performs all privileged work and runs headless, a Tauri adapter, and a
React interface.

The separation is the point. `toolstore-core` must never depend on Tauri, so that the protocol can
be implemented by other clients, tested without a GUI, and exercised by a conformance test kit.
An independent, compatible implementation by someone else would be a success for this project, not
a threat to it.

## Scope of v1

TOOLSTORE 1.0 is complete when a user can, on a supported platform:

install the store, load a signed registry, browse and search a catalog, inspect an application's
provenance and declarations, download an artifact with resumable transfer, verify it, install it,
launch it as a standalone application, detect and apply an update, roll back, recover correctly
from a crash during any mutating phase, uninstall, purge application data, and update the store
itself.

v1 distributes **Official** applications only — those published by the ToolStore Project. The
protocol reserves **Verified** and **Community** trust levels, but neither is used or accepted in
v1.

### Platform support

| Platform | Tier | Status |
|---|---|---|
| Windows | 1 | Primary development and release target. No release exists yet. |
| Linux | 2 | Architectural support target. CI support is planned, not operational today. |
| macOS | 3 | In scope for the planned protocol and package architecture; the package specification is not written yet. A signed and notarized public release remains conditional on the required Apple prerequisites — see [CODE_SIGNING_POLICY.md](CODE_SIGNING_POLICY.md). |

macOS remains part of the planned protocol and package architecture regardless of tier. Tier
reflects release readiness, not architectural exclusion, and macOS constraints must not distort the
protocol or block Windows and Linux work.

## Non-goals

TOOLSTORE v1 deliberately does not include:

- user accounts, profiles, ratings, reviews, comments, or any social surface;
- advertising, sponsored placement, or third-party tracking;
- a community marketplace or third-party publisher onboarding;
- multiple registries, mirrors, or peer-to-peer distribution;
- a public command-line interface;
- a plugin system for the store itself;
- delta or binary-patch updates;
- dependency resolution between applications — applications are standalone and cannot depend on
  each other;
- enforcement of declared capabilities through sandboxing;
- any blockchain, token, or distributed-ledger mechanism;
- a required cloud backend of any kind.

Some of these may be revisited after 1.0. They are recorded here so that their absence is
understood as a decision rather than an omission.

## Governing documents

The architectural rules that constrain all of the above are recorded in
[INVARIANTS.md](INVARIANTS.md), the current architectural authority and candidate normative source.
Where this document and the invariants disagree, the invariants win.

Phase 0.11 is intended to freeze the reviewed baseline under the `architecture-v1` tag. That tag
does not exist yet.
