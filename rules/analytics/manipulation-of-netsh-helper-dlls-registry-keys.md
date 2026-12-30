# Manipulation of netsh helper DLLs Registry keys

ID: analytics/manipulation-of-netsh-helper-dlls-registry-keys
Severity: Medium
Type: analytics_bioc
MITRE: Event Triggered Execution: Netsh Helper DLL (T1546.007)
Tactics: Persistence (TA0003)
Data sources: XDR Agent

Registering netsh helper DLLs is uncommon, and could be used by malware for persistence.

## Goal

Command execution and persistence on the host.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
