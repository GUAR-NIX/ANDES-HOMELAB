🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# Change management

Every change to the production infrastructure is logged before it is made. Code changes (Terraform, Ansible, scripts)
also go through a PR with green CI; the log entry links the commit or the PR.

| Type | Example | Approval |
|---|---|---|
| Standard | Employee onboarding (RB-01), certificate renewal (RB-02) | Pre-approved: follow the runbook and log it |
| Normal | New firewall rule, monthly patching, new server | Logged in advance with risk and rollback |
| Emergency | Containing an incident | Done first and logged afterwards, linked to the INC |

## Log

| ID | Date | Type | Change | Risk | Result | Reference |
|---|---|---|---|---|---|---|
| CHG-0001 | 2026-11-05 | Normal | PVE01 hypervisor (nested Proxmox VE 9.2) | Low (new) | OK | ADR-0001, Phase 1 |
| CHG-0002 | 2026-11-11 | Normal | OPNsense, 6 VLANs and flow matrix F01-F11 | Medium | OK | ADR-0002, Phase 2 |
| CHG-0003 | 2026-11-12 | Normal | WireGuard VPN as the only administration path | Medium (loss of access) | OK | Phase 2 |
| CHG-0004 | 2026-11-13 | Normal | corp.lab.internal domain (DC01) and GPOs | Medium | OK | ADR-0003, Phase 3 |
| CHG-0005 | 2026-11-13 | Normal | Andes-Root-CA / Andes-Issuing-CA PKI and internal TLS | Low | OK | ADR-0006, Phase 4 |
| CHG-0006 | 2026-11-14 | Normal | Andes App on Docker and a proxy in the DMZ (F04) | Medium | OK | Phase 5 |
| CHG-0007 | 2026-11-14 | Normal | Monitoring (Prometheus, Grafana, alerts) | Low | OK | Phase 6 |
| CHG-0008 | 2026-11-15 | Normal | Wazuh SIEM and agents | Medium (memory) | OK after fixing ballooning | Phase 7 |
| CHG-7.4-01 | 2026-11-21 | Normal | Patching of the 4 Linux hosts and DC01 + CIS | Medium (reboots) | OK, 1 h 06 min; vulnerabilities -79% | RB-03, Phase 7.4 |
| CHG-0009 | 2026-11-21 | Normal | Flow F12 (ADM-ANS01 → Proxmox API) | Low | OK (sequence 240) | Phase 8.1 |
| CHG-0010 | 2026-11-21 | Normal | Terraform imports MON01, SRV-APP01 and SRV-WEB01 | Medium | OK, plan with no changes | ADR-0005, 15cbd36 |
| CHG-0011 | 2026-11-21 | Normal | Ansible applies the baseline (fixes CIS drift on SRV-SIEM01) | Medium | OK, changed=0 on the second run | fc903ce |
| CHG-0012 | 2026-11-21 | Normal | Rebuild of SRV-WEB01 from code (T30) | High (service down) | OK, 7 min 19 s | c9c1e3d |
| CHG-0013 | 2026-11-21 | Normal | SRV-PBS01, flow F09 and a route on PVE01 | Medium | OK | ADR-0007, Phase 9 |
| CHG-0014 | 2026-11-22 | Normal | Drills DR-01 to DR-06 | High (controlled outages) | OK | docs/dr |
| CHG-0015 | 2026-11-22 | Normal | ad_member role and delegated account svc-adjoin | Medium | OK, T14 | a2a4e4c |
| CHG-0016 | 2026-11-22 | Emergency | Clock fix after a power cut (OPNsense restart) | Medium (VPN outage) | OK | Build log 9.5 |
| CHG-0017 | 2026-11-22 | Normal | Daily backup window at 22:00 and port 22 in PORT_PBS | Medium | OK, backup 2 min 56 s | ADR-0007, e5b68aa |
| CHG-0018 | 2026-11-22 | Normal | Patching with the patching role (SRV-APP01 rebooted into kernel 151); ipmitool/openipmi and SSSD sockets removed | Medium (reboot) | OK, 1 min 43 s; 0 failed units | RB-03, eba0a78 |
| CHG-0019 | 2026-11-22 | Normal | No root SSH keys and no template key for labadmin (INC-0001 action 3, partial) | Medium (access) | OK; administration access verified | access review 2026-Q4 |

## Template

```markdown
# CHG-00XX · Title

| Field | Value |
|---|---|
| Requester / implementer | |
| Type | Standard / Normal / Emergency |
| Window | YYYY-MM-DD HH:MM - HH:MM |
| Affected systems | |
| Risk | Low / Medium / High, and why |

**What and why**
**Prior test** (--check, terraform plan, drill…)
**Steps**
**Verification** (how we know it went well)
**Rollback** (how it is undone and how long it takes)
**Result** (actual start and end time, issues, link to the commit/PR)
```
