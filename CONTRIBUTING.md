# Contributing to TOOLSTORE

Thank you for your interest in TOOLSTORE. Please read this file before opening an issue or a pull
request — the project is at an early stage, and what is useful right now is narrower than it will be
later.

## Project status — read this first

TOOLSTORE is in **Phase 0**. The work in progress is establishing architecture, not implementing it.

The repository currently contains documentation and project policy. It does **not** yet contain:

- a Rust workspace;
- a Tauri application;
- a React frontend;
- a package engine;
- a public CLI;
- a CI pipeline for any of the above;
- a released version.

**Consequence:** this file deliberately contains no build, test, lint or setup commands. There is
nothing to build yet, and documenting commands that do not work would be worse than documenting
none. When the workspace lands, its commands will be documented here and enforced in CI. Until then,
treat any TOOLSTORE build instruction you encounter elsewhere as unverified.

TOOLSTORE also has **one maintainer** ([MAINTAINERS.md](MAINTAINERS.md)). Review capacity is
limited and response times vary.

## Language

**English is the canonical language of this project.** That applies to:

- source code and identifiers;
- code comments, where comments are needed;
- documentation;
- commit messages;
- issues;
- pull requests;
- ADRs;
- public technical discussion.

This is a rule about the project's artifacts of record, not about conversation. Informal discussion
in any other language is fine. Anything that lands in the repository, or that forms part of the
public technical record, is written in English.

## Code of Conduct

Participation in this project is governed by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). It applies to
issues, pull requests, reviews and every other project space.

## Security vulnerabilities

**Do not report vulnerabilities through issues, pull requests, or any other public contribution
channel.** That includes reproduction steps, proof-of-concept code, logs and stack traces.

[SECURITY.md](SECURITY.md) defines the reporting channel and the disclosure process. Use it. It is
the only place that procedure is specified — this file does not restate it.

## Licensing and the DCO

TOOLSTORE is licensed under the Apache License 2.0 (see [LICENSE](LICENSE)). Contributions are
submitted under the repository's Apache-2.0 licensing model.

There is **no CLA**. TOOLSTORE does not require copyright assignment. Contributors retain whatever
copyright rights they hold in their contributions.

