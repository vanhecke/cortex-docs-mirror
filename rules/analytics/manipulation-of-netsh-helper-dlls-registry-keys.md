# Manipulation of netsh helper DLLs Registry keys
Sev: Medium
Tactic: Persistence (TA0003)
Tech: Event Triggered Execution: Netsh Helper DLL (T1546.007)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 6 Hours
src: analytics-alerts/alerts-by-name/manipulation-of-netsh-helper-dlls-registry-keys

## Description

Registering netsh helper DLLs is uncommon, and could be used by malware for persistence.

## Attacker's goals

Command execution and persistence on the host.

## Investigative actions

[shared B0248]
