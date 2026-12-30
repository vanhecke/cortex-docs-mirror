# Suspicious .NET process loads an MSBuild DLL

ID: analytics/suspicious-net-process-loads-an-msbuild-dll
Severity: Medium
Type: analytics_bioc
MITRE: Trusted Developer Utilities Proxy Execution: MSBuild (T1127.001)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

A suspicious process in the Microsoft .NET directory loaded the Microsoft Build Framework DLL. This may occur if an attacker masquerades a process like MSBuild (PowerLessShell).

## Goal

Gain code execution on the host and evade security controls.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
