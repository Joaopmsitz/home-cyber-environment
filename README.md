# Home SOC Lab

A virtualized Security Operations Center (SOC) lab built from scratch using VirtualBox to simulate a small enterprise environment and practice security monitoring, threat detection, incident investigation, and response.

The lab is initially inspired by the **Building a SOC Lab at Home** learning path from LetsDefend, but is independently expanded and customized to develop practical Blue Team and SOC skills.

> **Status:** ✅ v1.0 core SOC workflow validated

---

## 🎯 Objectives

The main goal of this project is to build a realistic and isolated security environment where the complete SOC workflow can be practiced:

**Attack → Telemetry → Detection → Alert → Investigation → MITRE ATT&CK Mapping → Response → Incident Documentation**

The lab focuses on developing practical skills in:

* Security Monitoring
* Threat Detection & Detection Engineering
* Incident Response
* Active Directory Security
* Windows & Network Security
* Log Analysis & Endpoint Telemetry
* Threat Hunting
* MITRE ATT&CK

---

## 🏗️ Architecture

The Home SOC Lab has an implemented on-premises environment and a separately documented target architecture for future Linux, honeynet, and Azure hybrid-cloud extensions.

### Current Architecture — Implemented

The diagram below represents the environment that is currently deployed and validated. The ORANGE network is configured on pfSense, but it does not yet contain the planned Linux server.

```text
                              INTERNET
                                 |
                           VirtualBox NAT
                                 |
                         +---------------+
                         |  SOC-pfSense  |
                         | WAN / Firewall|
                         +-------+-------+
                                 |
               +-----------------+-----------------+
               |                                   |
       GREEN — 192.168.10.0/24           ORANGE — 192.168.20.0/24
           Internal LAN                         DMZ (empty)
               |                                   |
     +---------+----------+----------+             |
     |         |          |          |             |
   DC01      WIN01      SIEM01   ATTACKER01        |
  AD / DNS  Windows /   Wazuh     Athena OS        |
             Sysmon     SIEM    Controlled tests   |
     |         |          |          |             |
     |         +----------+----------+             |
     |             telemetry / SOC workflow       |
     +--------------------------------------------+
                           |
                           v
                Detection & Investigation
                           |
                           v
                  MITRE ATT&CK Mapping
                           |
                           v
                 Response & Incident Report
```

**Implemented components:**

| Component | Network | Address | Status |
|---|---|---|---|
| SOC-pfSense | WAN / GREEN / ORANGE | GREEN: `192.168.10.1`; ORANGE: `192.168.20.1` | Configured |
| DC01 | GREEN | `192.168.10.10` | Deployed |
| WIN01 | GREEN | `192.168.10.100` | Deployed; Sysmon and Wazuh Agent onboarded |
| SIEM01 | GREEN | `192.168.10.20` | Deployed; Wazuh all-in-one |
| ATTACKER01 | GREEN | `192.168.10.103` | Deployed; Athena OS |

### Planned Target Architecture — Local Honeynet and Azure

The following is the intended expansion. These systems and connections are **not deployed yet**.

```text
                         LOCAL HOME SOC LAB
                         ------------------
                              INTERNET
                                 |
                           VirtualBox NAT
                                 |
                         +---------------+
                         |  SOC-pfSense  |
                         |   Firewall    |
                         +-------+-------+
                                 |
             +-------------------+--------------------+
             |                   |                    |
           GREEN               ORANGE               HONEYNET
       192.168.10.0/24      192.168.20.0/24      192.168.30.0/24
        EXISTING              PLANNED HOST            PLANNED
             |                   |                    |
     +-------+-------+       Linux01             HONEYPOT01
     |       |       |    Ubuntu Server             Cowrie
   DC01    WIN01   SIEM01  Wazuh Agent           SSH / Telnet
             |       ^                             |
         ATTACKER01  |                             |
          Athena OS  +------ security logs --------+
             |
             +---- controlled tests against approved lab targets

                 SIEM01 — Wazuh monitoring
                            |
                   Detection / Hunting
                            |
                   Incident Response


                 MICROSOFT AZURE (PLANNED)
                 -------------------------
                       Azure VNet
                     10.20.0.0/16
                            |
                 +----------+----------+
                 |                     |
             Cloud Linux VM      Cloud Honeypot
              (planned)             (future)
                 |
          Cloud telemetry
                 |
       Optional hybrid Site-to-Site
             IPsec VPN
                 |
             SOC-pfSense
```

