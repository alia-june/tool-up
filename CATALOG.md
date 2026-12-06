# alia-june capability catalog

Eleven entries: the account machine interface and ten selected capability records across two reviewed batches. Collection and component entries can overlap; this is not a count of distinct implementations or a complete account inventory. Incoming sources and automated intake remain deferred. Emphasis: tools; other capabilities are welcome.

## Categories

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

## This Repository Machine Interface

### id

alia-june.this-repository-machine-interface

### name

This Repository Machine Interface

### owner

alia-june

### categories

- interfaces
- reference_resources

### purpose

Orient AI and heuristic readers to repository navigation and requests.

### when_to_use

- When orienting a repository request through this account's machine-interface front door.

### source

- **repository**: alia-june/this-repository-machine-interface
- **revision**: c0a234fb76787670f621360549dba66c606bcbe1
- **url**: https://github.com/alia-june/this-repository-machine-interface
- **evidence**: https://github.com/alia-june/this-repository-machine-interface/blob/c0a234fb76787670f621360549dba66c606bcbe1/README.md ; https://github.com/alia-june/this-repository-machine-interface/blob/c0a234fb76787670f621360549dba66c606bcbe1/ai.landing.pad.low-mem.json

### usage_entry_point

https://github.com/alia-june/this-repository-machine-interface/blob/c0a234fb76787670f621360549dba66c606bcbe1/ai.landing.pad.low-mem.json

### prerequisites

- Read the source entry point and resolve the route required for the request.
- Establish applicable authority and local request context before dependent operations.

### related_capabilities

None recorded.

### status

- **source_stated**: reference_only
- **availability**: Public orientation documents are available; listing does not establish an executable service.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: c0a234fb76787670f621360549dba66c606bcbe1
- **scope**: Source README and compact AI landing record reviewed; source links checked. No runtime admission or execution tested.


## Image Data Transformation Tools

### id

alia-june.image-data-transformation-tools

### name

Image Data Transformation Tools

### owner

alia-june

### categories

- tools

### purpose

Create separate image derivatives, minimize supported metadata, and add restricted metadata profiles with JSON receipts and file manifests.

### when_to_use

- When converting images to PNG or opt-in WebP, or preparing a traceable metadata derivative.

### source

- **repository**: alia-june/ready-made-tools
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **url**: https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/image-data-transformation-tools
- **evidence**: https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/image-data-transformation-tools/README.md

### usage_entry_point

https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/image-data-transformation-tools/README.md

### prerequisites

- Python and the package's declared Pillow dependency.
- Use fresh, separate output directories and inspect per-file manifests.

### related_capabilities

None recorded.

### status

- **source_stated**: Local prototype; source reports 14 passing tests on Linux.
- **availability**: Published local tools; cross-platform validation is not established. Partial failures do not imply rollback; metadata minimization is not anonymization.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **scope**: Documentation and source-reference verification only: package README reviewed and matched to the pinned revision. Historical test claims are source-reported; no packages installed or programs executed in this review.


## Lattice Image Data Adapter

### id

alia-june.lattice-image-data-adapter

### name

Lattice Image Data Adapter

### owner

alia-june

### categories

- adapters
- tools

### purpose

Validate a supported image-request envelope and wrap its payload in the staged Lattice request format.

### when_to_use

- When preparing a contract-only image request for inspection or a separately verified future handoff.

### source

- **repository**: alia-june/ready-made-tools
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **url**: https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/lattice-image-data-adapter
- **evidence**: https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/lattice-image-data-adapter/README.md

### usage_entry_point

https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/lattice-image-data-adapter/README.md

### prerequisites

- Python standard library.
- Supply a supported protocol and registered operation in a UTF-8 JSON request.

### related_capabilities

- alia-june.image-data-transformation-tools

### status

- **source_stated**: Runnable Python prototype; request preparation only.
- **availability**: Returns PREPARED_CONTRACT_ONLY. No image processing, transport, or Lattice runtime is supplied. Envelope validation does not validate operation-specific payload correctness.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **scope**: Documentation and source-reference verification only: package README reviewed and matched to the pinned revision. Historical test claims are source-reported; no packages installed or programs executed in this review.


## Code-Lexigraph 0.1.0

### id

alia-june.code-lexigraph

### name

Code-Lexigraph 0.1.0

### owner

alia-june

### categories

- tools

### purpose

Construct Python source, a readable contract, and trace records from a declared JSON bundle under the fixed L01 profile.

### when_to_use

- When tracing a supported declared construction into generated source and contract records.

### source

- **repository**: alia-june/ready-made-tools
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **url**: https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/code-lexigraph
- **evidence**: https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/code-lexigraph/README.md

### usage_entry_point

https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/code-lexigraph/README.md

### prerequisites

- Python standard library.
- Use the supported L01 bundle format; choose a fresh directory if requesting output files.

