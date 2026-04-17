# TRACE Specification (Draft)

## Status

Draft.

This document defines the abstract TRACE specification. It is the normative description of the TRACE data model and its conformance boundaries.

The JSON Schema files published by TRACE are the canonical machine-readable implementation of this specification, but they do not replace the specification text.

---

## 1. Purpose

TRACE is a specification for representing **contextual translation records**.

Its purpose is to define a shared, interoperable model for storing a translation together with the contextual and metadata information needed to interpret, review, validate, and reuse that translation meaningfully.

TRACE is designed to support:

- contextual translation datasets
- evaluation and fine-tuning corpora for multilingual models
- community-curated translation resources
- enterprise exports and internal adaptation workflows
- interoperable tooling built on a stable core record model

TRACE is not limited to one application, one domain, one platform, or one serialization format.

---

## 2. Scope

TRACE defines:

- the abstract structure of a TRACE Record
- the abstract structure of a TRACE Context
- core field meanings
- extension boundaries
- conformance concepts
- the distinction between structural and semantic validation

TRACE does not, by itself, define:

- one universal review workflow
- one universal moderation model
- one universal dataset release policy
- one universal platform implementation
- one universal tabular representation

These may be defined by canonical implementations, official profiles, or TRACE-compatible systems.

---

## 3. Core Concepts

### 3.1 TRACE Record

A TRACE Record is the core unit of information in TRACE.

A TRACE Record represents a translation together with the minimal metadata required to interpret that translation as a contextualized record rather than as an isolated text pair.

A TRACE Record includes, conceptually:

- a source text
- a target text
- a source language identifier
- a target language identifier
- a context payload
- creation metadata
- optional review metadata
- record-level lifecycle status

### 3.2 TRACE Context

A TRACE Context is the structured context payload associated with a TRACE Record.

A TRACE Context carries the domain-specific or linguistically relevant metadata needed to interpret why a translation is valid in the record’s stated setting.

Every TRACE Context must declare:

- a context name
- a context version
- a context schema identifier

The concrete internal fields of a TRACE Context are governed by the context schema identified by that context schema identifier.

### 3.3 TRACE Core

TRACE Core is the minimum interoperable contract of the TRACE specification.

TRACE Core defines the abstract record model, core field semantics, required containers, and extension boundaries that compliant implementations must preserve.

### 3.4 TRACE JSON

TRACE JSON is the canonical JSON-based serialization of the TRACE specification.

TRACE JSON includes the canonical JSON Schema implementation of the TRACE Record model and the canonical JSON Schema-based mechanism for describing TRACE Context schemas.

### 3.5 TRACE Reference

TRACE Reference is the official governed implementation ecosystem built on top of TRACE Core.

TRACE Reference may include:

- official context schemas
- official tooling
- official dataset profiles
- official curated releases
- official platform workflows

TRACE Reference is not identical to TRACE Core. TRACE Reference is a governed implementation and dataset layer built on the specification.

### 3.6 TRACE-Compatible

A TRACE-compatible implementation, dataset, exporter, or tool is one that preserves the core semantics and interoperability expectations of TRACE sufficiently for TRACE-aware tooling or consumers to operate meaningfully.

TRACE-compatible does not automatically mean official TRACE or official TRACE Reference.

---

## 4. Design Principles

TRACE is governed by the following principles:

- the core model should remain minimal while still being meaningfully useful
- the core model should remain neutral across domains and consumers
- extensions are allowed, but must not redefine core semantics
- structural validation and semantic validation are distinct concerns
- the specification is normative; implementations are subordinate to it
- the existence of richer official profiles does not justify bloating the core
- context is first-class and must remain explicitly identified

---

## 5. Structural and Semantic Validation

TRACE distinguishes between structural validation and semantic validation.

### 5.1 Structural validation

Structural validation determines whether a record or schema document conforms to the required shape of TRACE.

Examples of structural concerns include:

- whether required fields are present
- whether required containers are objects
- whether a field is a string, boolean, object, or array where required
- whether a context declares a schema identifier
- whether a schema document exposes required schema metadata

Structural validation may be implemented by JSON Schema or by other mechanisms in other serializations.