**Planned components:**

| Component | Network | Proposed address | Purpose |
|---|---|---|---|
| Linux01 | ORANGE | `192.168.20.10` | Ubuntu Server, legitimate DMZ workload, Wazuh Agent |
| HONEYNET segment | Separate pfSense interface | `192.168.30.0/24` | Isolated network for deception systems |
| HONEYPOT01 | HONEYNET | `192.168.30.10` | Ubuntu Server running Cowrie SSH/Telnet honeypot |
| Azure VNet | Microsoft Azure | `10.20.0.0/16` | Isolated cloud network |
| Azure Linux VM | Azure VNet subnet | `10.20.1.10` | Cloud workload and Wazuh telemetry |
| Azure cloud honeypot | Azure VNet subnet | To be defined | Optional later experiment |

The planned honeynet will be isolated from GREEN and ORANGE. Firewall rules will permit only explicitly required management and telemetry flows. Honeypot systems will not have unrestricted access to internal systems.

The Azure extension will be designed only after checking the active student subscription, remaining credit, and estimated operating costs. A Site-to-Site IPsec VPN between pfSense and Azure is optional and will not be provisioned until its ongoing cost is understood. Wazuh remains the primary SIEM for the initial hybrid experiment; Microsoft Sentinel may be evaluated separately.

All attack simulations are restricted to systems intentionally deployed and controlled for this project.

For implementation details and validation history, see [`CHECKPOINTS.md`](CHECKPOINTS.md) and the technical documentation under [`docs/`](docs/).

---

## 🧰 Technology Stack

| Category                      | Technology                          |
| ----------------------------- | ----------------------------------- |
| Virtualization                | VirtualBox                          |
| Firewall / Network Security   | pfSense                             |
| Identity & Directory Services | Active Directory                    |
| Endpoint                      | Windows 11 Pro                      |
| Endpoint Telemetry            | Sysmon                              |
| Security Engine               | CrowdSec                             |
| SIEM                          | Wazuh                               |
| Attack Simulation             | Athena OS / Atomic Red Team         |
| Detection Framework           | MITRE ATT&CK                        |

---

## 🖥️ Lab Environment

### Deployed Systems

| Hostname | Role | Network | IP Address |
|---|---|---|---|
| `SOC-pfSense` | Firewall / Router | WAN / GREEN / ORANGE | GREEN: `192.168.10.1`; ORANGE: `192.168.20.1` |
| `DC01` | Active Directory / DNS | GREEN | `192.168.10.10` |
| `WIN01` | Windows endpoint / Sysmon | GREEN | `192.168.10.100` |
| `SIEM01` | Wazuh all-in-one SIEM | GREEN | `192.168.10.20` |
| `ATTACKER01` | Athena OS / authorized simulations | GREEN | `192.168.10.103` |

### Planned Systems

| Hostname | Role | Network | Proposed IP |
|---|---|---|---|
| `Linux01` | Ubuntu Server / DMZ workload | ORANGE | `192.168.20.10` |
| `HONEYPOT01` | Ubuntu Server / Cowrie honeypot | HONEYNET | `192.168.30.10` |
| Azure Linux VM | Cloud workload | Azure VNet | `10.20.1.10` |
| Azure cloud honeypot | Optional cloud deception workload | Azure VNet | To be defined |

### Network Segmentation

| Network | Purpose | Subnet | Status |
|---|---|---|---|
| WAN | Internet connectivity through VirtualBox NAT | DHCP | Configured |
| GREEN | Internal enterprise / SOC network | `192.168.10.0/24` | Configured and in use |
| ORANGE | DMZ for Linux services | `192.168.20.0/24` | Configured; Linux host planned |
| HONEYNET | Isolated honeypot network | `192.168.30.0/24` | Planned |
| Azure VNet | Hybrid cloud workloads | `10.20.0.0/16` | Planned |

## 📁 Repository Structure

```text
home-cyber-environment/
│
├── README.md
├── CHECKPOINTS.md
│
├── docs/
│   ├── 00-architecture.md
│   ├── 01-pfsense.md
│   ├── 02-active-directory.md
│   ├── 03-windows-workstation.md
│   ├── 04-sysmon.md
│   ├── 05-crowdsec.md
│   ├── 06-siem-wazuh.md
│   └── 07-attack-detection-response.md
│
├── configs/
│   ├── sysmon/
│   │   └── sysmonconfig.xml
│   ├── crowdsec/
│   └── wazuh/
│
├── detections/
│   ├── mitre-attack-mapping.md
│   └── incident-reports/
│
├── screenshots/
│
└── scripts/
```

