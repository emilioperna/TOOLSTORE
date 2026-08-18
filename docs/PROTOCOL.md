# TOOLSTORE — Protocol and Compatibility

**Status:** Phase 0.4 candidate normative protocol specification. **Not frozen.**

This document defines the cross-cutting rules shared by every ToolStore Protocol object: identity,
version ordering, schema evolution, and the behavior required of a client that meets data it does
not fully understand. It is subordinate to [docs/INVARIANTS.md](INVARIANTS.md); where the two
disagree, the invariants govern. It is intended to become part of the `architecture-v1` baseline
frozen at Phase 0.11, a tag that does not exist yet. A protocol-breaking change requires an ADR
under **A11** regardless of freeze status. Any change that would alter an invariant requires the
invariant-change process.

The key words **MUST**, **MUST NOT**, **SHOULD** and **MAY** are to be interpreted as described in
BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in all capitals. Descriptive text
carries no requirement. Authority order:
[docs/INVARIANTS.md](INVARIANTS.md); then normative specifications written under those invariants,
of which this is one; then policy and governance documents within their own scope.
[docs/TECHNICAL_SPIKES.md](TECHNICAL_SPIKES.md) is empirical evidence and is never normative.

Terms: a **protocol object** is a serialized document defined by the protocol; a **client** is any
implementation that consumes protocol objects, of which TOOLSTORE Desktop is one; a **producer** is
an entity or process that creates protocol objects for publication in a registry. To **reject** an
object is to treat it as absent for every purpose except error reporting — a rejected object MUST
NOT be partially applied, cached as valid, retained as a fallback, or presented to the user as
usable.

## 1. Scope and protocol surface

The protocol owns application identity and publisher namespace semantics; application version
syntax, canonical form and ordering; artifact identity binding; the encoding and self-description
of serialized objects; schema evolution and compatibility rules; trust-level vocabulary at the
protocol boundary; and the compatibility behavior required of clients. This document defines those
rules. Application metadata fields, capability and privacy declarations, storage conventions and
the install/update/uninstall lifecycle are protocol surface too, defined by the later
specifications named in §11 under the rules established here.

Everything else is implementation detail, and a conforming implementation MAY choose it freely:
process and threading model, local database and cache design, on-disk layout beyond what a later
specification requires, download and retry strategy, user interface, implementation language,
packaging of the client itself, logging and diagnostics.

The cross-cutting identity, serialization, trust and compatibility rules defined here MUST NOT
depend on Tauri, React, SQLite, a particular client user interface, TOOLSTORE Desktop, or arbitrary
implementation-specific filesystem choices. An implementation sharing no code with the reference
implementation MUST be able to implement this document from the document alone.

Phase 0.4 does not define filesystem activation mechanics. Later lifecycle, package, storage and
platform specifications may define filesystem semantics and constraints where needed, subject to
the architectural invariants. In particular, **A23** and **A24** remain fully authoritative:
entrypoint containment, same-volume staging and activation atomicity are not weakened by this
independence rule.

The protocol MUST NOT derive trust from GitHub. GitHub MAY serve as transport and collaboration
infrastructure; it is never a trust authority (**A16**, **A20**), and GitHub-issued evidence is
supplementary only.

Protocol data is data (**A10**). No protocol string acquires executable, command, markup, template,
URL or filesystem semantics merely from its contents, and arbitrary protocol strings MUST NOT be
passed directly into privileged filesystem or command operations. A later normative specification
MAY define a particular field as a constrained relative path, which MUST then be validated against
its own field-specific rules before use; entrypoints remain governed by **A23** — relative,
canonicalized inside the install root, verified after extraction and before activation — and
frontend-supplied paths and URLs remain governed by **A03**. Every string field defined by any
protocol object MUST be length-bounded by its schema; unbounded strings are prohibited (**A30**).

## 2. Application identity

### 2.1 Form and bounds

An application is identified by `app_id`, which is always namespaced (**A15**):

```text
app_id       = publisher_id "/" app_slug
publisher_id = segment
app_slug     = segment
segment      = alnum *( [ "-" ] alnum )
alnum        = %x61-7A / %x30-39          ; lowercase ASCII letters and digits
```

An `app_id` MUST contain exactly one `/`, and neither segment may be empty. A segment MUST begin
and end with an alphanumeric character and MUST NOT contain two consecutive hyphens. `publisher_id`
MUST be 1 to 32 characters and `app_slug` MUST be 1 to 48 characters, so an `app_id` is at most 81
characters including the separator.

