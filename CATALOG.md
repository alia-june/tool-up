# alia-june capability catalog

Eleven entries: the account machine interface and ten selected capability records across two reviewed batches. Collection and component entries can overlap; this is not a count of distinct implementations or a complete account inventory. Incoming sources and automated intake remain deferred.

Emphasis: **tools**. Sections organize browsing by task; the category labels on each record describe its kinds and can overlap. Each record appears once. Read its status, prerequisites, and pinned source before dependent work.

## Contents

- [Orientation and interfaces](#orientation-and-interfaces)
  - [This Repository Machine Interface](#cap-alia-june-this-repository-machine-interface)
- [Image tools and adapters](#image-tools-and-adapters)
  - [Image Data Transformation Tools](#cap-alia-june-image-data-transformation-tools)
  - [Lattice Image Data Adapter](#cap-alia-june-lattice-image-data-adapter)
- [Text and code tools](#text-and-code-tools)
  - [Code-Lexigraph 0.1.0](#cap-alia-june-code-lexigraph)
  - [NLP Offline Interpreter 0.1.1rc1](#cap-alia-june-nlp-offline-interpreter)
- [Data and evidence tools](#data-and-evidence-tools)
  - [Recovery Data Tools](#cap-alia-june-recovery-data-tools)
  - [Discovery Verification Tools](#cap-alia-june-discovery-verification-tools)
  - [Workspace Evidence Tools](#cap-alia-june-workspace-evidence-tools)
  - [Detached Representation Decoder](#cap-alia-june-workspace-evidence-tools-detached-representation-decoder)
  - [Ledger Transaction Glue](#cap-alia-june-workspace-evidence-tools-ledger-transaction-glue)
- [Research tool collections](#research-tool-collections)
  - [Tool Factory](#cap-alia-june-tool-factory)
- [Category definitions](#category-definitions)

## Orientation and interfaces

<a name="cap-alia-june-this-repository-machine-interface"></a>

### This Repository Machine Interface

Orient AI and heuristic readers to repository navigation and requests.

**Identity:** alia-june.this-repository-machine-interface  
**Name:** This Repository Machine Interface  
**Owner:** alia-june  
**Categories:** interfaces, reference_resources

**When to use**

- When orienting a repository request through this account's machine-interface front door.

**Prerequisites**

- Read the source entry point and resolve the route required for the request.
- Establish applicable authority and local request context before dependent operations.

**Start here:** [Source usage entry point](https://github.com/alia-june/this-repository-machine-interface/blob/c0a234fb76787670f621360549dba66c606bcbe1/ai.landing.pad.low-mem.json)

**Source**

- Repository: alia-june/this-repository-machine-interface
- Revision: c0a234fb76787670f621360549dba66c606bcbe1
- Location: [Pinned source location](https://github.com/alia-june/this-repository-machine-interface)
- Evidence 1: [Source document](https://github.com/alia-june/this-repository-machine-interface/blob/c0a234fb76787670f621360549dba66c606bcbe1/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/this-repository-machine-interface/blob/c0a234fb76787670f621360549dba66c606bcbe1/ai.landing.pad.low-mem.json)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: reference_only
- Availability: Public orientation documents are available; listing does not establish an executable service.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: c0a234fb76787670f621360549dba66c606bcbe1
- Scope: Source README and compact AI landing record reviewed; source links checked. No runtime admission or execution tested.

[Back to contents](#contents)

## Image tools and adapters

<a name="cap-alia-june-image-data-transformation-tools"></a>

### Image Data Transformation Tools

Create separate image derivatives, minimize supported metadata, and add restricted metadata profiles with JSON receipts and file manifests.

**Identity:** alia-june.image-data-transformation-tools  
**Name:** Image Data Transformation Tools  
**Owner:** alia-june  
**Categories:** tools

**When to use**

- When converting images to PNG or opt-in WebP, or preparing a traceable metadata derivative.

**Prerequisites**

- Python and the package's declared Pillow dependency.
- Use fresh, separate output directories and inspect per-file manifests.

**Start here:** [Source usage entry point](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/image-data-transformation-tools/README.md)

**Source**

- Repository: alia-june/ready-made-tools
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Location: [Pinned source location](https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/image-data-transformation-tools)
- Evidence 1: [Source document](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/image-data-transformation-tools/README.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: Local prototype; source reports 14 passing tests on Linux.
- Availability: Published local tools; cross-platform validation is not established. Partial failures do not imply rollback; metadata minimization is not anonymization.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Scope: Documentation and source-reference verification only: package README reviewed and matched to the pinned revision. Historical test claims are source-reported; no packages installed or programs executed in this review.

[Back to contents](#contents)

<a name="cap-alia-june-lattice-image-data-adapter"></a>

### Lattice Image Data Adapter

Validate a supported image-request envelope and wrap its payload in the staged Lattice request format.

**Identity:** alia-june.lattice-image-data-adapter  
**Name:** Lattice Image Data Adapter  
**Owner:** alia-june  
**Categories:** adapters, tools

**When to use**

- When preparing a contract-only image request for inspection or a separately verified future handoff.

**Prerequisites**

- Python standard library.
- Supply a supported protocol and registered operation in a UTF-8 JSON request.

**Start here:** [Source usage entry point](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/lattice-image-data-adapter/README.md)

**Source**

- Repository: alia-june/ready-made-tools
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Location: [Pinned source location](https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/lattice-image-data-adapter)
- Evidence 1: [Source document](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/lattice-image-data-adapter/README.md)

**Related capabilities**

- [Image Data Transformation Tools](#cap-alia-june-image-data-transformation-tools) — alia-june.image-data-transformation-tools

**Status and limits**

- Source-stated status: Runnable Python prototype; request preparation only.
- Availability: Returns PREPARED_CONTRACT_ONLY. No image processing, transport, or Lattice runtime is supplied. Envelope validation does not validate operation-specific payload correctness.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Scope: Documentation and source-reference verification only: package README reviewed and matched to the pinned revision. Historical test claims are source-reported; no packages installed or programs executed in this review.

[Back to contents](#contents)

## Text and code tools

<a name="cap-alia-june-code-lexigraph"></a>

### Code-Lexigraph 0.1.0

Construct Python source, a readable contract, and trace records from a declared JSON bundle under the fixed L01 profile.

**Identity:** alia-june.code-lexigraph  
**Name:** Code-Lexigraph 0.1.0  
**Owner:** alia-june  
**Categories:** tools

**When to use**

- When tracing a supported declared construction into generated source and contract records.

**Prerequisites**

- Python standard library.
- Use the supported L01 bundle format; choose a fresh directory if requesting output files.

**Start here:** [Source usage entry point](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/code-lexigraph/README.md)

**Source**

- Repository: alia-june/ready-made-tools
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Location: [Pinned source location](https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/code-lexigraph)
- Evidence 1: [Source document](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/code-lexigraph/README.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: 0.1.0 source kit; fixed-profile construction demonstrator.
- Availability: Generated Python is not executed. Packaging smoke checks do not prove semantics or supply missing business rules. Imported implementation is MIT OR Apache-2.0; packaging has its own MIT notice.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Scope: Documentation and source-reference verification only: package README reviewed and matched to the pinned revision. Historical test claims are source-reported; no packages installed or programs executed in this review.

[Back to contents](#contents)

<a name="cap-alia-june-nlp-offline-interpreter"></a>

### NLP Offline Interpreter 0.1.1rc1

Analyze bounded text structure in basic mode and preserve unresolved interpretation candidates without command dispatch.

**Identity:** alia-june.nlp-offline-interpreter  
**Name:** NLP Offline Interpreter 0.1.1rc1  
**Owner:** alia-june  
**Categories:** tools, libraries

**When to use**

- When inspecting text tokens, spans, structural information, or an unsupported interpretation request.

**Prerequisites**

- Python 3.11 or newer.
- Expose only the kit's src directory on the module path as described by its source guide.

**Start here:** [Source usage entry point](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/nlp-offline-interpreter/README.md)

**Source**

- Repository: alia-june/ready-made-tools
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Location: [Pinned source location](https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/nlp-offline-interpreter)
- Evidence 1: [Source document](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/nlp-offline-interpreter/README.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: 0.1.1rc1 standalone source kit; basic mode available.
- Availability: Normal suite integration is not bundled; standalone integration-check exit code 4 is expected. No wheel or installer is included. No natural-language action resolution or execution authority. Imported modules retain MIT OR Apache-2.0 terms.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Scope: Documentation and source-reference verification only: package README reviewed and matched to the pinned revision. Historical test claims are source-reported; no packages installed or programs executed in this review.

[Back to contents](#contents)

## Data and evidence tools

Workspace Evidence Tools is a collection; the decoder and ledger adapter below it are separately indexed components. Their records overlap the collection's coverage and do not add independent implementations.

<a name="cap-alia-june-recovery-data-tools"></a>

### Recovery Data Tools

Provide seven independent primitives for object description, bounded graph inspection and copying, exception normalization, and caller-managed native byte operations.

**Identity:** alia-june.recovery-data-tools  
**Name:** Recovery Data Tools  
**Owner:** alia-june  
**Categories:** tools, libraries

**When to use**

- When selecting a small inspection or copy primitive with an explicit component contract.

**Prerequisites**

- Python utilities require a trusted interpreter and stable inputs.
- Native C11 components require valid caller-owned memory; read the selected component's contract.

**Start here:** [Source usage entry point](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/recovery-data-tools/README.md)

**Source**

- Repository: alia-june/ready-made-tools
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Location: [Pinned source location](https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/recovery-data-tools)
- Evidence 1: [Source document](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/recovery-data-tools/README.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: Limited Linux-tested MIT source preview, dated 2026-12-01.
- Availability: Collection-level entry for seven utilities, not a full recovery runtime. No independent Windows or macOS testing is reported. No execution isolation, retry authority, or memory-ownership verification.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Scope: Documentation and source-reference verification only: package README reviewed and matched to the pinned revision. Historical test claims are source-reported; no packages installed or programs executed in this review.

[Back to contents](#contents)

<a name="cap-alia-june-discovery-verification-tools"></a>

### Discovery Verification Tools

Verify restricted discovery archives, assess supplied policy evidence, and compose checks through a policy archive adapter.

**Identity:** alia-june.discovery-verification-tools  
**Name:** Discovery Verification Tools  
**Owner:** alia-june  
**Categories:** tools, adapters

**When to use**

- When checking captured discovery evidence against retained pins and policy predicates.

**Prerequisites**

- Python standard library; archive CLI uses POSIX file-read facilities and requires a trusted parent directory.
- Supply the restricted ZIP profile and independently retained history, journal-tip, and commitment-record pins.

**Start here:** [Source usage entry point](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/discovery-verification-tools/README.md)

**Source**

- Repository: alia-june/ready-made-tools
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Location: [Pinned source location](https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/discovery-verification-tools)
- Evidence 1: [Source document](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/discovery-verification-tools/README.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: Read-only source preview; Discovery Validator v0.8.0 lineage.
- Availability: No acquisition, extraction, payload execution, capture authentication, or publication authority. Historical integrated tests are not bundled standalone tests. No new license grant is supplied.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Scope: Source documentation reviewed and matched to the pinned revision; references checked. Historical validation is source-reported. No installations, runtime tests, acquisition, or database creation performed in this review.

[Back to contents](#contents)

<a name="cap-alia-june-workspace-evidence-tools"></a>

### Workspace Evidence Tools

Provide ten independent components for byte verification, admission, claim assessment, canonical data, decoding, observation, report validation, and modeled obligations.

**Identity:** alia-june.workspace-evidence-tools  
**Name:** Workspace Evidence Tools  
**Owner:** alia-june  
**Categories:** tools, adapters, libraries

**When to use**

- When choosing an evidence or data component with an explicit input/output contract.

**Prerequisites**

- Python standard library; component requirements vary.
- Linux observation requires Linux capabilities; SQLite decoding requires deserialize support; transaction glue requires Python 3.12+ APIs.
- Use dedicated scratch databases for database-writing components.

**Start here:** [Source usage entry point](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/README.md)

**Source**

- Repository: alia-june/ready-made-tools
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Location: [Pinned source location](https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools)
- Evidence 1: [Source document](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/README.md)

**Related capabilities**

- [Ledger Transaction Glue](#cap-alia-june-workspace-evidence-tools-ledger-transaction-glue) — alia-june.workspace-evidence-tools.ledger-transaction-glue
- [Detached Representation Decoder](#cap-alia-june-workspace-evidence-tools-detached-representation-decoder) — alia-june.workspace-evidence-tools.detached-representation-decoder

**Status and limits**

- Source-stated status: Ten independent MIT research tools and adapters; source distribution.
- Availability: No installer, shared dispatcher, or automatically connected pipeline. Admission and quorum descriptor orders differ; no adapter between them is supplied. Recorded qualification is historical Linux evidence.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Scope: Source documentation reviewed and matched to the pinned revision; references checked. Historical validation is source-reported. No installations, runtime tests, acquisition, or database creation performed in this review.

[Back to contents](#contents)

<a name="cap-alia-june-workspace-evidence-tools-detached-representation-decoder"></a>

### Detached Representation Decoder

Decode supplied immutable JSONL, typed XML, or rollback-profile SQLite byte chunks into a normalized bundle.

**Identity:** alia-june.workspace-evidence-tools.detached-representation-decoder  
**Name:** Detached Representation Decoder  
**Owner:** alia-june  
**Categories:** tools, libraries

**When to use**

- When decoding supplied bytes against an independently accepted size and digest.

**Prerequisites**

- Python and retained dwsk009 runtime modules.
- SQLite mode requires deserialize support.
- Supply immutable chunks, expected size and SHA-256; follow representation-specific limits.

**Start here:** [Source usage entry point](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/detached-representation-decoder/README.md)

**Source**

- Repository: alia-june/ready-made-tools
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Location: [Pinned source location](https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/detached-representation-decoder)
- Evidence 1: [Source document](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/detached-representation-decoder/README.md)

**Related capabilities**

- [Workspace Evidence Tools](#cap-alia-june-workspace-evidence-tools) — alia-june.workspace-evidence-tools

**Status and limits**

- Source-stated status: Research decoder; detached in-memory runtime API.
- Availability: No acquisition or recovery action. Native parser work and allocations are not comprehensively bounded; no hostile-input sandbox or WAL support. Path-writing fixture helpers are test-only. Normalized results remain mutable.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Scope: Source documentation reviewed and matched to the pinned revision; references checked. Historical validation is source-reported. No installations, runtime tests, acquisition, or database creation performed in this review.

[Back to contents](#contents)

<a name="cap-alia-june-workspace-evidence-tools-ledger-transaction-glue"></a>

### Ledger Transaction Glue

Wrap modeled obligation-ledger operations in guarded scratch SQLite transaction handling.

**Identity:** alia-june.workspace-evidence-tools.ledger-transaction-glue  
**Name:** Ledger Transaction Glue  
**Owner:** alia-june  
**Categories:** adapters, libraries

**When to use**

- When evaluating initialize, begin, advance, or pending through the optional guarded ledger adapter.

**Prerequisites**

- Python 3.12+ SQLite autocommit API and retained obligations.py dependency.
- Use a new dedicated exclusively owned scratch database.
- Only exact sqlite3.Connection instances with legacy transaction control, non-None isolation level, and no active transaction are admitted.

**Start here:** [Source usage entry point](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/ledger-transaction-glue/README.md)

**Source**

- Repository: alia-june/ready-made-tools
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Location: [Pinned source location](https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/ledger-transaction-glue)
- Evidence 1: [Source document](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/ledger-transaction-glue/README.md)

**Related capabilities**

- [Workspace Evidence Tools](#cap-alia-june-workspace-evidence-tools) — alia-june.workspace-evidence-tools

**Status and limits**

- Source-stated status: G02 optional research adapter; historical Linux qualification.
- Availability: Checks do not establish ownership, schema integrity, exclusive access, physical durability, or rollback-failure behavior. No process actions, actual resource release, authentication, or recovery authority.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Scope: Source documentation reviewed and matched to the pinned revision; references checked. Historical validation is source-reported. No installations, runtime tests, acquisition, or database creation performed in this review.

[Back to contents](#contents)

## Research tool collections

<a name="cap-alia-june-tool-factory"></a>

### Tool Factory

Index four research editions with sixteen selected data, lexical, exact-mathematics, and numerical-evidence interfaces.

**Identity:** alia-june.tool-factory  
**Name:** Tool Factory  
**Owner:** alia-june  
**Categories:** tools, libraries, reference_resources

**When to use**

- When locating an interface for canonical data, lexical proposals, exact computation, or bounded numerical assessment.

**Prerequisites**

- Preserve edition layouts and inspect the selected interface contract.
- Dependencies vary: standard library, mpmath, or NumPy plus mpmath; recorded runtime is Python 3.13.5.
- Use reviewed finite inputs in an externally isolated unprivileged environment.

**Start here:** [Source usage entry point](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/tool-factory/README.md)

**Source**

- Repository: alia-june/ready-made-tools
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Location: [Pinned source location](https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/tool-factory)
- Evidence 1: [Source document](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/tool-factory/README.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: v0.1.0 public research previews; four independent editions.
- Availability: Not an installable factory, sandbox, or production system. Finite fixture assertions do not prove comprehensive resource containment. First-party MIT notices and external dependency terms apply.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Scope: Source documentation reviewed and matched to the pinned revision; references checked. Historical validation is source-reported. No installations, runtime tests, acquisition, or database creation performed in this review.

[Back to contents](#contents)

## Category definitions

These labels are independent of the navigation sections above.

- **tools**: Programs or utilities that perform tasks.
- **skills**: Task guidance packaged for an agent.
- **plugins**: Integration packages exposing capabilities.
- **adapters**: Bridges between interfaces or formats.
- **flows**: Ordered processes connecting activities and capabilities.
- **interfaces**: Entry points and interaction contracts.
- **libraries**: Reusable program components.
- **services**: Capabilities supplied through a service endpoint.
- **templates**: Reusable starting structures.
- **reference_resources**: Material used for orientation or consultation.
- **other**: A source-supported kind outside the current vocabulary; describe it explicitly.
