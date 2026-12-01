🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# Implementation log (Phases 0 to 11)

**[📄 Open the log as a PDF](https://github.com/GUAR-NIX/ANDES-HOMELAB/releases/download/artifacts-v1/BITACORA-PASO-A-PASO.pdf)** (185 pages, Spanish)

It is the project's build diary: every step, in the order it was done, with **434 screenshots**, the commands that were
run, the errors that appeared and how they were solved. It is the evidence that everything described in the
[README](../../README.md) and in the [project guide](../GUIA-DEL-PROYECTO.md) was really done.

| Phase | Contents |
|---|---|
| 0 | Host preparation: nested virtualization, HVCI, images |
| 1 | Proxmox VE, post-install and cloud-init template |
| 2 | OPNsense, VLANs, flow matrix, DNS and WireGuard VPN |
| 3 | Active Directory, company structure, GPOs and Linux in the domain |
| 4 | Hardened servers (Lynis, CIS) and internal PKI |
| 5 | Andes App on Docker and a proxy in the DMZ |
| 6 | Prometheus, Grafana, alerts and SLOs |
| 7 | Wazuh, use cases, vulnerabilities and a simulated incident |
| 8 | Terraform, Ansible and CI on GitHub Actions |
| 9 | Proxmox Backup Server and recovery drills |
| 10 | Runbooks, changes, inventory, routines and capacity |
| 11 | Portfolio publication |

## Public version: what was hidden

Before publishing it, **the text and content of every screenshot** were reviewed (optical character recognition over the
434 images, a visual review of the 27 with risky words and a comparison with the lab's real credentials). Everything
that could grant access is covered with a black **"REDACTADO"** (redacted) bar:

- passwords (for example, the one the Wazuh installer shows when it finishes);
- API tokens, token identifiers and one-time codes (TOTP);
- long strings that look like secrets (keys, hashes and fingerprints, even though many are not).

Passwords typed into commands were already hidden in the original screenshots (grey bars). The IP addresses are private
(10.x and 192.168.x) and the `corp.lab.internal` domain does not exist outside the lab.

*Log by Erick Guarnizo · Andes homelab.*
