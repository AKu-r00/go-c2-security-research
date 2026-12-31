# Conceptual architecture

![Research architecture](../diagrams/01-architecture.png)

The prior static-review documentation identifies a modular centralized service written in Go, a CLI and REST interface, SQLite persistence, structured communications protected by TLS, and primarily Windows-oriented endpoint components.

This repository records only the system's functional boundaries for defensive analysis. It is not a deployment diagram or an implementation specification.

## Functional responsibility

| Area | Role in the design |
|---|---|
| Operator interface | Management and consultation surface, distinct trust boundary |
| Server | Coordination and lifecycle state ownership |
| Persistent storage | Durable state and audit records |
| Endpoint | Separate client context with security-relevant host observations |
| Communication | Service boundary where identity and transport trust matter |
| Audit | Recorded events, with authentication-code-associated entries described |

The original project discusses Go concurrency, goroutines, channels and synchronization. The practical lesson is that distributed state ownership, error handling and lifecycle review matter independently of transport security. SQLite does not guarantee a complete or immutable audit trail.

No VM count or network topology was independently established for this prototype. The logical roles should not be misrepresented as specific physical or virtual hosts.

## Defensive boundaries

Protect access to management and state stores, restrict unapproved remote-control software, use authenticated and independent security telemetry, and maintain a clear incident-response escalation policy. See [threat model](THREAT_MODEL.md) and [Blue Team analysis](BLUE_TEAM.md).
