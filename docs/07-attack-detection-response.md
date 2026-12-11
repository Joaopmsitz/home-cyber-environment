# Attack Simulation & Detection

## Status

🟡 In Progress

The attacker environment and Atomic Red Team preparation have been validated. Controlled test execution, SIEM detection validation, and incident investigation are pending.

## Lab Environment

| Component | Configuration |
|---|---|
| Attacker VM | Athena OS |
| Attacker IPv4 | `192.168.10.103` |
| Attacker Interface | `enp0s3` |
| Target Endpoint | WIN01 |
| Target IPv4 | `192.168.10.100` |
| Domain Controller | DC01 |
| Domain Controller IPv4 | `192.168.10.10` |
| Network | SOC-GREEN |
| Subnet | `192.168.10.0/24` |

## Network Connectivity Validation

Connectivity between the attacker VM and the internal Windows systems was validated.

| Test | Result |
|---|---|
| Athena OS → DC01 (ICMP) | PASS — 0% packet loss |
| Athena OS → WIN01 (ICMP) | PASS — after firewall rule configuration |

### WIN01 Firewall Configuration

An inbound Windows Defender Firewall rule was created to permit ICMPv4 echo requests only from the Athena OS address.

| Parameter | Value |
|---|---|
| Rule Name | `SOC Lab - ICMPv4 from Athena` |
| Direction | Inbound |
| Protocol | ICMPv4 |
| ICMP Type | 8 (Echo Request) |
| Remote Address | `192.168.10.103` |
| Profile | Domain |
| Action | Allow |
| Enabled | True |

The firewall remained enabled. The rule is restricted to ICMPv4 traffic originating from the lab attacker VM.

## Atomic Red Team Preparation

Atomic Red Team was installed on WIN01 using PowerShell modules from the PowerShell Gallery.

| Component | Version / Details |
|---|---|
| Invoke-AtomicRedTeam | `2.3.0` |
| powershell-yaml | `0.4.12` |
| Atomics Installation Path | `C:\AtomicRedTeam\atomics` |
| Installation Mode | `-NoPayloads` |
| YAML Definitions | 351 files |

The `Install-AtomicsFolder` function was loaded from the project's installation script.

The `-NoPayloads` option was used to retrieve Atomic Red Team YAML definitions without downloading the test payload directories.

### Validation

- PowerShell module installation: PASS
- `Invoke-AtomicRedTeam` module import: PASS
- `Invoke-AtomicTest` command availability: PASS
- `Install-AtomicsFolder` function availability: PASS
- Atomics directory creation: PASS
- YAML definition count: 351
- Atomic test discovery: PASS

## MITRE ATT&CK Test Discovery

The following command was used to list available tests associated with PowerShell execution:

```powershell
Invoke-AtomicTest T1059.001 -ShowDetailsBrief
```

MITRE ATT&CK technique:

- **T1059.001 — Command and Scripting Interpreter: PowerShell**

The command displayed the available test definitions without executing them.

**Important:** No Atomic Red Team attack tests have been executed at this checkpoint.

## Evidence

### Evidence 01 — Atomic Red Team Installation and Test Discovery

![Atomic Red Team installation and test discovery](../screenshots/phase-05-attack-simulation/WIN01/atomic-red-team-installation-and-test-discovery.png)

The screenshot documents the installation process, successful creation of the Atomics directory, validation of 351 YAML definitions, and discovery of the T1059.001 test entries.

## Next Steps

1. Select a controlled Atomic Red Team test.
2. Review its prerequisites and expected behavior.
3. Execute the test against WIN01.
4. Validate Sysmon telemetry.
5. Confirm event ingestion and detection in Wazuh.
6. Map the observed activity to MITRE ATT&CK.
7. Document the investigation and response.
