# TOOLSTORE Governance

This document describes who makes decisions in TOOLSTORE, what authority each role carries, and
which constraints bind that authority regardless of who holds it.

It is deliberately small. TOOLSTORE is a pre-release project with one maintainer, and governance
heavier than the project would be a liability rather than a safeguard. Roles are defined here even
where nobody holds them, so that the rules are settled before they are needed rather than improvised
under pressure.

## How to read this document

Statements here are of three kinds, and they are not interchangeable:

- **current fact** — true of the project today, and verifiable;
- **governance policy** — a binding rule, whether or not it has yet been exercised;
- **future implementation** — process or infrastructure that will exist only later.

Where a rule has never been exercised, or depends on something that does not exist, this document
says so rather than implying machinery that runs today.

## Relationship to other documents

[docs/INVARIANTS.md](docs/INVARIANTS.md) is the architectural authority. **Governance does not
override it.** Where this document restates a requirement derived from an invariant, the invariant
text governs and this document is a convenience.

Within the bounds set by the invariants, this document is authoritative for roles, decision
authority and process.

[MAINTAINERS.md](MAINTAINERS.md) is the authoritative record of *who* holds which role. If the
roster and this document ever disagree about who holds a role, MAINTAINERS.md is correct. If they
disagree about process, this document governs, and the inconsistency should be corrected.

[CONTRIBUTING.md](CONTRIBUTING.md) covers how to contribute; [SECURITY.md](SECURITY.md) governs
vulnerability reporting; [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) governs conduct and its
enforcement. None of them is restated here.

## Project status

TOOLSTORE is in Phase 0 and has not released. It has **one maintainer**. There is no CI, no build
pipeline and no release process in operation.

Roles below that have no holder are defined, not staffed. Nothing in this document should be read as
describing a team that exists.

## Roles

### Founder

Emilio Perna is the founder of TOOLSTORE. The role records the origin and continuity of the
project's scope and purpose. **Founder status carries no separate decision authority.**

**Founder status confers no authority to bypass anything.** It does not permit working around
[docs/INVARIANTS.md](docs/INVARIANTS.md), skipping a required ADR, waiving independent review, or
relaxing a security requirement. It is neither a veto nor a tiebreaker. Where the Founder also holds
the Lead Maintainer role, the authority comes from that role, not from having founded the project.

### Lead Maintainer

Currently held by Emilio Perna ([MAINTAINERS.md](MAINTAINERS.md)).

- Ordinary project scope and prioritization.
- Ordinary review and merge authority.
- Approval of new dependencies, as required by A28.
- Release-readiness decisions, once releases exist. *(future implementation — no release process
  exists today.)*
- Inviting and removing maintainers, under this document.

This authority is bounded by the invariants. Final say on ordinary decisions is not final say on
constitutional ones.

### Security Maintainer

Currently held by Emilio Perna. **The Lead Maintainer and Security Maintainer are distinct
governance roles that are currently held by the same person.** They may be delegated separately in
the future; this document does not require that they be.

- Triage of security reports received through the channel in [SECURITY.md](SECURITY.md), when
  reports exist.
- Coordination of remediation, advisories and disclosure where a report requires them.
- Oversight of the security requirements around signing and key management, once such systems exist.
  *(future implementation.)*

**This document assigns no signing-key custody.** Custody, authorization, rotation and recovery of
signing material are deliberately deferred to `docs/KEY_MANAGEMENT.md`, planned for Phase 0.8 and
not yet written. Oversight of requirements is not possession of keys, and nothing here should be
read as establishing who holds what.

### Maintainer

**No holders today.** Once maintainers are appointed:

- Review and merge authority within an agreed area.
- Issue and contributor triage.
- Other responsibilities delegated by agreement with the Lead Maintainer.

The role may be scoped to an area rather than the whole project.

### Contributor

Anyone participating in the project — issues, pull requests, review, documentation, discussion —
without maintainer authority. There is no appointment and no barrier to entry. What is expected of
contributors is in [CONTRIBUTING.md](CONTRIBUTING.md).

