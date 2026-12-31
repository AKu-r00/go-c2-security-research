# Engineering scope and evidence register

The project owner supplied an extensive directory-tree description of a C2 research system. The earlier static source review independently names several central package families. This page separates the engineering scope from proof of implementation.

## Archived central architecture

| Selected package family | Documented responsibility | Evidence status |
|---|---|---|
| `cmd/server/` | Central service entry/interface | Named in archived static review |
| `internal/server/` | Central service and state responsibilities | Named in archived static review |
| `internal/protocol/` | Shared structured communication abstractions | Named in archived static review |
| `internal/crypto/` | Cryptographic support | Named in archived static review |
| `internal/logging/` | Audit and recording support | Named in archived static review |
| `tests/` | Testing and mock components | Named; no full end-to-end test confirmed |
| `docs/` | Architecture and security documentation | Named in archived static review |

The earlier review also describes a Windows-oriented endpoint side, gRPC/TLS, SQLite persistence, operator interfaces and concurrency mechanisms. Additional package families exist in the wider described tree, but their individual implementation and build status are not established by the currently available evidence. Names alone are not an implementation guarantee.

## Defensive research topics from the owner-described scope

| Behavior category | Defender-side learning objective |
|---|---|
| Discovery | Understand unexpected inventory and environment queries |
| Credential access | Protect authentication material and recognize suspicious access to it |
| Persistence | Verify approved software lifecycle and unexpected state changes |
| Defense evasion | Recognize visibility gaps and independently verify security telemetry |
| Lateral movement | Review unapproved cross-host access and identity use |
| Collection | Investigate unexpected access to sensitive data |

This is a non-operational classification of behavior categories, not a catalog of working features, instructions, module internals or a claim of successful execution. The exact user-supplied tree is deliberately not republished as a technical blueprint.

## What can be presented accurately

- Modular Go architecture and concurrent systems design.
- Structured communication and cryptographic trust principles.
- State persistence and audit integrity.
- Threat modeling, behavioral classifications and defensive investigation.
- Evidence limitations, including incomplete functionality and compilation issues.

What remains unverified: original source version and authorship, complete build success, integrated runtime behavior, actual lab confinement and detection effectiveness.

See [validation](VALIDATION.md) and [architecture](ARCHITECTURE.md).
