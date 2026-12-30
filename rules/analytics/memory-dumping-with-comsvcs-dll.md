# Memory dumping with comsvcs.dll

ID: analytics/memory-dumping-with-comsvcs-dll
Severity: High
Type: analytics_bioc
MITRE: OS Credential Dumping (T1003), OS Credential Dumping: LSASS Memory (T1003.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent

A process memory dump was performed using comsvcs.dll MiniDump. This method is commonly used by attackers to dump Lsass.exe (Local Security Authority Subsystem Service) process memory to a file, so they could later extract credentials from the memory dump.

## Goal

Attackers may attempt to dump the memory of sensitive processes.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Memory dumping with comsvcs.dll by an AI agent

Name: Memory dumping with comsvcs.dll by an AI agent
