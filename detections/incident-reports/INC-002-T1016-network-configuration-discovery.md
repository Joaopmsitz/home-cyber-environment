# Incident Report INC-002 — System Network Configuration Discovery

## Executive Summary

A controlled Atomic Red Team test (`T1016-1`) was executed on WIN01 to validate endpoint telemetry for System Network Configuration Discovery. The test ran the Windows commands `ipconfig /all`, `netsh interface show interface`, `arp -a`, `nbtstat -n`, and `net config`, and completed with exit code `0`.

Sysmon recorded process-creation events (Event ID `1`), and Wazuh indexed seven matching WIN01 events in `wazuh-alerts-*`. Existing Wazuh rules `92031`, `92032`, `92036`, and `92052` fired. These were existing generic detections; none was a custom T1016-specific rule. The activity was correlated with the authorized Atomic simulation and documented as a benign lab test.

| Field | Value |
|---|---|
| Case ID | `INC-002` |
| Classification | Authorized security test / benign positive |
| Endpoint | WIN01 (`192.168.10.100`) |
| Agent | `001` |
| SIEM | Wazuh Manager `siem01` |
| MITRE ATT&CK | `T1016` — System Network Configuration Discovery |
| Atomic Test | `T1016-1` — System Network Configuration Discovery on Windows |
| Atomic Test GUID | `970ab6a1-0157-4f3f-9a73-ec4166754b23` |
| Source telemetry | Sysmon Event ID `1` — Process Create |
| Wazuh result | 7 matching Discover hits; existing rules `92031`, `92032`, `92036`, `92052` observed |
| Custom T1016 detection | Not implemented or validated |
| Disposition | Authorized simulation; no containment required for this controlled test |

## Timeline

All times below are local time (UTC-03) unless otherwise stated.

| Time | Event |
|---|---|
| 2026-12-19 17:30 | Atomic Red Team test `T1016-1` executed on WIN01 and completed with exit code `0`. |
| 2026-12-19 17:30:22.983 | Sysmon process-creation event recorded `cmd.exe` (PID `9612`), launched by PowerShell (PID `7496`). |
| 2026-12-19 17:30:22–17:30:28 | Sysmon recorded the test's child processes, including `ipconfig.exe`, `netsh.exe`, `arp.exe`, `nbtstat.exe`, and `net.exe`. |
| 2026-12-19 17:30:24.451 | Wazuh Discover displayed the `net.exe` event associated with rule `92036`. |
| 2026-12-19 17:30 | Wazuh Discover query for WIN01 and Sysmon Event ID `1` returned seven hits in `wazuh-alerts-4.x-2026.12.19`. |

## Execution Details

The Atomic test output confirmed the following commands were executed:

```cmd
ipconfig /all
netsh interface show interface
arp -a
nbtstat -n
net config
```

The test output showed WIN01's network configuration, including IPv4 address `192.168.10.100`, default gateway `192.168.10.1`, and DNS server `192.168.10.10`. The ARP output also listed local network peers, including `192.168.10.1`, `192.168.10.10`, and `192.168.10.20`.

The Atomic test completed successfully with exit code `0`.

## Endpoint Telemetry — Sysmon

Sysmon Event ID `1` recorded the process chain below:

```text
powershell.exe (PID 7496)
  └── cmd.exe (PID 9612)
       ├── conhost.exe (PID 9404)
       ├── ipconfig.exe (PID 10236)
       ├── netsh.exe (PID 3628)
       ├── arp.exe (PID 5492)
       ├── nbtstat.exe (PID 9468)
       └── net.exe (PID 9696)
            └── net1.exe (PID 5464)
```

The Wazuh event detail for `net.exe` contained:

