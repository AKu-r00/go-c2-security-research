# C2 Framework — Architecture Inventory

This document records the engineering organization described by the project owner and separates it from the earlier archived source review. It is a public portfolio document for understanding distributed software architecture and defensive security research, not an operational specification.

## Detailed engineering structure

The file names below are drawn from the owner-described architecture where appropriate. Their inclusion describes the intended organization, not independent proof of source availability, successful compilation or runtime behavior. Security-sensitive operational components are represented at the research-area level.

```text
c2-framework/
├── cmd/
│   └── server/
│       └── main.go              # Central service and operator interface
│
├── internal/
│   ├── transport/               # Communication abstraction
│   ├── protocol/
│   │   ├── protocol.proto       # Structured message definitions
│   │   ├── protocol.pb.go       # Generated protocol types
│   │   └── handler.go           # Service interface boundary
│   │
│   ├── crypto/                  # Cryptographic support and trust
│   │   ├── keyx.go              # Key-establishment concepts
│   │   └── encrypt.go           # Confidentiality and integrity concepts
│   │
│   ├── server/
│   │   ├── server.go            # Central service boundary
│   │   └── session.go           # Persistent session state
│   │
│   ├── agent/                   # Endpoint-side design (conceptual)
│   ├── logging/
│   │   ├── audit.go             # Integrity-associated audit records
│   │   └── report.go            # Analysis and reporting
│   │
│   └── other research areas    # Scope described separately below
│
├── pkg/
│   └── errors/
│       └── errors.go            # Go error wrapping
│
├── configs/                     # Reviewed configuration boundary
├── certs/                       # Public trust material only for publication
├── build/                       # Engineering and build organization
├── tests/
│   ├── agent_test.go            # Endpoint-side test scope
│   ├── server_test.go           # Central-service test scope
│   └── mock_c2/
│       └── mock.go              # Mocked interaction for isolated tests
│
└── docs/
    ├── ARCHITECTURE.md          # Architecture documentation
    ├── THREAT_MODEL.md          # Defensive threat model
    └── MITRE_MAPPING.md         # Behavioral classification
```

The original tree also describes additional security-sensitive components and build/configuration variants. Their operational file mapping, parameters, mechanisms and instructions are intentionally not reproduced here. The `other research areas` entry is a descriptive placeholder, not a literal directory asserted to exist.

## Engineering layer responsibilities

| Layer | Role and technical concepts |
|---|---|
| Application interfaces | CLI, REST, management boundaries, identity and visibility |
| Communications | Structured client/server interactions; RPC and TLS concepts |
| Shared protocol | Protocol Buffers, message contracts, separation of data representation from transport security |
| Cryptography | Key establishment, authenticated encryption, integrity verification, and the distinction between channel security and authorization |
| Central service | Concurrency, lifetime management, persistent state and separation of responsibilities |
| Endpoint architecture | Host boundary, system programming, platform differences and observable behavior |
| State storage | SQLite, state consistency and durability |
| Audit | Authentication-code-related integrity checks and limits of local logging |
| Utilities | Consistent error handling and shared engineering utilities |
| Configuration and trust | Configuration review, certificate validation and protection of secrets |
| Build and quality | Engineering organization, static review, unit tests and mock environments |
| Documentation | Architecture, threat modeling and MITRE ATT&CK-based classification |

The owner's extended design also names additional transport and endpoint research concepts. These are assessed here as defender-facing threat categories rather than operational mechanisms.

## Defensive security research coverage

The following categories summarize the security topics described in the fuller architecture. They are not claims of verified implemented functionality.

| Research area | Defender-side perspective |
|---|---|
| Host and service discovery | Establish system inventory, expected activity and asset ownership |
| Credential access | Protect sensitive authentication material and investigate anomalous access |
| Identity and privilege abuse | Check authorization, privilege boundaries and suspicious identity activity |
| Persistence | Assess unexpected service and startup changes against approved baselines |
| Defense evasion | Recognize security-telemetry gaps and verify independent protection state |
| Lateral movement | Investigate unapproved cross-system access and unusual trust relationships |
| Data collection | Review sensitive-resource access and unexpected collection behavior |
| Network and communication anomalies | Correlate network metadata, endpoint events and authorized service use |
| Application integrity and logging | Assess audit provenance, independent collection and evidence consistency |

This separates security research breadth from operational implementation, which is not distributed.

## Validation and provenance

The previous source review identifies the core package families and the modular Go architecture. The more extensive tree was subsequently supplied by the project owner. The earlier review also records build and integration gaps. The original source files, exact final directory listing, full test results and verified build are not available in this documentation release.

References within the public repository:

- [Architecture](ARCHITECTURE.md)
- [Engineering scope](ENGINEERING_SCOPE.md)
- [Threat model](THREAT_MODEL.md)
- [Blue Team analysis](BLUE_TEAM.md)
- [Validation](VALIDATION.md)

Do not commit real private keys, credentials, operational configurations, executables or sensitive research artifacts to a public portfolio repository.
