# MITRE ATT&CK Detection Mapping

| Technique | Atomic Test | Data Source | Wazuh Rule | Alert Level | Validation |
|---|---|---|---|---:|---|
| [T1059.001 — PowerShell](https://attack.mitre.org/techniques/T1059/001/) | `T1059.001-17` — PowerShell Command Execution | Sysmon Event ID 1 | `100501` | 10 | Validated on WIN01; alert indexed in `wazuh-alerts-*` |
| [T1016 — System Network Configuration Discovery](https://attack.mitre.org/techniques/T1016/) | `T1016-1` — System Network Configuration Discovery on Windows | Sysmon Event ID 1 | Existing rules `92031`, `92032`, `92036`, `92052` (generic; not T1016-specific) | 3–4 | Validated in `INC-002`: Atomic activity correlated with endpoint telemetry and 7 Wazuh Discover hits; no dedicated T1016 rule validated |

## Detection Notes

Rule `100501` matches Sysmon process-creation telemetry where the image is PowerShell and the command line contains an encoded-command (`-e`) argument with Base64-like content. The rule was validated against the controlled Atomic Red Team test documented in [`INC-001`](incident-reports/INC-001-T1059.001-encoded-powershell-simulation.md).

This is a narrow lab detection for the tested command-line pattern, not a comprehensive detector for all PowerShell abuse. Production use would require tuning, broader test coverage, and false-positive evaluation.

## T1016 — Network Configuration Discovery

The controlled Atomic Red Team test `T1016-1` was executed on WIN01 and correlated with Sysmon Event ID 1 process-creation events. Wazuh indexed seven matching Discover hits and existing rules `92031`, `92032`, `92036`, and `92052` fired. These rules provided generic classifications and did not identify the complete activity specifically as T1016. No custom T1016 rule was installed or validated. See [`INC-002`](incident-reports/INC-002-T1016-network-configuration-discovery.md) for the investigation and evidence.