### Repository Organization

* **`README.md`** — Project overview, architecture, technologies, and roadmap.
* **`CHECKPOINTS.md`** — Detailed implementation checklist and validation criteria.
* **`docs/`** — Technical documentation for each component of the lab.
* **`configs/`** — Configuration files used by security tools and services.
* **`detections/`** — Detection engineering, MITRE ATT&CK mapping, and incident reports.
* **`screenshots/`** — Visual evidence from the lab environment.
* **`scripts/`** — Automation and utility scripts.

---

## 🚧 Roadmap

The lab is being developed incrementally, with each phase validated before moving to the next.

| Phase | Focus                                                            | Status |
| ----- | ---------------------------------------------------------------- | ------ |
| 1     | Network Infrastructure — pfSense, GREEN/ORANGE                   | ✅      |
| 2     | Active Directory — DC01, WIN01, domain join                      | ✅      |
| 3     | Security Telemetry — Sysmon, CrowdSec                            | ✅      |
| 4     | SIEM — Wazuh deployment & dashboards                             | ✅     |
| 5     | Attack Simulation — attacker VM & scenarios                      | ✅ Validated |
| 6     | SOC Operations — investigation, MITRE mapping & incident reports | ✅ Validated |
| 7     | Linux Server — Ubuntu deployment and Wazuh onboarding | Planned |
| 8     | Local Honeynet — isolated network and Cowrie honeypot | Planned |
| 9     | Azure Foundation — VNet, NSGs and cloud Linux workload | Planned |
| 10    | Hybrid Connectivity — pfSense to Azure Site-to-Site VPN | Planned |
| 11    | Cloud Detection — cloud honeypot, telemetry and threat hunting | Planned |

Detailed criteria, tasks, and validation steps for each phase are documented in [`CHECKPOINTS.md`](CHECKPOINTS.md).

---

## 🔎 Detection & Investigation

Once the monitoring infrastructure is operational, attack scenarios will be executed against intentionally deployed lab systems.

Each scenario follows a structured SOC investigation workflow:

```text
Attack
  ↓
Telemetry Generation
  ↓
Detection
  ↓
Alert Triage
  ↓
Investigation
  ↓
MITRE ATT&CK Mapping
  ↓
Response
  ↓
Incident Documentation
```

Investigation results and detection coverage are tracked under:

* [`detections/mitre-attack-mapping.md`](detections/mitre-attack-mapping.md) — MITRE ATT&CK techniques covered and corresponding detection rules.
* [`detections/incident-reports/`](detections/incident-reports/) — Individual incident investigation reports.

The objective is not only to generate alerts, but to understand **why an alert was triggered, what happened on the endpoint or network, how the activity maps to an adversary technique, and how the incident should be handled by a SOC analyst.**

The first scoped SOC workflow is validated: Atomic Red Team test `T1059.001-17` generated Sysmon Event ID 1 telemetry, matched custom Wazuh rule `100501` (level 10), and was triaged as an authorized benign simulation. The response decision, process-state verification, and incident report are documented in [`INC-001`](detections/incident-reports/INC-001-T1059.001-encoded-powershell-simulation.md). This v1.0 baseline demonstrates one end-to-end scenario; broader detection coverage remains a future extension. A second controlled investigation, [`INC-002`](detections/incident-reports/INC-002-T1016-network-configuration-discovery.md), documents Atomic Red Team `T1016-1`, Sysmon process telemetry, and the existing Wazuh rules that fired; it explicitly records that no dedicated T1016 rule was validated.

---

## 📚 References & Resources

This project uses official documentation and security learning resources as technical references, including:

* LetsDefend
* Microsoft Documentation
* Microsoft Sysinternals
* MITRE ATT&CK
* pfSense Documentation
* CrowdSec Documentation
* Wazuh Documentation

The lab is independently implemented and documented, with configurations and attack scenarios adapted to the objectives of this project.

Official download links, software sources, and other resources used to build the environment are maintained separately in:

**[`home-soc-lab-resources`](https://github.com/Joaopmsitz/home-soc-lab-resources)**

---

## ⚠️ Disclaimer

This project is intended exclusively for **education, defensive security training, and authorized security testing**.

All attack simulations are performed against systems intentionally deployed and controlled within this isolated laboratory environment.

No unauthorized systems or production environments are targeted.