## Decision authority

### Ordinary decisions

Routine implementation, documentation and maintenance decisions, made within existing architecture
and existing project scope, may be made by maintainers.

With one maintainer, the Lead Maintainer makes these decisions alone. That is a statement about the
project's current size. It is not a claim that consensus was reached or that multiple people
reviewed the outcome.

### Decisions that are not ordinary

Some decisions require more than ordinary authority. The requirement comes from
[docs/INVARIANTS.md](docs/INVARIANTS.md), not from this document:

| Decision | Additional requirement | Source |
|---|---|---|
| Protocol-breaking change | dedicated ADR | A11 |
| Changing, adding or removing an invariant | dedicated ADR **and** independent review | docs/INVARIANTS.md |
| Any future `unsafe` exception | dedicated ADR, independent review **and** minimal isolation | A28 |
| Adding a dependency | explicit human approval by a maintainer | A28 |

None of these is satisfied by agreement in a review thread, by Founder status, or by the Lead
Maintainer's ordinary final say.

## Architectural decisions and ADRs

An ADR is required wherever the invariants require one — at minimum for protocol-breaking changes
(A11), for any change to the invariant set, and for any future `unsafe` exception under A28.

An ADR records:

1. the decision being made, and why an ADR is required for it;
2. the context, the options considered, and their trade-offs;
3. the decision, and its consequences;
4. the review obtained, where the governing invariant or policy requires review.

The process is intentionally short:

1. identify the decision and the requirement that makes an ADR necessary;
2. write the context, options, trade-offs and decision;
3. obtain the review required by the governing invariant or policy;
4. merge the ADR before, or together with, the implementation it authorizes — never after.

**ADR mechanics are not yet established.** The repository has no ADR directory and no template, and
no numbering scheme has been adopted. This document does not invent any of them; those mechanics
remain deferred to a later Phase 0 step.

One open item is recorded for that step rather than decided here:
[docs/INVARIANTS.md](docs/INVARIANTS.md) already contains a reference to `ADR-008`. Reconciling that
existing reference with whatever mechanics are adopted is part of the later step. No numbering
policy is established by this document.

Preliminary discussion in an issue is welcome and often sensible before writing an ADR. It never
substitutes for a required ADR.

## Independent review

Independent review means review by a person who is **not the author** of the change, was **not
substantially involved in producing it**, and is **qualified to evaluate it on the merits**.

The reviewer does not have to be a maintainer. There is no certification process, reviewer roster or
approval panel, and this document does not create one — judging whether a reviewer is qualified and
genuinely independent is part of the requirement, exercised in good faith.

**Where independent review is required, it cannot be waived.** It cannot be self-satisfied, and it
is not met by the author re-reading their own work, by automated tooling, by AI review, or by
urgency.

**The absence of a second maintainer does not waive it.** If a change requires independent review
and no qualified independent reviewer is available, **the change waits.** With one maintainer today,
a change authored by the Lead Maintainer that requires independent review cannot proceed on the Lead
Maintainer's own approval. That is a real constraint on the project right now, and it is meant to be.

For ordinary changes, no independent review is required by this document.
[MAINTAINERS.md](MAINTAINERS.md) commits the Lead Maintainer to ensuring every change has a reviewer
other than its author once a second maintainer exists. Until another maintainer exists, ordinary
changes that do not require independent review may be approved and merged by the Lead Maintainer,
including changes they authored. The project does not describe that as review, and does not claim
otherwise.

This concerns ordinary changes only. It has no effect on the independent-review requirements above,
which remain separate and non-waivable.

## Security-sensitive decisions

Security-sensitive changes require review appropriate to the risk. This document does not impose a
blanket rule that every security-related change needs two maintainers — the project could not honour
such a rule today, and a rule that is routinely unmet would devalue the requirements that are real.

What is not adjustable by risk judgement:

