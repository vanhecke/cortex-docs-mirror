# Suspicious .NET process loads an MSBuild DLL
Sev: Medium
Tactic: Stealth (TA0005)
Tech: Trusted Developer Utilities Proxy Execution: MSBuild (T1127.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-net-process-loads-an-msbuild-dll

## Description

A suspicious process in the Microsoft .NET directory loaded the Microsoft Build Framework DLL. This may occur if an attacker masquerades a process like MSBuild (PowerLessShell).

## Attacker's goals

Gain code execution on the host and evade security controls.

## Investigative actions

[shared B0248]
