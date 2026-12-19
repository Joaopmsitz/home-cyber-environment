# Lab Checkpoints

## Phase 1 - Network Infrastructure

### Checkpoint 01 - WIN01 GREEN Network Connectivity

**Status:** Validated

**Date:** 2026-09-28

#### WIN01 Network Configuration

| Parameter | Value |
|---|---|
| VM | WIN01 |
| Network | SOC-GREEN |
| IPv4 | `192.168.10.100` |
| Subnet | `192.168.10.0/24` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.10.1` |
| DNS Server | `192.168.10.1` |
| DNS Suffix | `home.arpa` |

#### Validation

- DHCP address assignment: PASS
- WIN01 -> pfSense connectivity: PASS
- DNS resolution through pfSense: PASS
- Internet connectivity: PASS

#### Evidence

![WIN01 network connectivity](screenshots/phase-01-network/WIN01/win01-network-connectivity.png)

The screenshot documents the network configuration assigned to WIN01 and the successful connectivity test to the pfSense gateway.


## Phase 2 - Active Directory

### Checkpoint 02 - DC01 Active Directory Deployment

**Status:** Validated

**Date:** 2026-09-28

#### DC01 Network Configuration

| Parameter | Value |
|---|---|
| VM | DC01 |
| Network | SOC-GREEN |
| IPv4 | `192.168.10.10` |
| Subnet | `192.168.10.0/24` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.10.1` |
| DNS Server | `127.0.0.1` / `::1` |
| DNS Suffix | `soclab.local` |

#### Active Directory Configuration

| Parameter | Value |
|---|---|
| Hostname | `DC01` |
| Domain | `soclab.local` |
| NetBIOS Domain | `SOCLAB` |
| Role | Active Directory Domain Services |
| Global Catalog | Enabled |
| DNS | Active Directory-integrated |

#### Validation

- Static IP configuration: PASS
- Gateway connectivity: PASS
- AD DS installation: PASS
- Domain deployment: PASS
- DNS configuration: PASS
- DNS diagnostic (`dcdiag /test:DNS`): PASS
- DC hostname configuration: PASS

#### Evidence

**Evidence 01 - DC01 Network Validation**

![DC01 network validation](screenshots/phase-02-active-directory/DC01/dc01-network-validation.png)

The screenshot documents the network configuration and connectivity validation performed on DC01 before the Active Directory deployment, including DNS connectivity through port 53 and HTTPS connectivity through port 443.

#### WIN01 Domain Integration

| Parameter | Value |
|---|---|
| Hostname | `WIN01` |
| Operating System | Windows 11 Pro |
| Domain | `soclab.local` |
| Domain Membership | `True` |
| Secure Channel | Healthy |

**Validation Date:** 2026-09-29

#### Validation

- Windows 11 Pro installation: PASS
- Domain membership: PASS
- Hostname configuration: PASS
- Secure channel (`Test-ComputerSecureChannel`): PASS

#### Evidence

**Evidence 02 - WIN01 Domain Integration**

![WIN01 domain validation](screenshots/phase-02-active-directory/WIN01/win01-domain-validation.png)

The screenshot documents the successful integration of WIN01 into the `soclab.local` Active Directory domain and the healthy secure channel between WIN01 and the domain.
## Phase 3 - Telemetry

### Checkpoint 03 - WIN01 Sysmon, PowerShell & CrowdSec Telemetry

**Status:** Validated

**Date:** 2026-10-02

#### Sysmon Configuration

| Parameter | Value |
|---|---|
| VM | WIN01 |
| Operating System | Windows 11 Pro |
| Component | Sysmon |
| Service Status | Running |
| Config File | `C:\ProgramData\Sysmon\sysmonconfig.xml` |
| Hashing Algorithm | SHA256 |
| Network Connection | Enabled |
| Operational Log | `Microsoft-Windows-Sysmon/Operational` |

#### PowerShell Logging Configuration

| Parameter | Value |
|---|---|
| Feature | PowerShell Script Block Logging |
| Status | Enabled |
| Operational Log | `Microsoft-Windows-PowerShell/Operational` |
| Event ID | 4104 |

#### CrowdSec Configuration

