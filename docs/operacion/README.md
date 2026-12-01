🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# Operational routines

| Routine | Frequency | How | Status |
|---|---|---|---|
| Backups | Daily 22:00 | Automatic window on PVE01 (ADR-0007); log in `/var/log/andes-ventana-backup.log` | Running |
| Weekly review | Monday 09:00 | `scripts/revision-semanal.py` (timer on ADM-ANS01): backups, alerts, SLOs, disk, certificates, Wazuh, patches; report in [informes/](informes/) | Running |
| Monthly patching | Second Tuesday | RB-03: `ansible-playbook patch.yml` (`patching` role, one host at a time) | Running |
| Access review | Day 1 of each quarter | `scripts/revision-accesos.py` (timer on ADM-ANS01): privileged AD, Proxmox, SSH keys against the baseline + manual list; report in [accesos/](accesos/) | Running |
| Capacity | Monthly | Grafana "Capacidad PVE01" panel, CapacidadThinPool/CapacidadRamPVE01 alerts and [capacidad.md](capacidad.md) | Running |
| Inventory | After every VM change | `python3 scripts/inventario.py` and commit | Running |

## Open findings
- 2026-11-22 · RESOLVED: SRV-APP01 on kernel 6.8.0-147 (rebuilt from the template). The patching role rebooted it into
  151 and purged the old one.
- 2026-11-22 · RESOLVED: failed `openipmi.service` on 4 servers (`ipmitool` comes in as a recommended package of
  node-exporter-collectors) and failed SSSD sockets on SRV-APP01. Fixed in the node_exporter and ad_member roles.
- 2026-11-22 · RESOLVED (access review 2026-Q4): root had an authorized key on the 5 Linux hosts (left by cloud-init) and
  labadmin@adm-ans01 accepted the template's key, whose private half is on PVE01. Removed with the hardening role.
- 2026-11-22 · Open: auditd "promiscuous mode" alerts on MON01 and SRV-APP01 (Docker triggers them when it creates its
  interfaces): tune the rule in Wazuh for those hosts.
