🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# Operations documentation · Andes (corp.lab.internal)

Goal: that someone else can operate the lab by reading these documents.

First time here? Start with the **[Project guide](GUIA-DEL-PROYECTO.md)** (the full story, phase by phase) and keep the
**[Glossary](GLOSARIO.md)** at hand. Both are in Spanish; the folder indexes below are in English and Spanish.

| Folder | Contents |
|---|---|
| [adr/](adr/README.md) | Architecture decisions: why the design is the way it is |
| [runbooks/](runbooks/README.md) | Step-by-step procedures: onboarding, certificates, patching, full disk, restores, incidents |
| [cambios/](cambios/README.md) | Change management: types, log and template |
| [incidents/](incidents/INC-0001.md) | Incident reports with timeline, root cause and actions |
| [dr/](dr/plan-continuidad.md) | Business continuity plan, drill results and firewall recovery |
| [inventario/](inventario/inventario.md) | Inventory of VMs and servers, generated with `scripts/inventario.py` |
| [diagramas/](diagramas/README.md) | Network and flows, dependencies, backups and change flow (Mermaid) |
| [operacion/](operacion/README.md) | Routines: weekly review, monthly patching, access review, capacity |

## First steps for newcomers
1. Connect the WireGuard VPN (`lab-mgmt`) and log in to ADM-ANS01: `ssh labadmin@10.10.10.10`.
2. Read ADRs 0001, 0002 and 0007 and the network diagram.
3. Check the status: `~/andes-config/scripts/verificar-servicios.sh`.
4. Before touching anything: open a change (docs/cambios) and follow the matching runbook.

Secrets are not in this repository: they live in Ansible Vault (`ansible/group_vars/all/vault.yml`, encrypted), in
`~/.secrets` on ADM-ANS01 (permissions 600) and in the owner's password manager.
