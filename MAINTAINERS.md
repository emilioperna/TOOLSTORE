# Maintainers

This file lists the people who currently hold maintainer responsibilities in TOOLSTORE. Role
definitions, decision-making rules and the succession process are in [GOVERNANCE.md](GOVERNANCE.md).

## Current maintainers

| Name | GitHub | Roles |
|---|---|---|
| Emilio Perna | [@emilioperna](https://github.com/emilioperna) | Founder, Lead Maintainer, Security Maintainer |

**This is the complete list.** TOOLSTORE has one maintainer today. The Maintainer role defined in
[GOVERNANCE.md](GOVERNANCE.md) currently has no holders. The Lead Maintainer and Security Maintainer
are distinct governance roles currently held by the same person. They may be delegated separately in
the future.

The project does not publish personal contact addresses. See [SECURITY.md](SECURITY.md) for the
security reporting channel and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for conduct reporting.

## Responsibilities

The Lead Maintainer is currently accountable for all of the following. As maintainers are added,
these responsibilities are expected to distribute rather than remain concentrated.

**Lead Maintainer**

- Final say on scope, architecture and release readiness, bounded by
  [docs/INVARIANTS.md](docs/INVARIANTS.md) and the ADR requirements in [GOVERNANCE.md](GOVERNANCE.md).
- Reviewing and merging changes; ensuring every change has a reviewer other than its author once a
  second maintainer exists.
- Approving new dependencies, as required by invariant A28.
- Preparing releases and keeping release procedure documented in the repository, as required by
  invariant A13.
- Adding and removing maintainers under the process below.

**Security Maintainer**

- Triaging security reports received through the channel in [SECURITY.md](SECURITY.md).
- Coordinating remediation, advisories and disclosure when a vulnerability report requires them.
- Overseeing the security requirements around signing and key management once those systems exist.
  Operational custody, authorization, rotation and recovery responsibilities are deliberately
  deferred to `docs/KEY_MANAGEMENT.md`, planned for Phase 0.8 and not yet written. The signing
  domains themselves are described in
  [docs/CODE_SIGNING_POLICY.md](docs/CODE_SIGNING_POLICY.md).

**Maintainer**

- Reviewing and merging changes within an agreed area.
- Triaging issues and helping contributors.
- Currently unfilled.

## Becoming a maintainer

There is no application process. Maintainers are invited, based on:

- sustained, substantive contribution over time rather than a single large change;
- demonstrated judgement in review — particularly recognising when something is out of scope, or
  when a change would weaken an invariant;
- respect for the constraints in [docs/INVARIANTS.md](docs/INVARIANTS.md) and the ADR process;
- reliability, including saying so when unavailable.

Familiarity with Rust is useful but is not the primary criterion. Careful judgement about security
and scope matters more.

An invitation is proposed by the Lead Maintainer and, once more than one maintainer exists, requires
agreement from the existing maintainers. Accepting is always optional, and the scope of the role can
be limited to an area.

## Stepping down and removal

The following rules govern maintainer transitions. With only one maintainer today, provisions
concerning additional maintainers are not currently applicable.

**Stepping down** requires only a note in a pull request removing yourself from this file. No
justification is expected. Returning later is welcome.

**Inactivity.** A maintainer who has been unreachable for roughly six months may be moved to an
emeritus section by the Lead Maintainer, after an attempt to make contact. This is administrative
housekeeping, not a judgement, and it reduces the risk of a stale account retaining access.

**Removal for cause** may occur for a serious or repeated breach of
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), for deliberately circumventing the invariants or the
review process, or for mishandling security material. The process follows
[GOVERNANCE.md](GOVERNANCE.md); a maintainer does not decide their own removal case. The reason is
recorded in writing.

Any change to this file is made by pull request so that the project's maintainership history
remains visible in the repository.

## Emeritus

None.
