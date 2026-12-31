# Threat model and trust boundaries

![Trust boundaries](../diagrams/03-trust-boundaries.png)

| Protected asset | Defensive risk question | Recommended control |
|---|---|---|
| Endpoint | Is unapproved remote coordination present? | Endpoint protection, software inventory, least privilege |
| Management interface | Who can access or change coordination state? | Strong authentication, authorization and protected audit |
| Communication boundary | Is the interaction attributable to approved systems? | Approved network policy and independent metadata collection |
| State database | Can sensitive history be altered or disclosed? | Least privilege, backups and separation of duties |
| Audit stream | Can a privileged component suppress or modify evidence? | Central protected logging, integrity verification and retention |

The conceptual threat model is intended for defender-side review. It is not an attack path or an evasion reference. Encryption and cryptographic checks complement authorization and operating-system controls but do not replace them.

Work only within formally authorized environments. Containment and recovery should be performed under established incident-response procedures; this documentation does not provide operational control tooling.