| Parameter | Value |
|---|---|
| VM | WIN01 |
| Component | CrowdSec Security Engine |
| Service Status | Running |
| Version | 1.8.1 |
| Windows Collection | `crowdsecurity/windows` |
| Scenario | `crowdsecurity/windows-bf` |
| Acquisition Source | Windows Security Event Log |
| Monitored Events | 4625, 4623 |
| Configuration File | `C:\ProgramData\CrowdSec\config\acquis.yaml` |

#### Events Monitored

- Event ID 1 — Process Create
- Event ID 3 — Network Connection
- Event ID 11 — File Create
- Event ID 13 — Registry Value Set
- Event ID 22 — DNS Query
- Event ID 4104 — PowerShell Script Block Logging
- Event ID 4625 — Failed Logon (CrowdSec acquisition)
- Event ID 4623 — Logoff (CrowdSec acquisition)

#### Validation

- Sysmon feature enabled: PASS
- Sysmon service installation: PASS
- Sysmon service status: PASS
- XML configuration validated: PASS
- Configuration successfully applied: PASS
- Network connection monitoring: PASS
- Event ID 1 generation: PASS
- Event ID 3 generation: PASS
- Event ID 11 generation: PASS
- Event ID 13 generation: PASS
- Event ID 22 generation: PASS
- PowerShell Script Block Logging enabled: PASS
- Event ID 4104 generation: PASS
- CrowdSec installation: PASS
- CrowdSec service status: PASS
- `crowdsecurity/windows` collection enabled: PASS
- Windows Security Event acquisition: PASS
- Event ID 4625 acquired by CrowdSec: PASS
- Event parsed successfully by CrowdSec: PASS
- `crowdsecurity/windows-bf` enabled: PASS
- Active CrowdSec alert: Not generated during validation

#### Evidence

**Evidence 01 - WIN01 Sysmon Installation**

![WIN01 Sysmon validation](screenshots/phase-03-telemetry/WIN01/win01-sysmon-validation.png)

The screenshot documents the Sysmon service running on WIN01 and the availability of the Sysmon operational log.

**Evidence 02 - WIN01 Sysmon Telemetry Validation**

![WIN01 Sysmon telemetry validation](screenshots/phase-03-telemetry/WIN01/win01-sysmon-telemetry-validation.png)

The screenshot documents the active Sysmon configuration and the generation of network, file creation, registry, and DNS telemetry events during controlled validation tests.

**Evidence 03 - WIN01 PowerShell Script Block Logging**

![WIN01 PowerShell Script Block Logging](screenshots/phase-03-telemetry/WIN01/win01-powershell-scriptblock-validation.png)

The screenshot documents PowerShell Script Block Logging enabled on WIN01 and the generation of Event ID 4104 in the PowerShell operational log.

**Evidence 04 - WIN01 CrowdSec Validation**

![WIN01 CrowdSec validation](screenshots/phase-03-telemetry/WIN01/win01-crowdsec-validation.png)

The screenshot documents the CrowdSec Windows collection, the enabled `windows-bf` scenario, and successful acquisition and parsing of Windows Security events.

## Phase 4 - SIEM

### Checkpoint 04 - SIEM01 Wazuh Deployment

**Status:** Validated

**Date:** 2026-10-06

#### SIEM01 Configuration

| Parameter | Value |
|---|---|
| VM | SIEM01 |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Network | SOC-GREEN |
| IPv4 | `192.168.10.20` |
| Subnet | `192.168.10.0/24` |
| Default Gateway | `192.168.10.1` |
| DNS Server | `192.168.10.10` |
| CPU | 4 vCPU |
| RAM | 8 GB |
| Disk | 48 GB LVM |

#### Wazuh Deployment

| Parameter | Value |
|---|---|
| Wazuh Version | `4.14.8` |
| Deployment Type | All-in-one |
| Wazuh Indexer | Installed |
| Wazuh Manager | Installed |
| Filebeat | Installed |
| Wazuh Dashboard | Installed |
| Dashboard Port | `443` |

#### Validation