### 5.2 Semantic validation

Semantic validation determines whether a structurally valid record or schema is meaningful, coherent, resolvable, and acceptable under the relevant rules.

Examples of semantic concerns include:

- whether a language tag is valid BCP 47
- whether source and target languages are meaningfully distinct when required
- whether a context schema identifier resolves to an actual schema
- whether the resolved schema identity matches the record’s declared context name and context version
- whether a context payload conforms to the schema it claims to use
- whether a schema is official TRACE, TRACE Reference, or merely third-party compatible

Semantic validation is delegated to tooling, governed profiles, or implementation-specific systems.

---

## 6. TRACE Record Model

A TRACE Record is an abstract record containing the following conceptual fields.

### 6.1 `schema_version`

The version of the TRACE Record serialization contract used by the record.

This field identifies which version of the canonical TRACE Record structure the record claims to follow.

### 6.2 `source`

The source-language text of the record.

This is the literal source text represented by the record.

### 6.3 `target`

The target-language translation represented by the record.

A TRACE Record represents one contextualized translation instance. Multiple valid translations of the same source may be represented as distinct records when differentiated by context or metadata.

### 6.4 `source_lang`

The identifier of the source language.

TRACE expects language identifiers to follow a valid language-tagging convention, such as BCP 47, but the exact semantic validation of the identifier is delegated to tooling.

### 6.5 `target_lang`

The identifier of the target language.

TRACE expects language identifiers to follow a valid language-tagging convention, such as BCP 47, but the exact semantic validation of the identifier is delegated to tooling.

### 6.6 `has_markup`

A boolean indicator of whether the source and/or target contain inline markup, placeholders, interpolation tokens, or other embedded non-natural-language content.

This field is intentionally broad. Detailed markup characterization may be supplied by context schemas or extensions.

### 6.7 `creation_info`

A required metadata container describing how the record was created.

TRACE Core requires the existence of this container but does not define one universal internal creation model.

Canonical implementations, official profiles, and compatible systems may define richer creation metadata structures.

### 6.8 `review_info`

An optional metadata container describing review-related information for the record.

TRACE Core standardizes the existence of this container when review metadata is present, but does not define one universal internal review model.

Canonical implementations, official profiles, and compatible systems may define richer review metadata structures.

### 6.9 `status`

A record-level lifecycle indicator describing the current validity of the record itself.

This field is intended to describe the record’s content validity, not platform workflow state.

Typical values may distinguish between records that are currently usable and records that are historically retained but no longer current.

### 6.10 `notes`

An optional escape-hatch field for information not yet captured by structured fields.

This field should not be treated as the primary mechanism for conveying repeatable structured meaning. Recurrent reliance on notes indicates that new structured fields may be needed in a context schema, extension model, or future revision.

### 6.11 `context`

A required TRACE Context object.

The `context` field is the principal container for domain-specific and linguistically meaningful contextual metadata.

### 6.12 `extensions`

An optional top-level extension container.

This field is reserved for namespaced, non-core metadata that does not belong in the portable TRACE Core semantic contract.

Extensions must not contradict or redefine the meaning of core TRACE fields.

---

## 7. TRACE Context Model

A TRACE Context is an abstract object containing context-defining metadata and domain-specific fields.

### 7.1 Required TRACE Context identity fields

Every TRACE Context must expose the following:

#### `context_name`

A human-readable identifier of the context schema line used by the record.

#### `context_version`

The version of that context schema line.

#### `context_schema_id`

A schema identifier that points to the authoritative schema governing the context payload.

The exact representation of this schema identifier depends on the serialization, but in TRACE JSON it is represented as a URI-valued string.

### 7.2 Purpose of `context_schema_id`

`context_schema_id` exists to identify the authoritative schema that governs the structure and meaning of the context payload.

This allows tooling to:

- locate the relevant schema
- validate the payload
- verify schema identity
- distinguish official TRACE schemas from third-party compatible schemas

### 7.3 Context semantics

TRACE Core requires every context payload to identify its governing schema, but TRACE Core does not require one universal set of context fields beyond those identity fields.