- The independent-review requirements above apply exactly as written to invariant changes and to any
  future `unsafe` exception under A28.
- A04 and A05 are prohibitions, not trade-offs. No level of approval authorizes executing
  package-provided install/update/uninstall scripts, or hand-writing cryptographic primitives or TUF.
- A12 requires automated tests for security-critical behavior, and forbids an implementation task
  weakening or removing security tests. A maintainer must not approve a change that does so.

For other security-relevant changes, the reviewing maintainer decides what review the risk warrants,
and records the reasoning where the risk is not obvious from the change itself.

Vulnerability reporting and disclosure are governed by [SECURITY.md](SECURITY.md), and nothing here
changes that process. Conduct enforcement is governed by
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Dependency approval

A28 requires that no dependency enters the workspace without human approval.

- **Maintainers are the approval authority.** Today that is the Lead Maintainer.
- Approval is explicit, human, given before merge, and recorded in the issue or pull request that
  introduces the dependency.
- **No automated mechanism approves a dependency.** Once `cargo-deny` and `cargo-audit` gate CI,
  they are checks, not approval; a green check never constitutes approval. *(future
  implementation — those gates do not exist today.)*

The technical requirements for a dependency addition, including the rationale expected of a
contributor, are in [CONTRIBUTING.md](CONTRIBUTING.md) and are not redefined here.

## Disagreement and escalation

Technical disagreement is resolved by written rationale — not by seniority, tenure, or persistence.

1. State the actual decision in dispute, precisely.
2. Identify the invariants, specifications and ADRs that apply to it.
3. Write out the competing options and their trade-offs.
4. Seek review from another qualified person where it would help, or where it is required.
5. The Lead Maintainer decides matters that remain ordinary and within existing architecture.

Step 5 has limits. The Lead Maintainer cannot override a binding invariant, cannot waive an
independent-review requirement, and cannot convert a constitutional decision into an ordinary one by
declaring it ordinary. Final say on ordinary project decisions is exactly that, and no more.

If the disagreement is itself about whether a change is protocol-breaking or invariant-affecting,
the binding reading prevails: it gets an ADR. Guessing in the permissive direction is how invariants
erode.

Conduct problems are not technical disagreements. They are handled under
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Adding maintainers

There is no application process today. Under the current governance model, maintainers are invited,
on the basis set out in [MAINTAINERS.md](MAINTAINERS.md):

- sustained, substantive contribution over time rather than a single large change;
- demonstrated judgement in review, particularly recognising when something is out of scope or when
  a change would weaken an invariant;
- respect for the constraints in [docs/INVARIANTS.md](docs/INVARIANTS.md) and for the ADR process;
- reliability, including saying so when unavailable.

With one maintainer today, the Lead Maintainer may invite the first additional maintainer. That
invitation is necessarily unilateral, because there is nobody else to consult.

Once more than one maintainer exists, an invitation requires the agreement of the existing
maintainers. No voting thresholds or quorum rules are defined. If the project ever grows enough to
need them, adopting them is itself a governance change under the final section of this document.

Accepting an invitation is always optional, and the role may be limited to an area. Appointments are
recorded by pull request to [MAINTAINERS.md](MAINTAINERS.md).

## Stepping down, inactivity and removal

These provisions match [MAINTAINERS.md](MAINTAINERS.md). With one maintainer, those concerning
additional maintainers are not currently applicable.

**Stepping down** requires only a note in a pull request removing yourself from
[MAINTAINERS.md](MAINTAINERS.md). No justification is expected, and returning later is welcome.

**Inactivity.** A maintainer unreachable for roughly six months may be moved to the emeritus section
by the Lead Maintainer, after an attempt to make contact. This is administrative housekeeping rather
than a judgement, and it reduces the risk of a stale account retaining access.

**Removal for cause** may follow a serious or repeated breach of
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), deliberate circumvention of the invariants or the review
process, or mishandling of security material. It is decided by the Lead Maintainer with the
agreement of the other maintainers where any exist, and the reason is recorded in writing.