- Ubuntu Server installation: PASS
- Static IP configuration: PASS
- Gateway connectivity: PASS
- DNS resolution: PASS
- Wazuh repository configuration: PASS
- Wazuh Indexer installation: PASS
- Wazuh Indexer service status: PASS
- Wazuh Indexer cluster initialization: PASS
- Wazuh Manager installation: PASS
- Wazuh Manager service status: PASS
- Filebeat installation: PASS
- Filebeat service status: PASS
- Wazuh Dashboard installation: PASS
- Wazuh Dashboard service status: PASS
- Wazuh web application initialization: PASS

#### Evidence

**Evidence 01 - SIEM01 Wazuh Services Validation**

![SIEM01 Wazuh services validation](screenshots/phase-04-siem/SIEM01/siem01-wazuh-services-validation.png)

The screenshot documents the active Wazuh Indexer, Wazuh Manager, Filebeat, and Wazuh Dashboard services on SIEM01.

#### Current Scope

The Wazuh SIEM infrastructure is deployed and operational. WIN01 has been onboarded as a Wazuh Agent, and Sysmon and PowerShell telemetry have been received and verified on SIEM01.

#### WIN01 Agent Onboarding

**Date:** 2026-11-30

| Parameter | Value |
|---|---|
| VM | WIN01 |
| Operating System | Windows 11 Pro |
| Agent Version | `4.14.8` |
| Agent ID | `001` |
| Manager IP | `192.168.10.20` |
| Agent Name | `WIN01` |
| Authentication | Successful |
| Service | WazuhSvc — Running |

#### Validation

- Wazuh Agent installation: PASS
- Manager configuration: PASS
- Agent authentication: PASS
- Agent status (Active): PASS
- WIN01 to SIEM01 connectivity (TCP 1514/1515): PASS
- Sysmon event ingestion: PASS
- PowerShell Event ID 4104 ingestion: PASS
- Temporary raw event archiving disabled after validation: PASS

#### Evidence

**Evidence 02 - WIN01 Wazuh Agent Service**

![WIN01 Wazuh Agent service](screenshots/phase-04-siem/WIN01/win01-agent-service-running.png)

**Evidence 03 - WIN01 Sysmon Events Received**

![WIN01 Sysmon events received by SIEM01](screenshots/phase-04-siem/SIEM01/win01-sysmon-events-received.png)

**Evidence 04 - WIN01 PowerShell Event 4104**

![WIN01 PowerShell events received by SIEM01](screenshots/phase-04-siem/SIEM01/win01-powershell-4104-received.png)

The evidence documents successful agent onboarding and the reception of Sysmon and PowerShell telemetry by SIEM01.

## Phase 5 - Attack Simulation

### Checkpoint 05 - Attacker Environment and Atomic Red Team Preparation

**Status:** Validated — controlled Atomic execution and custom Wazuh detection confirmed.

**Date:** 2026-12-11

#### Attacker VM Configuration

| Parameter | Value |
|---|---|
| VM | Athena OS |
| Role | Attack Simulation |
| Interface | `enp0s3` |
| IPv4 | `192.168.10.103` |
| Network | SOC-GREEN |
| Subnet | `192.168.10.0/24` |

#### Network Connectivity Validation

- Athena OS → DC01 (`192.168.10.10`): PASS
- Athena OS → WIN01 (`192.168.10.100`): PASS after configuring a source-restricted ICMPv4 firewall rule.
- WIN01 firewall remained enabled.
- ICMPv4 inbound permission restricted to `192.168.10.103`.

#### Atomic Red Team Installation

| Parameter | Value |
|---|---|
| Target VM | WIN01 |
| Invoke-AtomicRedTeam | `2.3.0` |
| powershell-yaml | `0.4.12` |
| Installation Path | `C:\AtomicRedTeam\atomics` |
| Installation Option | `-NoPayloads` |
| YAML Definitions | 351 |

#### Validation

- NuGet provider installation: PASS
- PowerShell Gallery registration: PASS
- Atomic Red Team module installation: PASS
- Module import: PASS
- `Invoke-AtomicTest` command availability: PASS
- `Install-AtomicsFolder` function loaded: PASS
- Atomics directory created: PASS
- YAML definitions extracted: PASS
- T1059.001 test discovery: PASS
- Atomic attack execution (`T1059.001-17`): PASS
- Sysmon Event ID 1 telemetry validation during attack simulation: PASS
- Custom Wazuh rule `100501` and level-10 alert validation: PASS
- First incident triage and documentation: PASS

