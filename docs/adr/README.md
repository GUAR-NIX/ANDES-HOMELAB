🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# Architecture decision records (ADR)

Every decision that shapes the design is written down with its context, the chosen alternative, the discarded ones and
what it implies. An ADR is not edited to change the decision: a new one is written to supersede it and the old one is
marked. The ADRs themselves are in Spanish.

| ADR | Decision | Status |
|---|---|---|
| [0001](ADR-0001-proxmox-anidado.md) | Nested Proxmox VE in VMware Workstation on the laptop | Accepted |
| [0002](ADR-0002-seis-vlan.md) | Six VLANs with OPNsense and default deny between segments | Accepted |
| [0003](ADR-0003-server-core.md) | Domain controller on Windows Server 2025 Core | Accepted |
| [0004](ADR-0004-estado-terraform.md) | Terraform state kept out of Git | Accepted |
| [0005](ADR-0005-terraform-bpg.md) | bpg/proxmox provider and import of the existing VMs | Accepted |
| [0006](ADR-0006-ca-intermedia.md) | Own two-tier PKI (root + issuing) on OPNsense | Accepted |
| [0007](ADR-0007-pbs-ventana-copias.md) | Proxmox Backup Server with a daily backup window | Accepted |
| [0008](ADR-0008-opnsense-xml-cifrado.md) | Encrypted OPNsense backup in Git instead of os-git-backup | Accepted |

## Template

```markdown
# ADR-00XX · Short title

| Status | Date | Phase |
|---|---|---|
| Proposed / Accepted / Superseded by ADR-00YY | YYYY-MM-DD | N |

## Context
What the problem is and what constraints exist.

## Decision
What is done, in one or two clear sentences.

## Alternatives considered
- Option A: why not.
- Option B: why not.

## Consequences
What is gained, what is accepted and what remains to be watched.
```
