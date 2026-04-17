# TRACE — Translation Records with Annotated Context Encoding

> [!WARNING]
> **Status:** Early design and specification phase. Everything is subject to breaking changes.

TRACE is a data model for translation records that carry structured context. It sits between legacy localization formats and the kinds of annotated data that ML workflows actually need.

Every parallel corpus maps source to target. TRACE also encodes _why_ a particular translation is correct in a particular setting.

"Save" translates to both "Enregistrer" and "Sauvegarder" in French. Both are valid. The difference is context: one is a file-save operation, the other is state persistence. Current localization standards don't encode that distinction in a way that's machine-readable and portable. TRACE is an attempt to fix that.

## What a TRACE record looks like

```json
{
  "schema_version": "1.0",
  "source": "Save",
  "target": "Enregistrer",
  "source_lang": "en-US",
  "target_lang": "fr-FR",
  "has_markup": false,
  "creation_info": {
    "type": "human"
  },
  "review_info": {
    "human": { "approvals": 4, "rejections": 0 }
  },
  "status": "active",
  "context": {
    "context_name": "software-ui",
    "context_version": "1.0",
    "context_schema_id": "https://hypomnema.dev/schemas/trace/context/software-ui/v1.0.json",
    "register": ["neutral"],
    "string_type": "button_label",
    "action_semantic": "file_save"
  }
}
```

The `context` block is the interesting part. It's not free-form metadata. It's governed by an explicit schema that can be resolved by tooling. Different domains (software UI, legal, marketing, medical) define their own context schemas with their own fields, each versioned independently.

## Why TRACE exists

A translation is rarely just a source string and a target string. Whether it's correct depends on the kind of string, where it appears, what action it refers to, and what domain conventions apply.

Existing localization standards like TMX, XLIFF, and TBX handle exchange and workflow interoperability well. They're good at moving text around. They weren't built to preserve the structured reasoning behind _why_ a particular translation was chosen.

Multilingual models, evaluation pipelines, and fine-tuning workflows need that signal. TRACE is trying to provide it.

## How TRACE is structured

TRACE is split into layers because those layers solve different problems.

### Specification

The format-agnostic definition of the TRACE data model. It defines what a TRACE record is, what a TRACE context is, where extensions are allowed, and what conformance means. It's meant to stay small and stable.

See [TRACE_Spec.md](./TRACE_Spec.md) for the full specification.

### TRACE JSON (canonical implementation)

The first machine-readable implementation of the spec, built on JSON Schema (Draft 2020-12). Includes the core record schema and the context meta-schema.

Current artifacts:

- [Core Record Schema](./schemas/trace/core/v1.0.json) — the structure of a TRACE record
- [Context Meta-Schema](./schemas/trace/context/core/v1.0.json) — the minimum requirements for a TRACE-compatible context schema

### TRACE Reference (governed ecosystem)

The official ecosystem built on top of TRACE Core: curated context schemas, validation tooling, dataset releases, and eventually a community platform for contribution and review.

TRACE Reference prioritizes quality over scale. The goal is a dataset line where human translation judgment stays central, not one that grows as fast as possible.

### TRACE-compatible (community ecosystem)

Systems, exporters, schemas, and datasets that preserve TRACE semantics and work with TRACE-aware tooling, without being official Reference artifacts. The standard is open. Implementations can be private.

## Core concepts

**Context is first-class.** Every TRACE record carries a `context` object governed by an identified, resolvable schema. Context isn't an optional annotation. It's the point.

**Records, not pairs.** A TRACE record bundles source text, target text, structured context, creation metadata, optional review data, and lifecycle status into a single self-describing unit. It represents a translation _decision_, not just a translation.

**Two independent version tracks.** The core schema (`schema_version`) and domain context schemas (`context_version`) evolve independently. A tool declares compatibility as something like "core 1.0+, software-ui context 1.2+."

**Structure vs semantics.** The JSON Schema handles structural validation (types, required fields, enums, version format). Semantic rules like BCP 47 conformance, language pair distinctness, and context schema resolution are documented in the spec and enforced by tooling.

**Append-only evolution.** Fields and enum values are never removed. New fields are optional or have derivable defaults. Existing records stay valid across schema versions.

**Extensions have a home.** The top-level `extensions` container is a namespaced spot for anything that doesn't belong in the core contract: profile-specific fields, platform metadata, experimental features.

## Who TRACE is for

- **ML researchers and engineers** who need contextually annotated translation data for training, fine-tuning, or evaluation
- **Localization engineers** who want to turn the contextual decisions buried in their translation memories into structured, reusable records
- **Translation tool developers** building context-aware quality estimation, domain adaptation, or review workflows
- **Translators and reviewers** whose contextual expertise currently lives in their heads or in free-text comments, not in structured data

## Current state

TRACE has three foundational artifacts today:

- A draft [TRACE Specification](./TRACE_Spec.md)
- A [Core Record JSON Schema](./schemas/trace/core/v1.0.json)
- A [Context Meta-Schema](./schemas/trace/context/core/v1.0.json)

Work in progress:

- First official context schema (`software-ui`), informed by real FOSS localization data
- Reference dataset: hand-picked en-US → fr-FR software UI entries from GNOME, personally validated
- Contribution platform (FastAPI + React + PostgreSQL) for non-technical translators to submit and review entries
- Hypomnema integration for TMX/XLIFF conversion

## License

- Specification and schemas: [Apache 2.0](./LICENSE)
- Dataset releases (when available): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