#### Evidence

**Evidence 01 - Atomic Red Team Installation and Test Discovery**

![Atomic Red Team installation and test discovery](https://raw.githubusercontent.com/Joaopmsitz/home-cyber-environment/main/screenshots/phase-05-attack-simulation/WIN01/atomic-red-team-installation-and-test-discovery.png)

The screenshot documents the Atomic Red Team installation, 351 YAML definitions, and discovery of the T1059.001 PowerShell test entries without executing them.

For the technical procedure and environment details, see [`docs/07-attack-detection-response.md`](docs/07-attack-detection-response.md).
#### Detection Validation - Atomic Test #17

**Validation Date:** 2026-12-16

- Atomic Test `T1059.001-17` executed successfully on WIN01: PASS
- Sysmon Event ID 1 recorded `powershell.exe` with encoded-command arguments: PASS
- Custom Wazuh rule `100501` installed and configuration validated: PASS
- Wazuh Manager service after rule deployment: Active
- Wazuh alert `100501` generated at level 10 and visible in `wazuh-alerts-*`: PASS
- MITRE ATT&CK mapping `T1059.001`: PASS
- Event ID 4104 specifically tied to the Atomic execution: Not confirmed; not required for the validated Sysmon-based detection.
- Alert triage, response, recovery, and incident report: PASS — completed and documented in Phase 6 / INC-001.

**Evidence 02 - Wazuh Custom Detection Alert**

![Wazuh alert 100501](screenshots/phase-05-attack-simulation/SIEM01/wazuh-alert-100501-encoded-powershell.png)

The evidence confirms that the custom rule matched the WIN01 Sysmon process-creation event and generated a level-10 Wazuh alert mapped to MITRE ATT&CK `T1059.001`.

## Phase 6 - SOC Operations

### Checkpoint 06 - First Alert Investigation and Response

**Status:** Validated for the first controlled scenario.

**Date:** 2026-12-19

#### Incident Triage

- Wazuh alert `100501`, level `10`, identified on WIN01: PASS
- Source event correlated to Sysmon Event ID `1`: PASS
- Process command line and parent process reviewed: PASS
- Activity correlated with authorized Atomic Test `T1059.001-17`: PASS
- MITRE ATT&CK mapping `T1059.001`: PASS
- Child process PID `8400` confirmed no longer running: PASS
- PowerShell Event ID `4104` specifically tied to the Atomic test: Not confirmed; not required for the validated Sysmon-based detection.

#### Response and Recovery

- Incident classified as authorized security testing / benign positive: PASS
- No endpoint isolation performed; containment was not warranted for the approved benign test: PASS
- Process-state verification recorded: PASS
- Wazuh Manager remained active after custom-rule deployment: PASS
- Incident report created: [`INC-001-T1059.001-encoded-powershell-simulation.md`](detections/incident-reports/INC-001-T1059.001-encoded-powershell-simulation.md)

#### Evidence

**Evidence 01 - Process Termination Verification**

![WIN01 process termination verification](screenshots/phase-05-attack-simulation/WIN01/incident-process-termination.png)

**Evidence 02 - Wazuh Detection Alert**

![Wazuh custom detection alert](screenshots/phase-05-attack-simulation/SIEM01/wazuh-alert-100501-encoded-powershell.png)

The checkpoint validates one end-to-end SOC workflow. Broader detection coverage and additional scenarios remain optional future improvements.


### Additional Investigation — INC-002: Network Configuration Discovery

**Date:** 2026-12-19

- Authorized Atomic Red Team test `T1016-1` executed on WIN01: PASS (exit code `0`).
- Sysmon Event ID `1` process-creation telemetry observed on WIN01: PASS.
- Wazuh indexed seven matching WIN01 Sysmon Event ID `1` Discover hits: PASS.
- Existing Wazuh rules `92031`, `92032`, `92036`, and `92052` observed: PASS.
- Dedicated custom Wazuh detection for T1016: Not implemented or validated.
- Incident report: [`INC-002-T1016-network-configuration-discovery.md`](detections/incident-reports/INC-002-T1016-network-configuration-discovery.md).

Evidence is stored under `screenshots/phase-06-soc-operations/`. See the incident report for endpoint, SIEM, and investigation details.
