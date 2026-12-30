# Rundll32.exe spawns conhost.exe

ID: analytics/rundll32-exe-spawns-conhost-exe
Severity: Medium
Type: analytics_bioc
MITRE: System Binary Proxy Execution: Rundll32 (T1218.011)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: LOLBIN Execution Analytics

This unusual parent-child process relationship may indicate that an attacker has abused rundll32.exe to run a console-based application such as PowerShell.

## Goal

Evading detections by running code from a signed Microsoft executable.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
