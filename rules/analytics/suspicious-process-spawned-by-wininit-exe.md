# Suspicious Process Spawned by wininit.exe

ID: analytics/suspicious-process-spawned-by-wininit-exe
Severity: Medium
Type: analytics_bioc
MITRE: Masquerading (T1036)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

An unusual process was spawned by wininit.exe, possibly indicating malicious local or remote code execution.

## Goal

Gain code execution on the host.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
