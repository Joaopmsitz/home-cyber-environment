# MITRE ATT&CK Detection Mapping

| Technique | Atomic Test | Data Source | Wazuh Rule | Alert Level | Validation |
|---|---|---|---|---:|---|
| [T1059.001 — PowerShell](https://attack.mitre.org/techniques/T1059/001/) | `T1059.001-17` — PowerShell Command Execution | Sysmon Event ID 1 | `100501` | 10 | Validated on WIN01; alert indexed in `wazuh-alerts-*` |

## Detection Notes

Rule `100501` matches Sysmon process-creation telemetry where the image is PowerShell and the command line contains an encoded-command (`-e`) argument with Base64-like content. The rule was validated against the controlled Atomic Red Team test documented in [`INC-001`](incident-reports/INC-001-encoded-powershell-simulation.md).

This is a narrow lab detection for the tested command-line pattern, not a comprehensive detector for all PowerShell abuse. Production use would require tuning, broader test coverage, and false-positive evaluation.
