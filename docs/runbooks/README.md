🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# Runbooks

Procedures to operate the lab without depending on whoever built it. Format: **trigger → steps → verification →
rollback**. All commands are run from ADM-ANS01 (`ssh labadmin@10.10.10.10` over the VPN) unless the PVE01 Shell is
indicated (`https://192.168.188.10:8006` → pve01 → Shell). The runbooks themselves are in Spanish.

| Runbook | When |
|---|---|
| [RB-01](RB-01-alta-empleado.md) | Onboarding (and offboarding) an employee in Active Directory |
| [RB-02](RB-02-renovar-certificado.md) | An internal certificate expires in less than 30 days |
| [RB-03](RB-03-parcheo-mensual.md) | Monthly patching (second Tuesday) or a critical vulnerability |
| [RB-04](RB-04-disco-lleno.md) | Disk alert above 85% |
| [RB-05](RB-05-restaurar-vm.md) | A VM, a file or a whole server has to be recovered |
| [RB-IR-01](RB-IR-01.md) | Unauthorized change to the public website (incident) |
| [RB-DR-04](../dr/RB-DR-04-firewall.md) | Firewall recovery |

Common rules:
- Every change in production has an entry in [docs/cambios](../cambios/README.md).
- Before a risky change: check that the most recent backup in PBS has a successful verification.
- Secrets are never written in tickets or in Git: they live in Ansible Vault, `~/.secrets` or the password manager.