**Conflict of interest.** A maintainer must not decide their own removal-for-cause case.

If a removal concerns the Lead Maintainer and other maintainers exist, the Lead Maintainer is
recused and the remaining maintainers decide under the applicable conduct and governance rules.

With only one maintainer today, TOOLSTORE has no internal multi-person body capable of
involuntarily removing the sole Lead Maintainer. This document does not pretend otherwise.
Platform-level conduct occurring on GitHub may still be reported through the mechanism identified in
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

Changes to the maintainer list are made by pull request, so that the project's maintainership
history stays visible in the repository. This is a governance rule adopted here for transparency; no
invariant imposes it.

Losing a role means losing the authority attached to it, and any project access associated with that
role should be adjusted accordingly.

## Succession and continuity

**Current fact, stated plainly: TOOLSTORE has a single-maintainer continuity risk.** One person
holds all currently occupied maintainer roles, and no second maintainer or designated successor
exists.

If the current Lead Maintainer became unavailable, no other documented maintainer is authorized by
this governance model to assume canonical project maintenance.

**No backup maintainer exists today.** This is recorded because concealing it would be worse than
the risk itself.

The following are governance policy, and mostly forward-looking:

- Once the project has grown enough to support it, the Lead Maintainer should ensure that at least
  one other trusted maintainer is able to assume repository administration.
- Succession follows documented maintainer status and documented project access — not private
  understandings, verbal assurances, or assumptions about who was closest to the project. A claim to
  succeed is worth exactly what the repository records.
- A Lead Maintainer stepping down voluntarily should designate a successor and transition
  responsibility through the process in this document, by pull request to
  [MAINTAINERS.md](MAINTAINERS.md), wherever that is possible.
- Knowledge needed to continue the project belongs in the repository. A13 supports project
  continuity by requiring release, signing and recovery knowledge to live in the repository rather
  than only in one person's memory.

Deliberately outside the scope of this document:

- Operational continuity for signing keys and recovery material. That belongs to future release and
  key-management documentation (`docs/KEY_MANAGEMENT.md`, planned for Phase 0.8, not yet written).
  **No custody, escrow or recovery arrangement is defined or implied here.**
- Credentials, recovery codes and private access information. None is published in this repository,
  and none should be.
- Legal transfer of anything. This document governs project roles; it does not transfer property and
  defines no mechanism for doing so.

## Project ownership, funding and naming

TOOLSTORE is an independent open-source project. This governance document does not establish a
foundation, company, committee or other legal entity to govern the project.

Licensing of contributions — Apache-2.0, DCO, no CLA, no copyright assignment — is covered by
[CONTRIBUTING.md](CONTRIBUTING.md) and [LICENSE](LICENSE), and is not restated here.

Trademark and naming governance have not been decided and are deferred. This document makes no
trademark claim and asserts no rights in the name beyond whatever applicable law already provides.
If the question becomes live, deciding it is a governance change under the section below.

## Amending this document

- Clarifications and corrections that do not change authority or process are made by pull request,
  decided by the Lead Maintainer.
- Changes to role definitions, decision authority or review requirements are made by pull request
  with explicit written rationale. Once more than one maintainer exists, they require the agreement
  of the maintainers.
- **This document cannot waive a requirement it does not own.** The ADR requirements, the
  independent-review requirements and the dependency-approval requirement derive from
  [docs/INVARIANTS.md](docs/INVARIANTS.md). Editing GOVERNANCE.md cannot weaken them. Doing that
  requires the invariant document's own process — a dedicated ADR and independent review — and an
  amendment here that purports to weaken one has no effect.
- An amendment must leave [MAINTAINERS.md](MAINTAINERS.md), [CONTRIBUTING.md](CONTRIBUTING.md),
  [SECURITY.md](SECURITY.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) accurate. Where it makes
  another document wrong, that document is corrected in the same pull request or immediately
  afterwards.