### related_capabilities

None recorded.

### status

- **source_stated**: 0.1.0 source kit; fixed-profile construction demonstrator.
- **availability**: Generated Python is not executed. Packaging smoke checks do not prove semantics or supply missing business rules. Imported implementation is MIT OR Apache-2.0; packaging has its own MIT notice.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **scope**: Documentation and source-reference verification only: package README reviewed and matched to the pinned revision. Historical test claims are source-reported; no packages installed or programs executed in this review.


## NLP Offline Interpreter 0.1.1rc1

### id

alia-june.nlp-offline-interpreter

### name

NLP Offline Interpreter 0.1.1rc1

### owner

alia-june

### categories

- tools
- libraries

### purpose

Analyze bounded text structure in basic mode and preserve unresolved interpretation candidates without command dispatch.

### when_to_use

- When inspecting text tokens, spans, structural information, or an unsupported interpretation request.

### source

- **repository**: alia-june/ready-made-tools
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **url**: https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/nlp-offline-interpreter
- **evidence**: https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/nlp-offline-interpreter/README.md

### usage_entry_point

https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/nlp-offline-interpreter/README.md

### prerequisites

- Python 3.11 or newer.
- Expose only the kit's src directory on the module path as described by its source guide.

### related_capabilities

None recorded.

### status

- **source_stated**: 0.1.1rc1 standalone source kit; basic mode available.
- **availability**: Normal suite integration is not bundled; standalone integration-check exit code 4 is expected. No wheel or installer is included. No natural-language action resolution or execution authority. Imported modules retain MIT OR Apache-2.0 terms.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **scope**: Documentation and source-reference verification only: package README reviewed and matched to the pinned revision. Historical test claims are source-reported; no packages installed or programs executed in this review.


## Recovery Data Tools

### id

alia-june.recovery-data-tools

### name

Recovery Data Tools

### owner

alia-june

### categories

- tools
- libraries

### purpose

Provide seven independent primitives for object description, bounded graph inspection and copying, exception normalization, and caller-managed native byte operations.

### when_to_use

- When selecting a small inspection or copy primitive with an explicit component contract.

### source

- **repository**: alia-june/ready-made-tools
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **url**: https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/recovery-data-tools
- **evidence**: https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/recovery-data-tools/README.md

### usage_entry_point

https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/recovery-data-tools/README.md

### prerequisites

- Python utilities require a trusted interpreter and stable inputs.
- Native C11 components require valid caller-owned memory; read the selected component's contract.

### related_capabilities

None recorded.

### status

- **source_stated**: Limited Linux-tested MIT source preview, dated 2026-12-01.
- **availability**: Collection-level entry for seven utilities, not a full recovery runtime. No independent Windows or macOS testing is reported. No execution isolation, retry authority, or memory-ownership verification.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **scope**: Documentation and source-reference verification only: package README reviewed and matched to the pinned revision. Historical test claims are source-reported; no packages installed or programs executed in this review.


## Discovery Verification Tools

### id

alia-june.discovery-verification-tools

### name

Discovery Verification Tools

### owner

alia-june

### categories

- tools
- adapters

### purpose

Verify restricted discovery archives, assess supplied policy evidence, and compose checks through a policy archive adapter.

### when_to_use

- When checking captured discovery evidence against retained pins and policy predicates.

### source

- **repository**: alia-june/ready-made-tools
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **url**: https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/discovery-verification-tools
- **evidence**: https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/discovery-verification-tools/README.md

### usage_entry_point

https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/discovery-verification-tools/README.md

### prerequisites

- Python standard library; archive CLI uses POSIX file-read facilities and requires a trusted parent directory.
- Supply the restricted ZIP profile and independently retained history, journal-tip, and commitment-record pins.

### related_capabilities

None recorded.

### status

- **source_stated**: Read-only source preview; Discovery Validator v0.8.0 lineage.
- **availability**: No acquisition, extraction, payload execution, capture authentication, or publication authority. Historical integrated tests are not bundled standalone tests. No new license grant is supplied.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **scope**: Source documentation reviewed and matched to the pinned revision; references checked. Historical validation is source-reported. No installations, runtime tests, acquisition, or database creation performed in this review.


## Workspace Evidence Tools

### id

alia-june.workspace-evidence-tools

### name

Workspace Evidence Tools

### owner

alia-june

### categories

- tools
- adapters
- libraries

### purpose

Provide ten independent components for byte verification, admission, claim assessment, canonical data, decoding, observation, report validation, and modeled obligations.

### when_to_use

- When choosing an evidence or data component with an explicit input/output contract.

### source

- **repository**: alia-june/ready-made-tools
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **url**: https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools
- **evidence**: https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/README.md

### usage_entry_point

https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/README.md

### prerequisites

