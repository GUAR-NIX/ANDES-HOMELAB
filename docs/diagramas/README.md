🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# Diagrams

Mermaid diagrams, versioned with the code: GitHub renders them when this file is opened. If the network or a service
changes, they are updated in the same PR as the change.

## 1. Network (layer 3) and allowed flows

All traffic between VLANs is blocked (F03/F05) except the flows drawn. Administration only comes in through the VPN.

```mermaid
flowchart LR
  subgraph HOST["Windows 11 laptop + VMware Workstation"]
    WIN["Administrator<br/>WireGuard 10.99.0.2"]
    subgraph NAT["VMware NAT network 192.168.188.0/24"]
      PVE["PVE01 Proxmox VE<br/>192.168.188.10"]
    end
  end
  FW{{"FW-OPN01 OPNsense<br/>WAN 192.168.188.20<br/>gateway .1 of each VLAN"}}
  subgraph V10["VLAN 10 MGMT 10.10.10.0/24"]
    ADM["ADM-ANS01 .10<br/>Terraform, Ansible, git"]
    MON["MON01 .20<br/>Prometheus, Grafana"]
  end
  subgraph V20["VLAN 20 SERVERS 10.10.20.0/24"]
    DC["DC01 .20<br/>AD, DNS"]
    APP["SRV-APP01 .30<br/>Andes App + PostgreSQL"]
  end
  subgraph V30["VLAN 30 USERS 10.10.30.0/24"]
    CLI["User devices<br/>DHCP .100-.200"]
  end
  subgraph V40["VLAN 40 SEC 10.10.40.0/24"]
    SIEM["SRV-SIEM01 .10<br/>Wazuh"]
  end
  subgraph V50["VLAN 50 DMZ 10.10.50.0/24"]
    WEB["SRV-WEB01 .10<br/>nginx TLS proxy"]
  end
  subgraph V60["VLAN 60 BKP 10.10.60.0/24"]
    PBS["SRV-PBS01 .10<br/>Proxmox Backup Server"]
  end

  WIN -- "WireGuard VPN UDP 51820" --> FW
  FW --- V10 & V20 & V30 & V40 & V50 & V60
  CLI -- "F01 HTTPS" --> WEB
  CLI -- "F02 AD/DNS" --> DC
  WEB -- "F04 8080" --> APP
  ADM -- "F06 SSH/HTTPS/RDP" --> V20 & V40 & V50 & V60
  ADM -- "F12 API 8006" --> PVE
  V10 & V20 & V50 -- "F07 1514-1515" --> SIEM
  MON -- "9100/9182 metrics" --> APP & WEB & DC
  PVE -- "F09 8007 + 22" --> PBS
```

## 2. Dependencies between services

```mermaid
flowchart TD
  PVE01[PVE01 hypervisor] --> FW[FW-OPN01: routes, DNS, NTP, VPN]
  FW --> DC01[DC01: AD and internal DNS]
  FW --> ADM[ADM-ANS01: administration and IaC]
  DC01 --> APP[SRV-APP01: Andes App]
  APP --> DB[(PostgreSQL)]
  APP --> WEB[SRV-WEB01: published proxy]
  FW --> MON[MON01: monitoring and alerts]
  FW --> SIEM[SRV-SIEM01: SIEM]
  PVE01 --> PBS[SRV-PBS01: backups]
  PKI[Andes-Root-CA / Issuing-CA on OPNsense] -.certificates.-> WEB & MON & SIEM & PVE01
  ADM -.Terraform.-> PVE01
  ADM -.Ansible.-> APP & WEB & MON & SIEM
```

Recovery order after a total loss: PVE01 and PBS → firewall → DC01 → ADM-ANS01 → app → web → monitoring and SIEM
(docs/dr/plan-continuidad.md).

## 3. Backup flow (daily window at 22:00)

```mermaid
sequenceDiagram
  participant T as PVE01 timer (22:00)
  participant P as PVE01
  participant S as SRV-SIEM01
  participant B as SRV-PBS01
  participant U as ds-usb (C:\Lab\USB-PBS)
  T->>P: andes-ventana-backup.sh
  P->>S: orderly shutdown
  P->>B: start
  P->>B: vzdump of the VMs (encrypted on PVE01)
  B->>B: verification of each backup (verify-new)
  P->>B: ssh with a restricted key: maintenance
  B->>B: retention (daily) / GC and re-verification (Sunday)
  B->>U: sync of backup copy 2 (Saturday)
  P->>B: shutdown
  P->>S: start (no matter what)
```

## 4. Flow of a configuration change

```mermaid
flowchart LR
  A[Branch on ADM-ANS01] --> B[ci-local.sh] --> C[Push and PR] --> D{CI on GitHub<br/>gitleaks, Terraform,<br/>ansible-lint, Trivy}
  D -- red --> A
  D -- green --> E[Merge to main] --> F[--check --diff] --> G[ansible-playbook / terraform apply] --> H[verificar-servicios.sh]
```