| Field | Observed value |
|---|---|
| `data.win.system.eventID` | `1` — Sysmon Process Create |
| `data.win.system.computer` | `WIN01.soclab.local` |
| `data.win.eventdata.image` | `C:\\Windows\\System32\\net.exe` |
| `data.win.eventdata.commandLine` | `net config` |
| `data.win.eventdata.processId` | `9696` |
| `data.win.eventdata.parentImage` | `C:\\Windows\\System32\\cmd.exe` |
| `data.win.eventdata.parentProcessId` | `9612` |
| `data.win.eventdata.parentCommandLine` | `cmd.exe /c ipconfig /all & netsh interface show interface & arp -a & nbtstat -n & net config` |
| `data.win.eventdata.user` | `WIN01\\fidok` |
| `data.win.eventdata.utcTime` | `2026-12-19 20:30:28.741` |
| `data.win.system.eventRecordID` | `6836026` |

The Sysmon UTC event time corresponds to approximately `17:30:28.741` local time (UTC-03).

## Wazuh Alert Analysis

The Discover search used was:

```text
agent.name: "WIN01" AND data.win.system.eventID: "1"
```

It returned seven hits for the investigation window. The observed existing Wazuh rules were:

| Rule ID | Level | Existing rule description / observed behavior |
|---|---:|---|
| `92031` | 3 | `Discovery activity executed` — observed on the `net1.exe` event; existing MITRE mapping was Account Discovery (`T1087`). |
| `92032` | 3 | `Suspicious Windows cmd shell execution` — observed on command execution events; existing mapping included `T1087` and `T1059.003`. |
| `92036` | 3 | `A C:\\Windows\\System32\\net.exe binary was started by a Windows cmd shell`. |
| `92052` | 4 | `Windows command prompt started by an abnormal process`. |

These alerts show that Wazuh ingested the Sysmon process events and that its pre-existing rules classified several parts of the command execution chain.

**Detection limitation:** the observed Wazuh rules did not identify the complete activity specifically as MITRE ATT&CK `T1016`. Their existing rule descriptions and MITRE mappings were broader or mapped to other techniques. No custom T1016 rule was installed or validated as part of this incident.

The Discover results were stored in index `wazuh-alerts-4.x-2026.12.19`.

## Triage and Analysis

1. Confirmed that the Atomic Red Team test was intentionally executed on WIN01.
2. Correlated the Atomic test output and its five commands with the Sysmon process-creation telemetry.
3. Correlated the process chain from PowerShell (PID `7496`) to CMD (PID `9612`) and the child commands.
4. Confirmed that Wazuh indexed seven matching Sysmon Event ID `1` records for WIN01.
5. Reviewed the existing Wazuh rules that fired and distinguished their generic classifications from a T1016-specific detection.
6. Classified the activity as an authorized security simulation / benign positive.

## Response and Disposition

**Disposition:** Authorized Atomic Red Team simulation; no containment required.

The activity was intentionally generated for this lab investigation and the selected test consisted of read-oriented network-configuration discovery commands. No host isolation or account disablement was performed.

This disposition applies only to the controlled test documented in this report. It does not imply that similar discovery commands should be treated as benign in other contexts.

## Evidence

### Evidence 01 — Atomic Red Team Execution on WIN01

![Atomic Red Team T1016-1 execution output](../../screenshots/phase-06-soc-operations/WIN01/atomic-t1016-1-network-discovery-execution.png)

### Evidence 02 — Sysmon Process-Creation Telemetry on WIN01

![Sysmon process creation events for T1016-1](../../screenshots/phase-06-soc-operations/WIN01/atomic-t1016-1-sysmon-process-creation.png)

### Evidence 03 — Wazuh Event Detail on SIEM01

![Wazuh T1016 net config event detail](../../screenshots/phase-06-soc-operations/SIEM01/wazuh-t1016-net-config-event-detail.png)

The Wazuh screenshot documents the indexed Sysmon Event ID `1` record for `net.exe`, including its command line, parent command line, process IDs, agent, and event metadata.

## Conclusion

The Home SOC Lab validated the endpoint-to-SIEM telemetry path for a controlled MITRE ATT&CK `T1016` network-configuration discovery simulation. Atomic Red Team execution was correlated with Sysmon Event ID `1` events and seven Wazuh Discover hits. Existing Wazuh rules `92031`, `92032`, `92036`, and `92052` generated alerts, but a dedicated T1016 detection was not implemented or validated. This report documents the observed behavior and the current detection coverage without claiming a custom T1016 rule.
