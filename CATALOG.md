# alia-june capability catalog

34 entries: the account machine interface and 33 selected capability records from six initial batches and a targeted rendering review. Collection, component, and source/package entries can overlap; this is not a count of distinct implementations or a complete account inventory. Incoming sources and automated intake remain deferred.

Emphasis: **tools**. Sections organize browsing by task; category labels describe kinds and can overlap. Each record appears once. Read status, prerequisites, and pinned sources before dependent work.

## Contents

- [Orientation and interfaces](#orientation-and-interfaces)
  - [This Repository Machine Interface](#cap-alia-june-this-repository-machine-interface)
  - [Universal Program Wrapper 0.1.1](#cap-alia-june-universal-program-wrapper)
  - [Scaffold Walker 0.8](#cap-alia-june-scaffold-walker)
  - [CLI Text Engine — Context Switch Autocomplete](#cap-alia-june-cli-text-engine)
  - [Slash Navigator 2.0.4 / R6](#cap-alia-june-slash-navigator)
  - [File Atlas](#cap-alia-june-file-atlas)
- [Image tools and adapters](#image-tools-and-adapters)
  - [Image Data Transformation Tools](#cap-alia-june-image-data-transformation-tools)
  - [Lattice Image Data Adapter](#cap-alia-june-lattice-image-data-adapter)
- [Text and code tools](#text-and-code-tools)
  - [Code-Lexigraph 0.1.0](#cap-alia-june-code-lexigraph)
  - [NLP Offline Interpreter 0.1.1rc1](#cap-alia-june-nlp-offline-interpreter)
  - [SemioTrace v0.2.4](#cap-alia-june-semiotrace)
  - [Natural Language Front End](#cap-alia-june-natural-language-front-end)
- [Data and evidence tools](#data-and-evidence-tools)
  - [Recovery Data Tools](#cap-alia-june-recovery-data-tools)
  - [Discovery Verification Tools](#cap-alia-june-discovery-verification-tools)
  - [Workspace Evidence Tools](#cap-alia-june-workspace-evidence-tools)
  - [Detached Representation Decoder](#cap-alia-june-workspace-evidence-tools-detached-representation-decoder)
  - [Ledger Transaction Glue](#cap-alia-june-workspace-evidence-tools-ledger-transaction-glue)
  - [Offline Handshake Review v0.8.0](#cap-alia-june-offline-handshake-review)
- [Tool instrumentation and composition](#tool-instrumentation-and-composition)
  - [How to Instrument a Tool](#cap-alia-june-tool-instrumentation)
  - [Governed Microserver Transmigration](#cap-alia-june-governed-microserver-transmigration)
  - [Mill Factory](#cap-alia-june-mill-factory)
  - [Production Gate research snapshot — PG-RDG-01](#cap-alia-june-production-gate-research)
  - [ES-xOSG-0 working example](#cap-alia-june-es-xosg-0-example)
  - [Gate build source retrieval kit](#cap-alia-june-gate-source-retrieval-kit)
- [Research tool collections](#research-tool-collections)
  - [Tool Factory](#cap-alia-june-tool-factory)
- [Computation and logic](#computation-and-logic)
  - [MATH.SC-0 v0.8.0](#cap-alia-june-math-sc0)
  - [Holoquary v1.3](#cap-alia-june-holoquary)
- [Storage and document services](#storage-and-document-services)
  - [Amorphous Durable AI Workspace / DWSK 0.1.1](#cap-alia-june-durable-workspace-kit)
  - [Syn-Etabit Transformer — Textual](#cap-alia-june-syn-etabit-transformer-textual)
- [Schemas and architecture references](#schemas-and-architecture-references)
  - [Etabit Schema](#cap-alia-june-etabit-schema)
  - [sf-Edabit / sf-AmorphDataDrive](#cap-alia-june-sf-amorph-data-drive)
- [ReShade lighting and protection](#reshade-lighting-and-protection)
  - [Twin Lantern — Cracked Crystal](#cap-alia-june-twin-lantern-cracked-crystal)
  - [Twin Lanterns API 0.1.0](#cap-alia-june-twin-lanterns-api)
  - [Fog / Light Guard V2](#cap-alia-june-fog-light-guard-v2)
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

<a name="cap-alia-june-universal-program-wrapper"></a>

### Universal Program Wrapper 0.1.1

Expose explicitly declared program operations through JSON discovery, input checks, configured adapter invocation, and structured outcomes.

**Identity:** alia-june.universal-program-wrapper  
**Name:** Universal Program Wrapper 0.1.1  
**Owner:** alia-june  
**Categories:** interfaces, adapters, tools

**When to use**

- When a caller needs a common JSON boundary around a reviewed CLI program or registered native handler.

**Prerequisites**

- Python 3.11+ standard library.
- For legacy dispatch, configure the exact host-valid executable path and separately inspect and authorize the program.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/universal-program-wrapper/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/universal-program-wrapper)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/universal-program-wrapper/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/universal-program-wrapper/PUBLICATION_NOTES.md)
- Evidence 3: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/universal-program-wrapper/REPAIR_VALIDATION.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: Standalone 0.1.1 reference kit; protocol upw/0.1.
- Availability: The repair report records 34 synthetic tests passing on Windows/CPython 3.14.3. No descendant-process containment, native-handler timeout/memory containment, or enforcement of declared side effects. Publication does not grant execution authority.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source documents and pinned references reviewed; repository visibility checked. Historical test results are source-reported. No installation, program execution, dataset acquisition, or runtime validation performed in this catalog review.

[Back to contents](#contents)

<a name="cap-alia-june-scaffold-walker"></a>

### Scaffold Walker 0.8

Edit and navigate a hierarchy with live Markdown projection and JSON import/export.

**Identity:** alia-june.scaffold-walker  
**Name:** Scaffold Walker 0.8  
**Owner:** alia-june  
**Categories:** interfaces, tools

**When to use**

- When authoring a scaffold as editable text branches and leaves.

**Prerequisites**

- Download the versioned HTML and open it in a modern desktop browser.
- Export JSON before moving the file, switching browsers, or clearing browser storage.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/Naked%20Shell/interfaces/scaffold-walker/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/Naked%20Shell/interfaces/scaffold-walker)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/Naked%20Shell/interfaces/scaffold-walker/README.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: 0.8 standalone browser authoring prototype.
- Availability: No installation, build, server, or external library is required. Not a shell interpreter or execution adapter. Browser-local autosave and session undo are not a durable revision history.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source documents and pinned references reviewed; repository visibility checked. Historical test results are source-reported. No installation, program execution, dataset acquisition, or runtime validation performed in this catalog review.

[Back to contents](#contents)

<a name="cap-alia-june-cli-text-engine"></a>

### CLI Text Engine — Context Switch Autocomplete

Provide a command-oriented browser rich-text editor with context autocomplete, history navigation, diagnostics, and optional local server controls.

**Identity:** alia-june.cli-text-engine  
**Name:** CLI Text Engine — Context Switch Autocomplete  
**Owner:** alia-june  
**Categories:** interfaces, tools

**When to use**

- When authoring text through a command-oriented interface without shell execution.

**Prerequisites**

- Serve through a local static server because the UI uses ES modules.
- The included optional server-control launcher uses Python standard library.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/Naked%20Shell/interfaces/cli-text-engine/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/Naked%20Shell/interfaces/cli-text-engine)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/Naked%20Shell/interfaces/cli-text-engine/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/Naked%20Shell/interfaces/cli-text-engine/docs/HARDENING_REVIEW.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: Standalone editor and optional local server-control surface.
- Availability: No shell commands are executed. Recorded core and HTTP tests passed; browser regression was blocked by environment policy, leaving browser geometry, native selection, and autocomplete rendering unverified. Local control headers are not authentication against local malware.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source instructions, supporting status/review documents, and pinned references checked; repository visibility observed public. Historical validation is source-reported. No software installed, applications run, shaders compiled, or capability runtime validation performed in this catalog review.

[Back to contents](#contents)

<a name="cap-alia-june-slash-navigator"></a>

### Slash Navigator 2.0.4 / R6

Navigate directory hierarchies through a keyboard-driven terminal interface with tentative state and synchronized commitment records.

**Identity:** alia-june.slash-navigator  
**Name:** Slash Navigator 2.0.4 / R6  
**Owner:** alia-june  
**Categories:** interfaces, tools

**When to use**

- When inspecting local directories or studying the bounded navigation transaction model.

**Prerequisites**

- Python 3 with curses, sqlite3, and POSIX directory-descriptor operations on a suitable Linux host.
- Persistent history is opt-in and should use trusted storage outside the navigated tree.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/Naked%20Shell/interfaces/slash-navigator/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/Naked%20Shell/interfaces/slash-navigator)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/Naked%20Shell/interfaces/slash-navigator/README.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: 2.0.4 R6 Linux-tested research preview.
- Availability: Native Windows is unsupported; macOS is unverified. Does not change the launching shell directory. Persistent journals write private path metadata. Runtime witness authority and external history anchoring remain open; no filesystem recovery or production certification.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source instructions, supporting status/review documents, and pinned references checked; repository visibility observed public. Historical validation is source-reported. No software installed, applications run, shaders compiled, or capability runtime validation performed in this catalog review.

[Back to contents](#contents)

<a name="cap-alia-june-file-atlas"></a>

### File Atlas

Show parsed file-command intents and separately perform bounded browser listing, text reads, filename search, and literal-text search.

**Identity:** alia-june.file-atlas  
**Name:** File Atlas  
**Owner:** alia-june  
**Categories:** interfaces, tools

**When to use**

- When reviewing a command's meaning before granting a browser read operation.

**Prerequisites**

- Serve the checked-in dist files on loopback; demo needs no personal folder or lexical data.
- Selecting a local folder grants browser read access; use disposable inputs initially.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/nlp-development-suite/projects/file-atlas/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/nlp-development-suite/projects/file-atlas)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/nlp-development-suite/projects/file-atlas/README.md)

**Related capabilities**

- [Natural Language Front End](#cap-alia-june-natural-language-front-end) — alia-june.natural-language-front-end

**Status and limits**

- Source-stated status: Read-only browser prototype with deterministic demo and parser fixtures.
- Availability: No upload, file-write, shell, subprocess, or LLM provider. Bounds and skipped-file reports constrain absence claims. Fixture checks do not certify every browser or filesystem.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source instructions and supporting reports checked at pinned revisions; public repository visibility and overlap with existing records reviewed. Historical validation is source-reported. No installations, skill activation, program execution, live retrieval, database creation, or runtime tests performed in this catalog review.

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

<a name="cap-alia-june-semiotrace"></a>

### SemioTrace v0.2.4

Construct candidate interpretations of structured synthetic text while retaining provenance, alternatives, uncertainty, and optional post-interpretation lexical evidence.

**Identity:** alia-june.semiotrace  
**Name:** SemioTrace v0.2.4  
**Owner:** alia-june  
**Categories:** tools, adapters, reference_resources

**When to use**

- When inspecting bounded interpretation traces or caller-supplied lexical evidence without selecting meaning or dispatching action.

**Prerequisites**

- Python 3.10+ standard library.
- Supply structured synthetic bearers; lexical envelopes are optional and applied after base interpretation.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-Orchestration/blob/7eb73a2b158fdcd95567de6b906617e453d0f261/semiotrace/README.md)

**Source**

- Repository: alia-june/xOSG-Orchestration
- Revision: 7eb73a2b158fdcd95567de6b906617e453d0f261
- Location: [Pinned source location](https://github.com/alia-june/xOSG-Orchestration/tree/7eb73a2b158fdcd95567de6b906617e453d0f261/semiotrace)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-Orchestration/blob/7eb73a2b158fdcd95567de6b906617e453d0f261/semiotrace/README.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: v0.2.4 research prototype with optional lexical-evidence adapter.
- Availability: No OCR, live lexical lookup, general document understanding, meaning selection, or execution authority. Twelve NFX diagnostic fixtures remain expected failures of the minimal interpreter; inherited green fixtures and lexical integration have separate scopes.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 7eb73a2b158fdcd95567de6b906617e453d0f261
- Scope: Source documents and pinned references reviewed; repository visibility checked. Historical test results are source-reported. No installation, program execution, dataset acquisition, or runtime validation performed in this catalog review.

[Back to contents](#contents)

<a name="cap-alia-june-natural-language-front-end"></a>

### Natural Language Front End

Parse controlled English, expose ambiguity, and dispatch registered bounded read-only file commands through a separate planning option.

**Identity:** alia-june.natural-language-front-end  
**Name:** Natural Language Front End  
**Owner:** alia-june  
**Categories:** tools, interfaces, adapters

**When to use**

- When inspecting explicit English-command intents, grammar alternatives, or registered local file operations.

**Prerequisites**

- Python 3.10+ for the basic slice.
- Optional WordNet requires separately installed pinned dependencies and permitted local data.
- Use a selected trusted workspace root; inspect --plan output before dispatch when appropriate.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/nlp-development-suite/projects/natural-language-front-end/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/nlp-development-suite/projects/natural-language-front-end)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/nlp-development-suite/projects/natural-language-front-end/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/nlp-development-suite/projects/natural-language-front-end/OMNI_FRONTEND.md)
- Evidence 3: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/nlp-development-suite/projects/natural-language-front-end/ONLINE_MINING_FULL_PROMPT_2026-09-16.md)

**Related capabilities**

- [File Atlas](#cap-alia-june-file-atlas) — alia-june.file-atlas

**Status and limits**

- Source-stated status: Working controlled-language slice; omni-intent/0.4 remains a generated interface proposal.
- Availability: Does not translate arbitrary English into commands or call a shell/subprocess. Collisions remain unexecuted alternatives. Hostile concurrent filesystem mutation is outside its isolation claim. Historical prompt mining and sister-machine handoffs are separate partial research, not adopted rules.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source instructions and supporting reports checked at pinned revisions; public repository visibility and overlap with existing records reviewed. Historical validation is source-reported. No installations, skill activation, program execution, live retrieval, database creation, or runtime tests performed in this catalog review.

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

<a name="cap-alia-june-offline-handshake-review"></a>

### Offline Handshake Review v0.8.0

Inspect offline handshake, pin, detached-signature, ZIP-guard, and advisory replay-consistency experiments.

**Identity:** alia-june.offline-handshake-review  
**Name:** Offline Handshake Review v0.8.0  
**Owner:** alia-june  
**Categories:** tools, adapters, reference_resources

**When to use**

- When reviewing supplied synthetic handshake evidence against separately accepted inputs.

**Prerequisites**

- Python 3.10+ and the package's declared dependencies.
- Inspect the published v0.8.0 source kit; later local candidates are not downloadable implementations here.

**Start here:** [Source usage entry point](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/offline-handshake-review/README.md)

**Source**

- Repository: alia-june/ready-made-tools
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Location: [Pinned source location](https://github.com/alia-june/ready-made-tools/tree/1b8bee004216936fcadf46d73245b34ca99fad1e/offline-handshake-review)
- Evidence 1: [Source document](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/offline-handshake-review/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/ready-made-tools/blob/1b8bee004216936fcadf46d73245b34ca99fad1e/offline-handshake-review/PUBLIC_VERIFICATION.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: v0.8.0 published source kit; v0.9.0 and v0.10.0 implementation candidates not uploaded.
- Availability: No live authentication, trusted identity, key custody, rollback-resistant authority, or execution permission. SQLite replay records are advisory. Historical local test counts do not establish independent certification or qualify unuploaded versions.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 1b8bee004216936fcadf46d73245b34ca99fad1e
- Scope: Source instructions and supporting reports checked at pinned revisions; public repository visibility and overlap with existing records reviewed. Historical validation is source-reported. No installations, skill activation, program execution, live retrieval, database creation, or runtime tests performed in this catalog review.

[Back to contents](#contents)

## Tool instrumentation and composition

<a name="cap-alia-june-tool-instrumentation"></a>

### How to Instrument a Tool

Inspect one actual tool and design narrowly fitted deterministic support for a named operational burden.

**Identity:** alia-june.tool-instrumentation  
**Name:** How to Instrument a Tool  
**Owner:** alia-june  
**Categories:** flows, reference_resources

**When to use**

- When considering tool-specific instrumentation with visible authority, effects, evidence, and failure boundaries.

**Prerequisites**

- Read the linked living tooling workspace guide before choosing a tool.
- Inspect the selected tool's source, interface, tests, schemas, and governing reports before design.
- Propose and obtain approval for the smallest fitted controller before implementation.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/Instrumentation/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/Instrumentation)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/Instrumentation/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/Instrumentation/WORKSPACE_HOW_TO.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: Published tool-by-tool method with three Mill-controller worked examples.
- Availability: Not a generic controller recipe or universal orchestrator. Examples cover creation, verification, and gate recording only; each later tool needs its own scope and validation.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source documents and pinned references reviewed; repository visibility checked. Historical test results are source-reported. No installation, program execution, dataset acquisition, or runtime validation performed in this catalog review.

[Back to contents](#contents)

<a name="cap-alia-june-governed-microserver-transmigration"></a>

### Governed Microserver Transmigration

Validate explicitly declared microserver and glue manifests through schema, graph, candidate policy preflight, and a separate-code semantic cross-check.

**Identity:** alia-june.governed-microserver-transmigration  
**Name:** Governed Microserver Transmigration  
**Owner:** alia-june  
**Categories:** tools, interfaces, reference_resources

**When to use**

- When reviewing bounded service/glue declarations as research candidates.

**Prerequisites**

- Python 3.10+ and jsonschema.
- Governed Linux execution requires the documented x86-64 namespace facilities and permissions.
- Windows native candidate evaluation requires separately configured isolated test resources and host verification.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/governed-microserver-transmigration/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/governed-microserver-transmigration)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/governed-microserver-transmigration/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/governed-microserver-transmigration/docs/VERIFICATION.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: v0.5 source baseline; candidate-only validation, NOT_ADMITTED.
- Availability: Public source is present in xOSG-prototype, while package documents retain pre-publication wording and runtime NOT_PUBLISHED labels. Public availability does not change candidate disposition. No native Windows containment evidence, automatic arbitrary-code transmigration, cryptographic IPC authentication, or deployment authority.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source documents and pinned references reviewed; repository visibility checked. Historical test results are source-reported. No installation, program execution, dataset acquisition, or runtime validation performed in this catalog review.

[Back to contents](#contents)

<a name="cap-alia-june-mill-factory"></a>

### Mill Factory

Create non-overwriting experimental batches, retain source and evidence, record gates, and check promotion conditions.

**Identity:** alia-june.mill-factory  
**Name:** Mill Factory  
**Owner:** alia-june  
**Categories:** tools, flows, templates

**When to use**

- When organizing a bounded experimental batch with separately retained source, candidate, validation, and decision evidence.

**Prerequisites**

- PowerShell 7 or newer.
- Supply evidence for each non-pending gate and explicit approval evidence for promotion.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/mill-factory/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/mill-factory)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/mill-factory/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/mill-factory/VALIDATION.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: Prototype / generated implementation candidate.
- Availability: Ten recorded bounded controls qualify factory structure and decision behavior, not source truth, semantic correctness, or product fitness. No component license file is included.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source instructions and relevant reports reviewed at pinned revisions; public repository visibility checked. Historical validation is source-reported. No installation, execution, live Windows collection, settings change, or runtime qualification performed for this catalog review.

[Back to contents](#contents)

<a name="cap-alia-june-production-gate-research"></a>

### Production Gate research snapshot — PG-RDG-01

Index orchestration-control research synthesis, decisions, proof obligations, UNKNOWNs, and preserved experiments.

**Identity:** alia-june.production-gate-research  
**Name:** Production Gate research snapshot — PG-RDG-01  
**Owner:** alia-june  
**Categories:** reference_resources, flows

**When to use**

- When studying the research constraints and evidence gaps of proposed interlocking controls.

**Prerequisites**

- Follow the source reading order through synthesis, decisions, proof register, research index, and publication review.
- Keep historical preparation documents distinct from subsequent public availability.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-Orchestration/blob/7eb73a2b158fdcd95567de6b906617e453d0f261/production%20gate/README.md)

**Source**

- Repository: alia-june/xOSG-Orchestration
- Revision: 7eb73a2b158fdcd95567de6b906617e453d0f261
- Location: [Pinned source location](https://github.com/alia-june/xOSG-Orchestration/tree/7eb73a2b158fdcd95567de6b906617e453d0f261/production%20gate)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-Orchestration/blob/7eb73a2b158fdcd95567de6b906617e453d0f261/production%20gate/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/xOSG-Orchestration/blob/7eb73a2b158fdcd95567de6b906617e453d0f261/production%20gate/PUBLICATION_REVIEW.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: PG-RDG-01 published research snapshot; not an operational production gate.
- Availability: Eleven proof obligations and fourteen UNKNOWNs remain open. Publication does not establish instrumentation, adoption, external authority, or production clearance. No license selection is supplied by the historical publication candidate.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 7eb73a2b158fdcd95567de6b906617e453d0f261
- Scope: Source instructions, supporting status/review documents, and pinned references checked; repository visibility observed public. Historical validation is source-reported. No software installed, applications run, shaders compiled, or capability runtime validation performed in this catalog review.

[Back to contents](#contents)

<a name="cap-alia-june-es-xosg-0-example"></a>

### ES-xOSG-0 working example

Classify explicit creation, verification, or gate-controller receipt facts into bounded human-facing states.

**Identity:** alia-june.es-xosg-0-example  
**Name:** ES-xOSG-0 working example  
**Owner:** alia-june  
**Categories:** tools, adapters, reference_resources

**When to use**

- When studying deterministic receipt classification separately from tool invocation and human acceptance.

**Prerequisites**

- Python standard library.
- Supply a supported explicit receipt envelope for one of the three mapped Mill-controller kinds.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/Instrumentation/es-xosg-0/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/Instrumentation/es-xosg-0)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/Instrumentation/es-xosg-0/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/Instrumentation/es-xosg-0/VALIDATION.md)

**Related capabilities**

- [How to Instrument a Tool](#cap-alia-june-tool-instrumentation) — alia-june.tool-instrumentation
- [Mill Factory](#cap-alia-june-mill-factory) — alia-june.mill-factory

**Status and limits**

- Source-stated status: Non-executing Instrumentation working example with synthetic fixture validation.
- Availability: Known-valid fixtures return AWAIT_HUMAN_REVIEW, not acceptance or authority. Does not invoke controllers, write Mill state, retry, schedule, or recover. Not a canonical developmental xOSG-0 stage.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source instructions and supporting reports checked at pinned revisions; public repository visibility and overlap with existing records reviewed. Historical validation is source-reported. No installations, skill activation, program execution, live retrieval, database creation, or runtime tests performed in this catalog review.

[Back to contents](#contents)

<a name="cap-alia-june-gate-source-retrieval-kit"></a>

### Gate build source retrieval kit

Retrieve 26 pinned PG-RDG-01 research input files and create an integrity-checked source bundle and retrieval receipt.

**Identity:** alia-june.gate-source-retrieval-kit  
**Name:** Gate build source retrieval kit  
**Owner:** alia-june  
**Categories:** tools, flows

**When to use**

- When acquiring the explicitly pinned research inputs rather than building an operational gate.

**Prerequisites**

- Python 3.9+ standard library and access to raw.githubusercontent.com.
- Extract the linked kit and choose a non-existing output destination.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-Orchestration/blob/7eb73a2b158fdcd95567de6b906617e453d0f261/build-inputs/README.md)

**Source**

- Repository: alia-june/xOSG-Orchestration
- Revision: 7eb73a2b158fdcd95567de6b906617e453d0f261
- Location: [Pinned source location](https://github.com/alia-june/xOSG-Orchestration/tree/7eb73a2b158fdcd95567de6b906617e453d0f261/build-inputs)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-Orchestration/blob/7eb73a2b158fdcd95567de6b906617e453d0f261/build-inputs/README.md)

**Related capabilities**

- [Production Gate research snapshot — PG-RDG-01](#cap-alia-june-production-gate-research) — alia-june.production-gate-research

**Status and limits**

- Source-stated status: Supplementary research retrieval utility; local fixture validation reported.
- Availability: End-to-end remote retrieval was not performed during preparation. Refuses overwrites and does not execute downloads. No independent security/licensing assurance, runtime correspondence, Production Gate clearance, or Alpha-Lock clearance.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 7eb73a2b158fdcd95567de6b906617e453d0f261
- Scope: Source instructions and supporting reports checked at pinned revisions; public repository visibility and overlap with existing records reviewed. Historical validation is source-reported. No installations, skill activation, program execution, live retrieval, database creation, or runtime tests performed in this catalog review.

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

## Computation and logic

<a name="cap-alia-june-math-sc0"></a>

### MATH.SC-0 v0.8.0

Perform supported deterministic arithmetic, interval calculations, linear algebra, and numerical diagnostics through declared backends.

**Identity:** alia-june.math-sc0  
**Name:** MATH.SC-0 v0.8.0  
**Owner:** alia-june  
**Categories:** tools, libraries, interfaces

**When to use**

- When delegating a supported numerical operation to exact, interval, reference, or native computation.

**Prerequisites**

- Inspect the operation contract and select an available backend.
- Python, JavaScript/Node.js, and optional C/C++ paths have distinct roles and dependencies.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/xosg-0-math-sc0/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/xosg-0-math-sc0)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/xosg-0-math-sc0/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/xosg-0-math-sc0/docs/hardening_and_walls.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: v0.8.0 three-runtime numerical reference implementation.
- Availability: Independent MPFR directed-rounding assurance and real accelerator qualification remain unresolved. Known contracted deterministic failures must not fall through to a guessed web/LLM answer. Numerical evidence is not operational authority.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source instructions and relevant reports reviewed at pinned revisions; public repository visibility checked. Historical validation is source-reported. No installation, execution, live Windows collection, settings change, or runtime qualification performed for this catalog review.

[Back to contents](#contents)

<a name="cap-alia-june-holoquary"></a>

### Holoquary v1.3

Explore bounded deterministic logic, typed numerical computation, explicit uncertainty, and small staged transactions.

**Identity:** alia-june.holoquary  
**Name:** Holoquary v1.3  
**Owner:** alia-june  
**Categories:** libraries, tools, reference_resources

**When to use**

- When inspecting the declared logic and state contracts in a host-tested research substrate.

**Prerequisites**

- C99-capable GCC or Clang and make for the documented host build.
- Select the recovered original or reconstituted source deliberately; retain their separate identities and evidence.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/holoquary/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/holoquary)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/holoquary/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/holoquary/RECONSTITUTION.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: v1.3 host-tested prototype; recovered original and November 8 reconstitution retained separately.
- Availability: Recovered original and reconstruction are not claimed byte-equivalent. Their results do not certify each other. No general recursion, durable crash-safe transactions, physical bare-metal execution, or live UPTI transport is established.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source instructions and relevant reports reviewed at pinned revisions; public repository visibility checked. Historical validation is source-reported. No installation, execution, live Windows collection, settings change, or runtime qualification performed for this catalog review.

[Back to contents](#contents)

## Storage and document services

<a name="cap-alia-june-durable-workspace-kit"></a>

### Amorphous Durable AI Workspace / DWSK 0.1.1

Store canonical records, verify transactional journals, publish checkpoints, and recover from agreeing eligible snapshot representations.

**Identity:** alia-june.durable-workspace-kit  
**Name:** Amorphous Durable AI Workspace / DWSK 0.1.1  
**Owner:** alia-june  
**Categories:** tools, libraries, flows

**When to use**

- When evaluating local evidence-bearing workspace storage and separately targeted recovery.

**Prerequisites**

- Python 3.11+; Windows/Python 3.14 is the recorded tested platform.
- Keep databases and snapshots outside the source export and recover only into a fresh target.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/amorphous-durable-ai-workspace/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/amorphous-durable-ai-workspace)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/amorphous-durable-ai-workspace/README.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: DWSK 0.1.1 source with qualified R4 repairs; standard-library runtime.
- Availability: Current source checks are separate from older installed-wheel evidence. Physical power-loss durability, hostile filesystem races, and external application coordination remain outside the claim. Retain failed/interrupted recovery targets for review.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source instructions and relevant reports reviewed at pinned revisions; public repository visibility checked. Historical validation is source-reported. No installation, execution, live Windows collection, settings change, or runtime qualification performed for this catalog review.

[Back to contents](#contents)

<a name="cap-alia-june-syn-etabit-transformer-textual"></a>

### Syn-Etabit Transformer — Textual

Provide a CPU document model and local compatibility service for transformations, receipts, rendering, and bounded Markdown/DOCX import and export.

**Identity:** alia-june.syn-etabit-transformer-textual  
**Name:** Syn-Etabit Transformer — Textual  
**Owner:** alia-june  
**Categories:** services, tools, adapters, reference_resources

**When to use**

- When studying reference-native document construction or evaluating the retained development service with known findings.

**Prerequisites**

- Compatibility distribution docstream-cpu, module docstream_cpu, version 0.2.0.dev4.
- The prepared environment inherits bundled packages; standalone release packaging remains unfinished.
- Read service contracts and harness findings before use; rendering has separate browser and font requirements.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/syn-etabit-transformer-textual/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/syn-etabit-transformer-textual)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/syn-etabit-transformer-textual/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/syn-etabit-transformer-textual/service/README.md)
- Evidence 3: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/syn-etabit-transformer-textual/service/docs/HARNESS_FINDINGS.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: Development/research capability; retained combined product harness outcome FAILED.
- Availability: Rigid and bounded torture checks pass, but 24 fuzzy cases fail in three groups: CR/LF conversion fidelity, NUL DOCX error handling, and malformed-surrogate dictionary ingestion. Earlier green milestones do not close findings. No proven durable Etabit filesystem or automatic agent integration.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source instructions and relevant reports reviewed at pinned revisions; public repository visibility checked. Historical validation is source-reported. No installation, execution, live Windows collection, settings change, or runtime qualification performed for this catalog review.

[Back to contents](#contents)

## Schemas and architecture references

<a name="cap-alia-june-etabit-schema"></a>

### Etabit Schema

Describe draft multi-drive referential construction with separate representation, interpretation, metadata, and authority roles.

**Identity:** alia-june.etabit-schema  
**Name:** Etabit Schema  
**Owner:** alia-june  
**Categories:** reference_resources, templates

**When to use**

- When inspecting descriptor examples, graph requirements, or research qualification boundaries.

**Prerequisites**

- Read the decision ledger and v0.2 audit reconciliation before proposing descriptor changes.
- Pin the source revision; the schema's moving main-branch identifier is not immutable.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/etabit-schema/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/etabit-schema)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/etabit-schema/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/etabit-schema/docs/V0_2_AUDIT_RECONCILIATION.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: Research descriptors v0.1 and v0.2; DRAFT_NOT_ADMITTED.
- Availability: Shape and graph checks do not implement storage, Cypher authority, metadata isolation, cryptography, or recovery. No working Etabit drive or operational authority controller is established.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source instructions, supporting status/review documents, and pinned references checked; repository visibility observed public. Historical validation is source-reported. No software installed, applications run, shaders compiled, or capability runtime validation performed in this catalog review.

[Back to contents](#contents)

<a name="cap-alia-june-sf-amorph-data-drive"></a>

### sf-Edabit / sf-AmorphDataDrive

Index the locked v0.3 raw-substrate baseline, locked sf-UUID member-identity contract, and unresolved successor direction.

**Identity:** alia-june.sf-amorph-data-drive  
**Name:** sf-Edabit / sf-AmorphDataDrive  
**Owner:** alia-june  
**Categories:** reference_resources

**When to use**

- When reviewing raw-substrate architecture or member-identity requirements without assuming a storage runtime.

**Prerequisites**

- Read locked v0.3 and the locked sf-UUID v0.1 contract before proposing changes.
- Keep current direction and candidate Etabit relationships separate from accepted baseline requirements.

**Start here:** [Source usage entry point](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/sf-amorph-data-drive/README.md)

**Source**

- Repository: alia-june/xOSG-prototype
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Location: [Pinned source location](https://github.com/alia-june/xOSG-prototype/tree/0e76a71299c488998e2caead90da0a1f51c5cca5/sf-amorph-data-drive)
- Evidence 1: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/sf-amorph-data-drive/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/xOSG-prototype/blob/0e76a71299c488998e2caead90da0a1f51c5cca5/sf-amorph-data-drive/docs/SOURCE_BOUNDARY.md)

**Related capabilities**

None recorded.

**Status and limits**

- Source-stated status: Non-production architecture reference; locked baseline and open successor direction.
- Availability: D0 remains raw, flat, ordered, and enumerated; identity and metadata stay outside it. No formatted disk, physical layout, registry runtime, recovery proof, or admitted Etabit integration is established.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 0e76a71299c488998e2caead90da0a1f51c5cca5
- Scope: Source instructions, supporting status/review documents, and pinned references checked; repository visibility observed public. Historical validation is source-reported. No software installed, applications run, shaders compiled, or capability runtime validation performed in this catalog review.

[Back to contents](#contents)

## ReShade lighting and protection

Effect, include API, and capture/restore guard are separate capabilities. The API's Stable 1.4 lineage does not imply that it implements the current Cracked Crystal algorithm.

<a name="cap-alia-june-twin-lantern-cracked-crystal"></a>

### Twin Lantern — Cracked Crystal

Provide the default Twin Lanterns current-frame screen-space indirect-light build with its matching preset and diagnostic controls.

**Identity:** alia-june.twin-lantern-cracked-crystal  
**Name:** Twin Lantern — Cracked Crystal  
**Owner:** alia-june  
**Categories:** tools, plugins

**When to use**

- When evaluating the current default bounded lighting effect and installation procedure.

**Prerequisites**

- Compatible ReShade installation, working depth configuration, and matching shader/include set.
- Keep installed ReShade.fxh; replace the existing lunar_flower_spoke_lab folder rather than installing a duplicate.
- Load the matching Cracked Crystal preset; existing saved presets retain their own values.

**Start here:** [Source usage entry point](https://github.com/alia-june/Lunar-Flower/blob/2eb2d535727cb522f9cef7c4a307b9140fe199b4/Twin-Lanterns/Cracked-Crystal/README.md)

**Source**

- Repository: alia-june/Lunar-Flower
- Revision: 2eb2d535727cb522f9cef7c4a307b9140fe199b4
- Location: [Pinned source location](https://github.com/alia-june/Lunar-Flower/tree/2eb2d535727cb522f9cef7c4a307b9140fe199b4/Twin-Lanterns/Cracked-Crystal)
- Evidence 1: [Source document](https://github.com/alia-june/Lunar-Flower/blob/2eb2d535727cb522f9cef7c4a307b9140fe199b4/Twin-Lanterns/Cracked-Crystal/README.md)
- Evidence 2: [Source document](https://github.com/alia-june/Lunar-Flower/blob/2eb2d535727cb522f9cef7c4a307b9140fe199b4/Twin-Lanterns/Cracked-Crystal/VALIDATION.json)

**Related capabilities**

- [Twin Lanterns API 0.1.0](#cap-alia-june-twin-lanterns-api) — alia-june.twin-lanterns-api
- [Fog / Light Guard V2](#cap-alia-june-fog-light-guard-v2) — alia-june.fog-light-guard-v2

**Status and limits**

- Source-stated status: Default preset 04 build; public identity of tested Spoke Lab 2 shader/settings.
- Availability: Implements 3-to-2 stages, not the planned third stage; no temporal history or off-screen geometry recovery. FX parsing/SM5 HLSL generation passed, but native driver compilation, controlled GPU timing, and environment visual verification are not established. Owner preference is feedback, not controlled performance evidence.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 2eb2d535727cb522f9cef7c4a307b9140fe199b4
- Scope: Pinned source guidance and relevant validation checked. Preset catalog methodology reviewed through a bounded opening sample, not a row-by-row audit. Historical checks and owner feedback remain source-reported. No binary download, installation, shader compile, GPU timing, or application execution performed.

[Back to contents](#contents)

<a name="cap-alia-june-twin-lanterns-api"></a>

### Twin Lanterns API 0.1.0

Expose versioned ReShade FX include contracts for provider evidence, transport, reconstruction, and bounded SDR composition.

**Identity:** alia-june.twin-lanterns-api  
**Name:** Twin Lanterns API 0.1.0  
**Owner:** alia-june  
**Categories:** libraries, interfaces

**When to use**

- When authoring a consuming effect around the registered Twin Lanterns shared API surface.

**Prerequisites**

- A consuming ReShade FX effect and installation-provided ReShade.fxh.
- Preserve the eight-file shared include layout; inspect registered symbols and version boundaries.
- Validate the consumer's depth configuration, graphics backend, and output contract.

**Start here:** [Source usage entry point](https://github.com/alia-june/Lunar-Flower/blob/2eb2d535727cb522f9cef7c4a307b9140fe199b4/Twin-Lanterns/API/0.1.0/README.md)

**Source**

- Repository: alia-june/Lunar-Flower
- Revision: 2eb2d535727cb522f9cef7c4a307b9140fe199b4
- Location: [Pinned source location](https://github.com/alia-june/Lunar-Flower/tree/2eb2d535727cb522f9cef7c4a307b9140fe199b4/Twin-Lanterns/API/0.1.0)
- Evidence 1: [Source document](https://github.com/alia-june/Lunar-Flower/blob/2eb2d535727cb522f9cef7c4a307b9140fe199b4/Twin-Lanterns/API/0.1.0/README.md)

**Related capabilities**

- [Twin Lantern — Cracked Crystal](#cap-alia-june-twin-lantern-cracked-crystal) — alia-june.twin-lantern-cracked-crystal

**Status and limits**

- Source-stated status: Public pre-1.0 include package; structurally validated.
- Availability: Installs no technique or preset. Shared source derives from Stable 1.4, not a claim to implement the complete current Cracked Crystal build. Experimental voxel extension is outside the shared stability contract. Downstream compile, game behavior, performance, and visual acceptance remain consumer checks.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 2eb2d535727cb522f9cef7c4a307b9140fe199b4
- Scope: Pinned source guidance and relevant validation checked. Preset catalog methodology reviewed through a bounded opening sample, not a row-by-row audit. Historical checks and owner feedback remain source-reported. No binary download, installation, shader compile, GPU timing, or application execution performed.

[Back to contents](#contents)

<a name="cap-alia-june-fog-light-guard-v2"></a>

### Fog / Light Guard V2

Capture a same-frame color/coverage reference and restore guarded regions after selected intervening effects.

**Identity:** alia-june.fog-light-guard-v2  
**Name:** Fog / Light Guard V2  
**Owner:** alia-june  
**Categories:** tools, plugins, flows

**When to use**

- When evaluating the documented Capture-to-effects-to-Restore protection workflow.

**Prerequisites**

- Compatible ReShade installation with Capture before protected effects and Restore after them.
- Review saved preset settings, including Outside Shade zero, rather than assuming new defaults replace saved values.
- Use the test ZIP or the patch only against its named Lazara package baseline; preserve ReShade.fxh.

**Start here:** [Source usage entry point](https://github.com/alia-june/Lunar-Flower/blob/2eb2d535727cb522f9cef7c4a307b9140fe199b4/development/fog-guard-v2/README.md)

**Source**

- Repository: alia-june/Lunar-Flower
- Revision: 2eb2d535727cb522f9cef7c4a307b9140fe199b4
- Location: [Pinned source location](https://github.com/alia-june/Lunar-Flower/tree/2eb2d535727cb522f9cef7c4a307b9140fe199b4/development/fog-guard-v2)
- Evidence 1: [Source document](https://github.com/alia-june/Lunar-Flower/blob/2eb2d535727cb522f9cef7c4a307b9140fe199b4/development/fog-guard-v2/README.md)

**Related capabilities**

- [Twin Lantern — Cracked Crystal](#cap-alia-june-twin-lantern-cracked-crystal) — alia-june.twin-lantern-cracked-crystal

**Status and limits**

- Source-stated status: Published test build with CPU shader-function and package evidence.
- Availability: Adds GPU resources; GPU cost is unmeasured. CPU shim tests do not establish native ReShade compilation or reproduce game captures. Missing/stale/misordered capture preserves current RGB. Patch targets a specific Lazara package baseline, not arbitrary Lunar Flower source.
- Runtime validation: not_performed

**Verification**

- Date: 2026-12-06
- Revision: 2eb2d535727cb522f9cef7c4a307b9140fe199b4
- Scope: Pinned source guidance and relevant validation checked. Preset catalog methodology reviewed through a bounded opening sample, not a row-by-row audit. Historical checks and owner feedback remain source-reported. No binary download, installation, shader compile, GPU timing, or application execution performed.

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