The maxima are chosen for TOOLSTORE, not inherited from DNS or any other naming system. Identity
segments sit inside install, staging and cache paths that already nest a version directory, so the
path budget on the most constrained supported platform must not be spent on names; identifiers
become bounded-size database and index keys; they reach OS integration artifacts; and a person must
be able to read one aloud and compare two by eye.

### 2.2 Validation and comparison

- Input MUST be valid UTF-8. Any octet sequence outside the grammar above is invalid.
- A client MUST reject an invalid identifier. It MUST NOT lowercase, trim, strip, transliterate or
  otherwise repair it (§6).
- Because the grammar admits only ASCII, the protocol has no Unicode normalization step. A
  validator MUST NOT apply NFC, NFKC, case folding or confusable mapping to make an input valid.
- Comparison is byte-for-byte equality of the canonical form. There is no case-insensitive
  comparison, and no case-insensitive alias can exist, because non-lowercase input is never valid.
  Two identifiers denote the same identity if and only if their bytes are equal.
- A segment MUST NOT be a Windows reserved device name: `con`, `prn`, `aux`, `nul`, `com1` through
  `com9`, `lpt1` through `lpt9`. The grammar already excludes trailing dots and spaces, and every
  other character Windows reserves.

The grammar does not eliminate visual homoglyphs within ASCII, such as `1` against `l`. The
protocol does not attempt to solve that: admitting a namespace or a slug into a registry is a
publication decision, not a parsing decision.

### 2.3 Namespace integrity

Both segments MUST appear as distinct segments wherever identity appears in storage or trust paths
(**A15**). Where an implementation needs a single flat token derived from an `app_id`, that
derivation MUST be injective — it MUST use a separator that cannot occur inside a segment, so that
`alpha-one/tool` and `alpha/one-tool` can never produce the same token. The storage layout defined
in Phase 0.5 MUST NOT create ambiguity between an identifier segment and a fixed layout name at the
same position in a path.

### 2.4 Display names and identity changes

A display name is not an identifier. Display names MAY be Unicode, are length-bounded and escaped
before any OS integration use (**A30**), and MUST NOT participate in identity, comparison,
addressing or artifact binding. Changing a display name MUST NOT change identity.

The protocol has no rename operation. Changing `app_slug`, or moving an application to another
`publisher_id`, produces a different `app_id` and therefore a distinct application, with its own
version history and its own artifacts. Existing artifacts are bound to the old identity and MUST
NOT be reused under the new one (**A22**), and a client MUST NOT treat the new identity as an
update of the old one. A publisher making such a move publishes a new application and MAY withdraw
the old one with a signed reason (**A32**). An application MUST NOT depend on another application
in order to install, launch or operate (**A29**). Phase 0.4 defines no aliases, migration links or
replacement references; a later specification that introduces a non-dependency relation between
applications MUST preserve **A29**.

`publisher_id` is a protocol namespace, not an account and not an authentication claim. In v1 the
registry distributes Official applications only (**A14**), so every namespace is controlled by the
ToolStore Project. Publisher admission, delegation and third-party authentication are not designed
here and are not in v1.

## 3. Application version and artifact identity

### 3.1 Syntax

An application version is a **Semantic Versioning 2.0.0** version string, with one restriction:
build metadata MUST NOT be present, so a version string containing `+` MUST be rejected. TOOLSTORE
uses the version as both release identity and ordering input, and SemVer build metadata does not
participate in precedence; permitting it would admit distinct version strings of identical
precedence, introducing an ordering tie the protocol has no need for. With build metadata excluded,
byte equality and precedence equality are the same relation.

`v1.2.3` is not a valid SemVer 2.0.0 version and is therefore not a valid application version. A
client MUST reject it and MUST NOT strip the `v`.

Further bounds, required so that independent implementations agree: each numeric identifier —
major, minor, patch, and each numeric prerelease identifier — MUST be in the range 0 to 4294967295
inclusive; leading zeros in a numeric identifier MUST be rejected, as SemVer already requires; and
the complete version string MUST NOT exceed 64 characters. Prerelease identifiers are permitted and
ordered by the SemVer 2.0.0 precedence rules. The protocol assigns no special meaning to major
version 0: ordering, identity and validation are identical there.

### 3.2 Ordering, equality, canonical form

Whenever the ToolStore Protocol compares or orders application versions, SemVer 2.0.0 precedence is
the only permitted ordering; string ordering, timestamp ordering and any ToolStore-specific version
arithmetic MUST NOT be used. Which version to select for an update or a rollback is a lifecycle
question, owned by later specifications rather than by this document.

