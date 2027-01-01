# Memory dumping with comsvcs.dll
Sev: High
Tactic: Credential Access (TA0006)
Tech: OS Credential Dumping (T1003); OS Credential Dumping: LSASS Memory (T1003.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 6 Hours
src: analytics-alerts/alerts-by-name/memory-dumping-with-comsvcs-dll

## Description

A process memory dump was performed using comsvcs.dll MiniDump. This method is commonly used by attackers to dump Lsass.exe (Local Security Authority Subsystem Service) process memory to a file, so they could later extract credentials from the memory dump.

## Attacker's goals

Attackers may attempt to dump the memory of sensitive processes.

## Investigative actions

[shared B0244]

## Variations (fields that differ from the rule above)

### Memory dumping with comsvcs.dll by an AI agent