The meaning of additional context fields is determined by the context schema referenced by `context_schema_id`.

---

## 8. TRACE Context Schemas

A TRACE Context schema is a schema document that defines the structure of a TRACE Context payload.

TRACE distinguishes between:

- a TRACE Context payload carried inside a record
- a TRACE Context schema document that governs such payloads

A valid TRACE Context schema document must, at minimum, identify itself and define the payload fields needed for tooling to determine context identity and validate the payload structure.

TRACE may define canonical schema-authoring requirements for such context schemas, including the requirement that a context schema expose a schema identifier and define context name and context version fields.

Official TRACE Reference context schemas may impose stricter requirements than generic TRACE-compatible context schemas.

---

## 9. Extension Model

TRACE allows extension, but not arbitrary semantic drift.

### 9.1 Extension principle

TRACE Core is closed by meaning but extensible by declaration.

This means:

- implementations may add fields where the specification allows extension
- extensions must not alter the meaning of core fields
- extensions must not silently repurpose core containers for unrelated semantics
- extensions should be namespaced where appropriate

### 9.2 Extension locations

TRACE allows extensibility in at least the following conceptual areas:

- `creation_info`
- `review_info`
- `context`, beyond the required context identity fields
- `extensions`

### 9.3 Official vs non-official extensions

The existence of extensions does not make them part of the official TRACE Core contract.

Official TRACE Reference profiles may define additional extension conventions, but such conventions must remain clearly distinguishable from the TRACE Core specification.

---

## 10. Conformance Model

TRACE supports multiple conformance layers.

### 10.1 TRACE Core conformance

A record, schema document, or implementation conforms to TRACE Core if it preserves the required structural and semantic contract defined by this specification for the relevant layer.

### 10.2 TRACE JSON conformance

A record, context schema, or tool conforms to TRACE JSON if it correctly implements the canonical JSON serialization and JSON Schema-based validation model defined by TRACE.

### 10.3 TRACE Reference conformance

An artifact conforms to TRACE Reference if it conforms to the official governed profile, tooling rules, schema registry, and release policies defined by TRACE Reference.

### 10.4 TRACE-compatible status

A system may be TRACE-compatible without fully conforming to official TRACE Reference. Compatibility means the system preserves enough of the TRACE Core model for interoperability, but it does not imply official status.

---

## 11. Canonical Implementations

TRACE may define canonical implementations of the specification in one or more formats.

The first canonical implementation is TRACE JSON.

Additional canonical implementations or mappings may be defined later, such as:

- tabular profiles
- CSV mappings
- DataFrame mappings
- columnar storage mappings

Such implementations do not replace the abstract TRACE Specification. They implement it.

---

## 12. Governance Boundary

TRACE distinguishes between the specification and the ecosystems built on top of it.

### 12.1 Specification governance

The TRACE Specification governs:

- the abstract data model
- field meanings
- conformance language
- extension boundaries
- canonical implementation rules

### 12.2 Reference ecosystem governance

TRACE Reference may govern:

- official context schemas
- official dataset profiles
- official curation rules
- official platform workflows
- official tooling behavior
- official release policies

These are related to the specification, but they are not identical to it.

---

## 13. Normative Relationship to Implementations

The specification text is normative.

Canonical schema files, validators, registries, tooling, and datasets are implementations of the specification. They are authoritative only within the scope delegated to them by the specification and by TRACE governance.

If implementation details and specification text diverge, the specification text controls until governance formally updates the implementation or the specification.

---

## 14. Future Evolution

TRACE is intended to evolve conservatively.

The core model should remain stable, minimal, and broadly interoperable.

New requirements should first be evaluated as belonging to one of the following layers:

- TRACE Core
- canonical implementation
- official profile
- extension
- platform workflow
- tooling-level semantic validation

Not every useful new idea belongs in the core specification.

---

## 15. Summary

TRACE defines an abstract, extensible, context-first model for translation records.

It separates:

- the specification from its implementations
- structure from semantics
- core interoperability from official profiles
- portable record meaning from platform workflow state

Its canonical machine-readable implementation is JSON-based, but the TRACE specification itself is not limited to JSON.