The canonical serialization of a version is the accepted string itself: stored, transmitted and
compared exactly as written. Two versions are equal if and only if their bytes are equal, and that
holds if and only if they have equal SemVer precedence. A non-canonical version string MUST be
rejected, never normalized (§6).

### 3.3 Artifact identity

An artifact is bound to the triple `(app_id, version, target)` (**A22**). Before using an artifact,
a client MUST verify the complete binding, not merely that some digest matched: an artifact valid
for one triple MUST NOT be usable for another. Phase 0.4 requires only that artifact integrity and
the complete **A22** binding be cryptographically authenticated under **A20**. The digest
representation, the permitted digest algorithm or algorithms, and the grammar of `target` are
defined in Phase 0.5.

## 4. Serialized objects and schema generations

### 4.1 Encoding and self-description

Protocol objects are UTF-8 JSON (RFC 8259) with no byte-order mark and no comments. A parser MUST
reject a document containing duplicate object member names, because two parsers that resolve a
duplicate differently would disagree about a security-relevant value. A client MUST NOT depend on
member order.

Every serialized protocol object defined by TOOLSTORE MUST carry two top-level members: `kind`, a
string naming the object type, and `schema`, an integer schema generation for that `kind`. Both
names are reserved and MUST NOT be used for any other purpose, and an object missing either member
MUST be rejected. A client MUST verify that `kind` is the type it expected before interpreting
anything else, so that an object of one type can never be consumed as another. A `schema` value
MUST be an integer in the range 1 to 4294967295 inclusive, and a value outside that range MUST
cause rejection; the bound gives deterministic cross-language representation and is exactly
representable by common JSON number implementations.

These two members apply to ToolStore-defined protocol objects only. They do not redefine or wrap
external TUF metadata objects, which the TUF specification governs. The set of `kind` values, and
the field set of each generation, are defined in Phase 0.5; this document defines only how they
evolve.

### 4.2 Independent generations

Each `kind` has its own generation counter and evolves independently. There is no global protocol
version, and a change to one object type MUST NOT force an unrelated type to move with it.
Generations are assigned in increasing order per `kind`. A generation number MUST NOT be reused,
renumbered or given a different meaning once published.

### 4.3 What does and does not bump a generation

Two classes of additive change are compatible and MUST NOT bump the generation:

- adding an optional field that carries no security meaning and whose presence or absence leads a
  client to the same decisions — old clients ignore it under **A21**, and bumping would break them
  for no reason;
- adding a value to a vocabulary that the generation itself defines as open and display-only, where
  unknown values are safe to omit or to show neutrally, no security semantics are inferred from
  them, and the new value does not alter the meaning of existing values.

Which vocabularies are open and display-only, and which are closed and security-relevant, is
declared by the Phase 0.5 schemas and specifications, never inferred by a client.

Every other change MUST bump the generation of that `kind`: any change to a required field, any
change to the meaning of an existing field or value, any removal or rename, any change that makes a
previously ignorable field security-relevant, and any addition to a closed or security-relevant
enumeration. An incompatible semantic change is represented only as a new generation, MUST NOT be
represented by reusing an existing generation with different meaning, and MUST NOT be signalled by
the application version, by a filename, or by transport metadata.

The Phase 0.5 JSON Schemas MUST preserve **A21**: the mere presence of an unknown object member
MUST NOT invalidate an otherwise valid object of a supported generation. Recognized members still
receive their full normal validation, and required members remain required.

Whether a producer publishes more than one generation of the same kind concurrently is defined by
that object's later specification. Clients do not negotiate schema generations with producers: they
consume only generations they support, and this protocol defines no negotiation mechanism.

### 4.4 Unsupported generations

A client supports a set of generations per `kind`. If `schema` is not in that set — whether newer
or older than what the client supports — the client MUST reject the object. It MUST NOT attempt
partial interpretation, MUST NOT infer the generation from which fields are present, and MUST
surface the condition rather than failing silently. A generation the client does support MUST be
interpreted strictly under that generation's own rules.

Which generations a given client release supports is part of that implementation's declared
compatibility surface, not part of the protocol. An implementation ceasing to support a generation
is therefore not by itself a modification of the ToolStore Protocol, and not automatically an
**A11** protocol-breaking change. Changing the specification so that a previously valid generation
changes meaning, becomes invalid, or loses a compatibility guarantee the protocol itself required
is protocol-breaking under §8.

## 5. Compatibility rules

### 5.1 The fail-closed rule

