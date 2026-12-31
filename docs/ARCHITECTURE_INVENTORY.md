# C2 Framework — Architecture Inventory

This document records the engineering organization described by the project owner and separates it from the earlier archived source review. It is a public portfolio document for understanding distributed software architecture and defensive security research, not an operational specification.

## Detailed engineering structure

The file names below are drawn from the owner-described architecture where appropriate. Their inclusion describes the intended organization, not independent proof of source availability, successful compilation or runtime behavior. Security-sensitive operational components are represented at the research-area level.

```text
c2-framework/
├── cmd/
│   ├── server/
│   │   └── main.go              ← CLI opérateur (gère les deux canaux)
│   ├── agent/
│   │   └── main.go              ← Agent standalone
│   └── builder/
│       └── main.go              ← Garble + UPX + ldflags (IP, clé, intervalle)
│
├── internal/
│   ├── transport/               ← TOUT le réseau est ici
│   │   ├── grpc.go              ← Canal PRINCIPAL : HTTP/2, gRPC natif, streaming rapide
│   │   ├── rest.go              ← Fallback STEALTH : HTTP/1.1, malleable, trafic web classique
│   │   ├── dns.go               ← Fallback ULTIME : DoH, DoT, DGA
│   │   └── p2p/
│   │       └── smb.go           ← Pivot interne machine-to-machine (pas Internet)
│   │
│   ├── protocol/                ← Protobuf / gRPC (PAS de TLS ici)
│   │   ├── protocol.proto       ← Source de vérité des messages
│   │   ├── protocol.pb.go       ← Généré par protoc-gen-go + protoc-gen-go-grpc
│   │   └── handler.go           ← Handlers gRPC service (uniquement logique métier)
│   │
│   ├── crypto/                  ← Chiffrement end-to-end
│   │   ├── keyx.go              ← ECDH Curve25519 (échange initial)
│   │   ├── encrypt.go           ← AES-256-GCM + HMAC-SHA256 (AEAD)
│   │   ├── jitter.go            ← Distribution Poisson + working hours awareness
│   │   └── ratchet.go           ← Double Ratchet Signal Protocol (forward + future secrecy)
│   │
│   ├── server/                  ← Cœur C2
│   │   ├── server.go            ← Core gRPC + REST dual-stack
│   │   ├── session.go           ← SQLite persistence (agents, commandes, résultats)
│   │   └── router.go            ← Routing des commandes (gRPC + REST unifié)
│   │
│   ├── agent/                   ← Implant
│   │   ├── agent.go             ← Core + boucle beacon + sleep obfuscation
│   │   ├── executor.go          ← Cross-platform exec (cmd/sh/powershell)
│   │   ├── evasion.go           ← AMSI bypass, ETW patch, indirect syscalls, SSN
│   │   ├── sandbox.go           ← Anti-VM, anti-debug, timing checks, mouse interaction
│   │   └── persistence.go       ← Registry/WMI (Win), cron/systemd (Linux)
│   │
│   ├── listener/                ← Staging
│   │   ├── listener.go          ← Multi-listener (gRPC/REST/DNS)
│   │   └── stager.go            ← Payload 2 étapes, clé dérivée du hostname
│   │
│   ├── modules/                 ← 14 modules offensifs
│   │   ├── harvest/
│   │   │   ├── files.go
│   │   │   ├── browser.go       ← Vault DPAPI (Chrome/Edge/Firefox)
│   │   │   ├── creds.go         ← LSASS, SAM
│   │   │   ├── cloud.go         ← Azure PRT, AWS SSO, tokens Office 365
│   │   │   ├── system.go        ← Enum users/processes/services
│   │   │   ├── ad.go            ← LDAP queries, BloodHound-style
│   │   │   └── wifi.go          ← Profils + clés WPA
│   │   ├── pivot/
│   │   │   ├── smb.go           ← Named pipes
│   │   │   ├── ssh.go           ← Tunnel SSH
│   │   │   ├── wmi.go           ← WMI exec
│   │   │   ├── psexec.go        ← PSExec-style
│   │   │   └── winrm.go         ← WinRM / PowerShell Remoting
│   │   ├── inject/
│   │   │   ├── hollow.go         ← Process Hollowing
│   │   │   ├── apc.go            ← APC Injection
│   │   │   ├── thread.go         ← Thread Hijacking
│   │   │   └── earlybird.go      ← Early-Bird APC
│   │   ├── token/
│   │   │   ├── steal.go          ← Vol de tokens
│   │   │   ├── impersonate.go    ← Impersonation utilisateur
│   │   │   └── uac.go            ← Bypass UAC
│   │   ├── keylog/
│   │   │   └── keylog.go
│   │   ├── screenshot/
│   │   │   └── screenshot.go
│   │   ├── filetransfer/
│   │   │   ├── upload.go         ← Chunked + compress
│   │   │   └── download.go
│   │   ├── recon/
│   │   │   ├── portscan.go       ← SYN stealth / connect
│   │   │   ├── hostenum.go       ← ARP, ping sweep
│   │   │   └── banner.go         ← Banner grabbing
│   │   ├── clipboard/
│   │   │   └── clipboard.go      ← Regex crypto/2FA
│   │   └── wifi/
│   │       └── profiles.go
│   │
│   └── logging/                 ← OPSEC & RAPPORT
│       ├── audit.go              ← Logs opérateur signés HMAC
│       └── report.go             ← Export PDF/HTML + MITRE ATT&CK heatmap
│
├── pkg/                         ← Utilitaires uniquement
│   └── errors/
│       └── errors.go             ← Wrapping d'erreurs Go
│
├── configs/
│   └── malleable/               ← Profiles de camouflage
│       ├── google.profile
│       ├── aws.profile
│       └── azure.profile
│
├── certs/                       ← PKI
│   ├── ca.crt
│   ├── ca.key
│   ├── server.crt
│   └── server.key
│
├── build/                       ← Chaîne de compilation
│   ├── Makefile
│   └── cross-compile.sh          ← Windows/Linux/Mac + Garble
│
├── tests/                       ← Qualité
│   ├── agent_test.go
│   ├── server_test.go
│   └── mock_c2/
│       └── mock.go
│
└── docs/                        ← Documentation académique
    ├── ARCHITECTURE.md
    ├── THREAT_MODEL.md
    └── MITRE_MAPPING.md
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
