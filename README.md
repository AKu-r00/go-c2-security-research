# Go C2 Framework — Architecture & Security Research

**A defensive study of distributed command-and-control architecture, trust boundaries, endpoint telemetry and detection engineering.**

![Go](https://img.shields.io/badge/Go-System%20programming-00ADD8?logo=go&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Distributed%20systems-435B6D)
![SQLite](https://img.shields.io/badge/SQLite-State%20%26%20audit-003B57?logo=sqlite&logoColor=white)
![Security](https://img.shields.io/badge/Scope-Blue%20Team%20research-20776E)

[Architecture](#architecture) · [Components](#component-inventory) · [Research scope](#research-scope-and-engineering-depth) · [Defensive analysis](#defensive-analysis) · [Validation](#review-and-validation) · [Documentation](#documentation)

## Why this project exists

Command-and-control systems are relevant to incident responders because they introduce observable relationships between remote endpoints, coordination infrastructure and operator activity. Understanding those relationships helps defenders reason about suspicious endpoint and network behavior, centralized state, access control and trustworthy logging.

This repository documents the **architecture and defensive lessons** of an earlier Go-based research prototype. It does not provide a working controller, agent, command execution mechanism, deployment instructions or offensive modules. The goal is to communicate systems-programming and security-analysis skills without distributing remote-control tooling.

## Architecture

![High-level architecture and trust boundaries](diagrams/01-architecture.png)

The original documentation describes a modular Go server, a separate operator interface, client components oriented primarily toward Windows, SQLite state, and authenticated/encrypted communications. The diagram represents functional roles and defensive observation boundaries rather than deployable networking.

| Role | Conceptual responsibility |
|---|---|
| Operator interface | Presents a management and consultation surface |
| Central Go service | Maintains coordination and session state |
| State and audit store | Persists lifecycle records and historical observations |
| Remote endpoint component | Represents the endpoint side of the client-server relationship |
| Defensive analyst | Interprets endpoint, identity, network and audit telemetry |

The architecture describes centralized coordination, not the implementation of remote execution.

[Architecture and trust boundaries](docs/ARCHITECTURE.md)

## Component inventory

| Subsystem | Technology described | Engineering concept |
|---|---|---|
| Operator interface | CLI / REST interface | Separate user-facing and service boundaries |
| Central service | Go | Package separation, lifecycle ownership, concurrent services |
| Communications | RPC and TLS | Structured service communications and channel security |
| State | SQLite | Persistence and state consistency |
| Endpoint side | Windows-oriented Go component | Endpoint identity, lifecycle and telemetry |
| Audit | HMAC-associated entries described | Integrity checking subject to trust and storage assumptions |
| Testing | Conceptual/unit tests and mock components | Isolated verification versus actual end-to-end integration |
| Security documentation | Threat model and MITRE ATT&CK mapping | Defender-oriented behavioral classification |

The earlier review identified additional modules in the original prototype. The public documentation intentionally does not inventory operational offensive capabilities, protocols, command semantics, deployment steps or evasion mechanisms.

## Research scope and engineering depth

This project is broader than a single remote-communication demonstration. Its documented engineering scope spans Go application structure, distributed-system state, protocol abstractions, cryptographic support, concurrent service behavior, testing and the analysis of endpoint security. The public release highlights what these areas demonstrate, not an operational implementation plan.

| Engineering area | What the archived review supports | Why it is relevant |
|---|---|---|
| Modular Go architecture | Distinct server, protocol, crypto and logging packages | Separation of concerns and maintainable system boundaries |
| Interface design | Operator CLI and REST interface are described | Management-plane design and service separation |
| Structured communications | gRPC, Protocol Buffers and TLS are described | Typed interoperability and authenticated transport concepts |
| Systems programming | Go concurrency, channels and synchronization discussed | Reasoning about lifecycle, state and safe concurrent behavior |
| Persistent state | SQLite records and audit entries described | Consistency, lifecycle tracking and evidence retention |
| Cryptographic support | Key-management and integrity concepts in archived notes; HMAC-linked audit discussed | Understanding cryptographic trust and limitations |
| Verification | Test and mock components identified in static review | Differentiate unit behavior from successful integration |
| Security research | Threat model and behavioral classification references | Translate system behavior into defensive investigation questions |

### Owner-described architecture and project organization

The extended architecture supplied by the project owner organizes the research around a modular Go system. The diagram below represents the **functional areas of the owner-described design**, grouped for public presentation. It is distinct from the confirmed source inventory and does not assert that each proposed part was implemented or validated.

```text
Go C2 Framework — conceptual organization
├── System interfaces
│   ├── Operator interface and central service
│   └── Endpoint-side architecture
├── Core infrastructure
│   ├── Communication abstraction
│   ├── Structured message and protocol definitions
│   ├── Cryptographic support
│   ├── Central state and lifecycle management
│   └── Persistent state and audit records
├── Security research
│   ├── Endpoint and identity security topics
│   ├── Network security and trust boundaries
│   ├── Behavioral research and defensive analysis
│   └── Evidence and incident investigation
├── Engineering environment
│   ├── Configuration
│   ├── Build and development organization
│   ├── Tests and mock environment
│   └── Reusable utilities
└── Documentation
    ├── Architecture
    ├── Threat model
    └── MITRE ATT&CK analysis
```

The archived static review separately identifies the package families `cmd/server/`, `internal/server/`, `internal/protocol/`, `internal/crypto/`, `internal/logging/`, `configs/`, `build/`, `tests/` and `docs/`. The wider owner-described design includes additional research areas; their individual completion status is unverified. No source files are supplied in this documentation release.

### Defensive security research areas

The more extensive architecture supplied by the project owner describes security-sensitive research categories beyond the core. Topics include endpoint discovery, credential-access risk, persistence, defense evasion, lateral movement and data collection. These are presented solely as **behavior categories to understand and detect**, not as verified implemented modules or a capability checklist. Specific offensive components, code, command flow, configuration and deployment mechanisms are not distributed.

The key distinction is that a directory name, design note or behavior label does not prove that a capability was implemented, compiled, tested or observed. See the [engineering scope and evidence register](docs/ENGINEERING_SCOPE.md) for the distinction between archived review, described scope and missing validation.

## Engineering lessons

- **Concurrency:** Go's goroutines, channels and synchronization are relevant to reasoning about distributed state. Concurrency alone does not ensure safe ownership or predictable shutdown.
- **State consistency:** a persistent database can retain lifecycle records, but a central store is also a security-critical target and requires access separation and independent logging.
- **Authenticated transport:** encryption does not establish that activity is authorized; host and identity context remain necessary for investigation.
- **Audit integrity:** an authentication code can support integrity verification; it is not equivalent to a tamper-proof, complete, externally protected log.
- **Boundary isolation:** endpoint, management interface and state store present distinct trust boundaries.
- **Validation:** a static source inventory or mocked test is not proof of a working distributed deployment.

## Defensive analysis

![Defensive evidence correlation](diagrams/02-blue-team-telemetry.png)

A Blue Team analyst can reason about the architecture by correlating independent observations:

| Evidence source | Investigation question |
|---|---|
| Endpoint telemetry | Which process and account are associated with the observed event? |
| Network metadata | Which systems communicated, and is the behavior consistent with approved business activity? |
| Identity logs | Was access to a management system legitimate and attributable? |
| Server and audit records | Is the state consistent with other trustworthy evidence? |
| Asset inventory | Does the observed component belong on this host or network? |

No single fingerprint, recurring connection or suspicious label proves compromise. Validate with independent observations and an authorized incident-response process.

[Defensive telemetry and investigation workflow](docs/BLUE_TEAM.md)

## Threat model

![Trust boundary review](diagrams/03-trust-boundaries.png)

Important defensive questions include who controls a management interface, whether clients and services are legitimate, how stored state is protected, whether logs can be modified, and how an unexpected remote-control application would be investigated.

See [threat model and containment principles](docs/THREAT_MODEL.md).

## Review and validation

The archived documentation was based on a prior code-reading exercise. It identified a modular architecture, SQLite persistence, concurrency-related code, cryptographic behavior and test/mock components. It also documented build inconsistencies, incomplete functionality and gaps in integration evidence.

| Evidence | Status |
|---|---|
| Core conceptual components | Identified in archived static review |
| Concurrency, storage and crypto tests | Described; not independently executed here |
| Mock components | Described; do not prove real integration |
| Build and integration | Issues noted; no new successful end-to-end run verified |
| Defensive detection effectiveness | No measured detection rate supplied |
| Lab confinement | Stated in original documentation, not independently verified |
| Authorship and contribution history | Not established by the archived review alone |

The original source is not included, and no runtime or build was performed to prepare this repository. No successful intrusion, execution or evasion claims are made.

[Evidence status and source provenance](docs/VALIDATION.md)

## Documentation

| Topic | Page |
|---|---|
| System design and component roles | [Architecture](docs/ARCHITECTURE.md) |
| Original package families, skills and research scope | [Engineering scope](docs/ENGINEERING_SCOPE.md) |
| Defender-facing evidence and analysis | [Blue Team](docs/BLUE_TEAM.md) |
| Risks and trust boundaries | [Threat model](docs/THREAT_MODEL.md) |
| Archived review and limitations | [Validation](docs/VALIDATION.md) |

```text
.
├── README.md
├── docs/               # Architecture, defense, threat model and evidence
├── diagrams/           # PNG and editable Graphviz illustrations
└── evidence/           # Historical evidence-status inventory
```

## Author

**Mahdi KAJJAR**

Systems programming · Distributed architectures · Security research · Defensive analysis

This public portfolio release is for defensive understanding; it is not an operational C2 toolkit. No third-party source, credentials, private configurations, binaries or raw commands are distributed.