**A21** requires that unknown fields be ignored and that any field with security meaning be
required. The consequence that matters most is this:

> A security-relevant semantic change MUST NOT be introduced into an existing schema generation as
> an optional field that older clients silently ignore.

If correct interpretation of a value is necessary for trust, authorization, identity, artifact
selection, the executable entrypoint (**A23**), lifecycle safety, deletion safety (**A08**), or
capability and privacy semantics, then a client that cannot interpret it MUST reject the affected
object or operation. Clients MUST NOT fail open, MUST NOT substitute a default for a value they do
not understand, and MUST NOT proceed on a reduced interpretation.

If a security-relevant field is defined as an enumeration, that enumeration MUST be closed, and an
unknown or unsupported value MUST cause rejection of the affected object. Not every
security-relevant value space has to be an enumeration. A display-only vocabulary MAY instead be
defined as explicitly open: an unknown value there MUST NOT cause rejection merely for being
unknown, a client MAY omit it or show a neutral placeholder, and no security meaning may be
inferred from it. Expressing that closed-security versus open-display distinction in the actual
schemas is Phase 0.5 work.

### 5.2 Compatibility matrix

| # | Situation | Required behavior |
|---|---|---|
| A | Older client, supported generation, document carries only additive non-security fields | Accept. Ignore the unknown fields (**A21**). No warning required. |
| B | Older client, document requires security semantics the client cannot interpret | The change MUST have bumped the generation, so the client rejects the object under D and surfaces it. Install and update fail closed; launching installed apps is unaffected (§7). |
| C | Newer client, older but still supported generation | Accept, and interpret strictly under that generation's rules. MUST NOT back-fill a later generation's default for an absent field whose absence is security-relevant. |
| D | Unsupported generation, newer or older | Reject the object. No partial interpretation. Surface the condition. |
| E | Required field missing | The object is invalid. Reject it. MUST NOT substitute a default. |
| F | Unknown ordinary field, supported generation | Ignore it (**A21**). MUST NOT reject the object because of it. |
| G | Unrecognized value in a security-relevant enumeration | Reject the containing object. MUST NOT map it to a default or to the nearest known value, and MUST NOT treat it as Official. |
| H | Unknown value in an explicitly open display-only vocabulary | MUST NOT be rejected merely because the value is unknown. Omit it, or show a neutral placeholder. MUST NOT infer any security meaning from it. |

### 5.3 Scope of rejection

A rejected protocol object is rejected as a whole and is never partially applied. A client MAY
continue to use other independently validated objects that do not depend on the rejected one, and
rejecting one object MUST NOT automatically invalidate unrelated independently validated objects.
Object boundaries and the dependency relationships between objects are defined in Phase 0.5; Phase
0.4 does not assume whether an application or catalog entry is embedded in another object or exists
as a separate one. A client MUST NOT act semantically on the contents of a protocol object before
that object is authenticated under **A20**; parsing an object in order to verify it is not acting
on it.

## 6. Canonical input and no silent coercion

Every protocol identity and version has exactly one canonical representation. A client MUST reject
non-canonical identity, version and security-relevant input rather than rewriting it into canonical
form. Rewriting would let two spellings resolve to one identity, which is the ambiguity this rule
exists to prevent.

| Input | Required behavior |
|---|---|
| `Acme/Tool`, or any uppercase in an identifier | Reject. MUST NOT lowercase. |
| Leading or trailing whitespace in an identifier or version | Reject. MUST NOT trim. |
| Non-ASCII in an identifier, including Unicode lookalikes | Reject. MUST NOT normalize or transliterate. |
| `v1.2.3` | Reject. MUST NOT strip the `v`. |
| `1.02.3`, `1.2`, `1.2.3.4` | Reject. MUST NOT pad, truncate or reinterpret. |
| `acme//tool`, `acme/tool/extra`, `acme-tool` | Reject. MUST NOT infer the intended split. |
| `1.2.3+build.5` | Reject (§3.1). |

Display-only text is outside this section: it is bounded and escaped before use (**A30**), not
parsed for identity.

## 7. Compatibility failure and availability

Under **A31**, registry metadata that is expired, unreachable, invalid or of an unsupported
generation MUST fail closed for install and update, and MUST be surfaced to the user. The
cross-protocol consequence is that such data MAY prevent discovery, install and update.

It MUST NOT prevent launching an application that is already installed. Concretely: the ability to
launch an installed application MUST NOT depend on any registry protocol object being present,
fresh, valid or of a supported generation. Installed applications are standalone (**A06**,
**A18**), and a client that is offline, or that has fallen behind the registry, still launches
them. The complete registry freshness model — expiry handling, rollback protection, staleness
surfacing — is not defined here.