Instead, this project uses the [Developer Certificate of Origin 1.1](https://developercertificate.org/).
Sign off each commit to certify that you have the right to submit it under the project's licence:

```
git commit -s
```

That appends a trailer with the identity from your Git configuration:

```
Signed-off-by: Your Name <your.email@example.com>
```

Use an identity that truthfully represents the person making the certification. The sign-off becomes
part of the project's public contribution record, so ensure the name and email you provide are ones
you are willing to publish.

There is no automated DCO check today, because there is no CI. The requirement applies regardless,
and sign-off MUST be verified during review.

### A defect in the bootstrap history

The repository's initial bootstrap history, up to and including commit
`f86d6c7cf59f4c950bf4d556eb32bb5e68ca4b67`, contains commits **without** `Signed-off-by` trailers.
That includes a commit made after this DCO policy was already present in the repository.

This is recorded plainly because concealing it would be worse than the defect:

- It is a **historical process defect**. It is **not** a precedent, and **not** an ongoing exemption
  for anyone.
- The published bootstrap history **will not be rewritten** solely to add DCO trailers. Rewriting
  already-published history carries its own costs, and the record above is the more honest remedy.
- **Beginning with the audit-remediation commit that records this correction, every new commit must
  carry a valid `Signed-off-by` trailer.**
- Until automated enforcement exists, that trailer must be **verified manually during review**.

No claim is made that the earlier commits were compliant. They were not.

## Architecture is binding

[docs/INVARIANTS.md](docs/INVARIANTS.md) is the **normative** architectural source for this project,
and the authoritative source for the current invariant set. Summaries, chat transcripts and pasted
excerpts are not.

It currently contains the candidate normative invariant set A01–A32. The `architecture-v1` tag will
freeze the reviewed architecture at Phase 0.11; that tag does not exist yet.

Read it before proposing anything that touches the trust model, the IPC boundary, the package
lifecycle, or on-disk layout. The invariants are not restated here — cross-reference the source, and
cite invariants by identifier when they are relevant to a change.

The rules that govern contributions:

- Contributors **MUST NOT** work around an invariant, and **MUST NOT** silently weaken one.
- If a change appears to require breaking an invariant, **stop and say so** in the issue or pull
  request. That is useful design information. It is not a reason to route around the constraint.
- A **protocol-breaking architectural change requires an ADR** (A11).
- **Changing, adding or removing an invariant** requires the process the invariant document already
  defines: a dedicated ADR and independent review. A pull request comment is not sufficient, and
  neither is agreement in a review thread.
- Do not edit `docs/INVARIANTS.md` as a side effect of implementation work.

**On ADR mechanics:** [GOVERNANCE.md](GOVERNANCE.md) defines when an ADR is required and the basic
ADR workflow. The concrete mechanics — ADR directory, template and numbering — are not yet
established and remain deferred to a later Phase 0 step. Until they exist, use an issue for
preliminary discussion, but do not treat that discussion as a substitute for a required ADR.

## Security-critical work

These requirements are set by [docs/INVARIANTS.md](docs/INVARIANTS.md) and are binding on
contributions:

- **Security-critical behavior requires automated tests** (A12).
- **Security tests MUST NOT be weakened or removed by an implementation task** (A12). If a security
  test blocks your change, the change is wrong until proven otherwise — or the test encodes a
  genuine design error, in which case say so explicitly and argue it, rather than editing the test
  to pass.
- **Package-provided install, update and uninstall scripts are prohibited** — unconditionally, under
  any flag, at any trust level (A04).
- **Cryptographic primitives and TUF MUST NOT be hand-written** (A05). Use audited, well-maintained
  implementations.
- **`toolstore-core` will use `#![forbid(unsafe_code)]`** (A28). No `unsafe` exception is
  pre-authorized. Any future exception requires the process already specified by A28: a dedicated
  ADR, independent review, and minimal isolation.

None of these tests exist yet, because none of the code they would cover exists yet. These
requirements bind the code as it is written, not the repository as it stands today.

## Dependencies (A28)

Invariant A28 is binding, and it is the invariant contributors are most likely to encounter:

- **Every new dependency requires explicit human approval.** Approval is given by a maintainer,
  before merge, in the issue or pull request that introduces it. Adding a dependency and explaining
  it afterwards is not the process.
- **Lockfiles are committed** — this applies from the moment dependency-managed workspaces exist.
- **`cargo-deny` and `cargo-audit` are required CI gates**, once the Rust workspace and CI exist.
  They are named here as required future gates. They are not tooling you can run against this
  repository today.
- **Dependency additions should carry a concise technical rationale**: what the dependency does, why
  the standard library or an existing dependency does not cover it, its maintenance status, licence
  and transitive weight, and what removing it later would involve.

Vendoring or copying third-party code into the repository is a dependency addition and carries the
same approval requirement.

## Scope of a change

Useful contributions:

- small, reviewable pull requests;
- one coherent concern per pull request, where practical;
- explicit rationale for anything touching architecture, security or dependencies;
- tests appropriate to the behavior being changed, once the relevant test infrastructure exists;
- documentation updates when behavior or protocol changes.

Please avoid:

- unrelated refactors bundled into feature work;
- speculative abstraction for requirements that do not exist yet;
- dependency additions without rationale;
- weakening a security constraint to unblock an implementation task;
- features outside the current scope of the project.

This is a request for reviewability, not a bureaucratic checklist. A one-line fix does not need a
design document.

## Commits

No commit-message convention is mandated yet. Write clear commit messages in the imperative mood,
in English:

- the subject line states what the commit changes;
- the body explains *why*, when the reason is not obvious from the diff;
- reference the relevant issue or ADR where one exists;
- sign off with `-s`, as described above.

**Do not add `Co-Authored-By` trailers for AI tools.** Trailers on this project identify people.

## AI-assisted contributions

Using AI assistance is allowed and does not need to be disclosed as such.

**AI assistance does not change contribution responsibility: the human contributor submitting the
change is responsible for it, and for making the DCO certification truthfully.** In practice that
means you must review the change you are submitting, understand it, be able to explain and defend it
in review, and be able to make the DCO sign-off truthfully. Do not open a pull request containing
code you have not read and reviewed yourself.

That is the whole of it — this project does not maintain a broader AI policy.

## Pull requests

- Keep the pull request to one concern where practical.
- Describe what changes and why. Link the issue or ADR if there is one.
- Say explicitly if the change touches architecture, security, or dependencies.
- **No CI runs today.** No automated check will validate your change; review is manual. Once CI
  exists, keep it green and do not disable checks to merge.

On review: with a single maintainer, changes are reviewed by the Lead Maintainer. This project does
not claim that every pull request currently receives review independent of its author. Where the
invariants specifically require **independent review** — invariant changes, and any future `unsafe`
exception under A28 — that requirement is not waived by the absence of a second maintainer. Such
changes wait until independent review is available.

## Governance and decisions

[MAINTAINERS.md](MAINTAINERS.md) lists who currently holds maintainer responsibilities. It is the
complete list, and there is one maintainer today.

[GOVERNANCE.md](GOVERNANCE.md) defines the project's roles, decision authority and the basic ADR
workflow. It is authoritative for those processes, within the bounds set by
[docs/INVARIANTS.md](docs/INVARIANTS.md). It is not restated here.

## What is useful right now

The project is still establishing its architecture, and being honest about that is more useful than
appearing open for business.

**Before Phase 1, contributions that affect architecture, protocol or security should begin with
discussion or an ADR rather than with an implementation.** An unsolicited implementation of a
protocol decision that has not been made yet is likely to be rejected on process grounds regardless
of its quality, which wastes your time.

Genuinely useful at this stage:

- careful review of [docs/INVARIANTS.md](docs/INVARIANTS.md) for contradictions, gaps or
  under-specification;
- threat-model reasoning against the stated invariants;
- corrections and clarifications to existing documentation;
- prior art, references and standards relevant to decisions still open.

Not currently open:

- production implementation tasks — there is no workspace to implement them in;
- new features beyond the current project scope;
- CI, tooling or scaffolding set up ahead of the architecture that will use it.

If you are unsure whether something fits, open an issue and ask before writing code.