- Python standard library; component requirements vary.
- Linux observation requires Linux capabilities; SQLite decoding requires deserialize support; transaction glue requires Python 3.12+ APIs.
- Use dedicated scratch databases for database-writing components.

### related_capabilities

- alia-june.workspace-evidence-tools.ledger-transaction-glue
- alia-june.workspace-evidence-tools.detached-representation-decoder

### status

- **source_stated**: Ten independent MIT research tools and adapters; source distribution.
- **availability**: No installer, shared dispatcher, or automatically connected pipeline. Admission and quorum descriptor orders differ; no adapter between them is supplied. Recorded qualification is historical Linux evidence.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **scope**: Source documentation reviewed and matched to the pinned revision; references checked. Historical validation is source-reported. No installations, runtime tests, acquisition, or database creation performed in this review.


## Tool Factory

### id

alia-june.tool-factory

### name

Tool Factory

### owner

alia-june

### categories

- tools
- libraries
- reference_resources

### purpose

Index four research editions with sixteen selected data, lexical, exact-mathematics, and numerical-evidence interfaces.

### when_to_use

- When locating an interface for canonical data, lexical proposals, exact computation, or bounded numerical assessment.

### source

- **repository**: alia-june/ready-made-tools
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **url**: https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/tool-factory
- **evidence**: https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/tool-factory/README.md

### usage_entry_point

https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/tool-factory/README.md

### prerequisites

- Preserve edition layouts and inspect the selected interface contract.
- Dependencies vary: standard library, mpmath, or NumPy plus mpmath; recorded runtime is Python 3.13.5.
- Use reviewed finite inputs in an externally isolated unprivileged environment.

### related_capabilities

None recorded.

### status

- **source_stated**: v0.1.0 public research previews; four independent editions.
- **availability**: Not an installable factory, sandbox, or production system. Finite fixture assertions do not prove comprehensive resource containment. First-party MIT notices and external dependency terms apply.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **scope**: Source documentation reviewed and matched to the pinned revision; references checked. Historical validation is source-reported. No installations, runtime tests, acquisition, or database creation performed in this review.


## Ledger Transaction Glue

### id

alia-june.workspace-evidence-tools.ledger-transaction-glue

### name

Ledger Transaction Glue

### owner

alia-june

### categories

- adapters
- libraries

### purpose

Wrap modeled obligation-ledger operations in guarded scratch SQLite transaction handling.

### when_to_use

- When evaluating initialize, begin, advance, or pending through the optional guarded ledger adapter.

### source

- **repository**: alia-june/ready-made-tools
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **url**: https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/ledger-transaction-glue
- **evidence**: https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/ledger-transaction-glue/README.md

### usage_entry_point

https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/ledger-transaction-glue/README.md

### prerequisites

- Python 3.12+ SQLite autocommit API and retained obligations.py dependency.
- Use a new dedicated exclusively owned scratch database.
- Only exact sqlite3.Connection instances with legacy transaction control, non-None isolation level, and no active transaction are admitted.

### related_capabilities

- alia-june.workspace-evidence-tools

### status

- **source_stated**: G02 optional research adapter; historical Linux qualification.
- **availability**: Checks do not establish ownership, schema integrity, exclusive access, physical durability, or rollback-failure behavior. No process actions, actual resource release, authentication, or recovery authority.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **scope**: Source documentation reviewed and matched to the pinned revision; references checked. Historical validation is source-reported. No installations, runtime tests, acquisition, or database creation performed in this review.


## Detached Representation Decoder

### id

alia-june.workspace-evidence-tools.detached-representation-decoder

### name

Detached Representation Decoder

### owner

alia-june

### categories

- tools
- libraries

### purpose

Decode supplied immutable JSONL, typed XML, or rollback-profile SQLite byte chunks into a normalized bundle.

### when_to_use

- When decoding supplied bytes against an independently accepted size and digest.

### source

- **repository**: alia-june/ready-made-tools
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **url**: https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/detached-representation-decoder
- **evidence**: https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/detached-representation-decoder/README.md

### usage_entry_point

https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/workspace-evidence-tools/detached-representation-decoder/README.md

### prerequisites

- Python and retained dwsk009 runtime modules.
- SQLite mode requires deserialize support.
- Supply immutable chunks, expected size and SHA-256; follow representation-specific limits.

### related_capabilities

- alia-june.workspace-evidence-tools

### status

- **source_stated**: Research decoder; detached in-memory runtime API.
- **availability**: No acquisition or recovery action. Native parser work and allocations are not comprehensively bounded; no hostile-input sandbox or WAL support. Path-writing fixture helpers are test-only. Normalized results remain mutable.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 1b8bee004216936fcadf46d73245b34ca99fad1e
- **scope**: Source documentation reviewed and matched to the pinned revision; references checked. Historical validation is source-reported. No installations, runtime tests, acquisition, or database creation performed in this review.