## 8. Protocol-breaking change

A change is **protocol-breaking**, and requires an ADR under **A11**, if it alters any of:

- the identifier grammar, bounds, validation outcome or canonical form;
- the version syntax, canonical form, equality or ordering;
- artifact identity binding, or the meaning of `target`;
- trust semantics, or the trust-level vocabulary;
- which fields are required, or the meaning of an existing field or existing enumeration value;
- the name of any field, or the removal of any field;
- the value set of a security-relevant enumeration;
- lifecycle meaning — install, update, rollback, withdrawal, uninstall;
- the compatibility behavior required by §5;
- the specified meaning of an existing schema generation, including a specification change that
  makes data previously valid under that generation invalid, or that removes a compatibility
  guarantee the protocol itself previously required.

The test to apply when a change is not obviously in that list:

> If a client that ignores the change can reach a different outcome for trust, authorization,
> identity, artifact selection, entrypoint, lifecycle safety, deletion safety, or capability and
> privacy semantics than a client that honors it, the change is protocol-breaking.

Two consequences follow, and both matter. Adding an optional display-only field is not
automatically protocol-breaking: under the test above it changes no outcome, so it is an ordinary
additive change within the current generation. But an additive change can still be breaking —
adding an optional field a client must honor to make a correct security decision breaks every
client that ignores it, and adding a value to a security-relevant enumeration breaks every client
that does not recognize it.

Publishing a new application, a new version, or another artifact for an already-defined target
value is data, not a protocol change, and requires no ADR. Introducing a new target value or
changing target semantics is governed by the target specification and may be protocol-breaking;
Phase 0.4 does not define the target grammar. ADR numbering, template and mechanics are owned by
[GOVERNANCE.md](../GOVERNANCE.md) and are not established here.

## 9. Trust levels

The protocol reserves exactly three trust levels as vocabulary: **Official**, **Verified**,
**Community**. Trust level is a closed, security-relevant enumeration and is subject to §5.1.

- Trust level is asserted only by signed registry metadata, never by an application manifest
  (**A19**). A client MUST NOT derive trust level from any manifest field, from an operating-system
  code signature on an artifact, from the transport that delivered the bytes, or from the publisher
  namespace.
- The supported trust set in v1 is exactly **Official** (**A14**). A v1 client that encounters
  Verified, Community, an unknown value, or any other unsupported trust semantics MUST treat the
  affected application object as unsupported for v1 distribution and MUST NOT offer it as an
  installable application.
- A client MUST NOT silently map any value to Official, MUST NOT map an unknown value to the
  nearest known level, and MUST NOT display it as though it had been assessed.

Publisher admission for Verified and Community, key delegation, and any review process behind those
levels are post-v1 and are not designed here.

## 10. Transport independence

Trust and compatibility semantics MUST remain independent of transport (**A16**, **A20**).

- Protocol identity MUST NOT contain or depend on a GitHub URL, repository name, release
  identifier, asset identifier or API behavior. An object valid over one transport MUST remain
  valid, byte-for-byte, over another.
- Verification MUST succeed without contacting GitHub. GitHub-issued evidence is supplementary and
  MUST NOT be required for the trust chain to validate.
- v1 defines a single registry. Multiple registries, mirrors and registry selection are not in v1
  and MUST NOT be designed into the protocol now.
- The protocol defines no handshake, negotiation, capability exchange, feature-bit registry, vendor
  extension namespace or server API, and v1 has no project-operated backend. Compatibility is
  determined entirely from self-describing static documents the client already holds, which is also
  what keeps browsing the catalog free of per-application network requests (**A17**).

## 11. Deliberately deferred

This document defines shared rules only. The following is owned elsewhere and MUST NOT be inferred
from anything above.

**Phase 0.5** — the App, Package and Registry object field sets and their `kind` values; the
generation-1 schema of each; JSON Schema documents; the `target` grammar; package format
descriptors; the digest representation and permitted digest algorithms; storage layout; and the
object boundaries and dependency relationships assumed by §5.3.

**Phase 0.6** — the IPC contract, module boundaries and the error taxonomy, including how the
rejections required by §5 are reported across that boundary (**A03**).

**Later security and release phases** — TUF signature thresholds, key counts and custody, metadata
expiry durations, the `consistent_snapshot` choice, signing operations and release engineering.

**Phase 0.9** — the conformance test kit specification and the concrete test catalogue that makes
the rules above executable.
