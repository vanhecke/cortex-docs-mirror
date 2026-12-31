# Microsoft Office process spawns conhost.exe
Sev: Low
Tactic: Execution (TA0002); Initial Access (TA0001)
Tech: User Execution: Malicious File (T1204.002); Phishing (T1566)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/microsoft-office-process-spawns-conhost-exe

## Description

This unusual parent-child relationship may indicate that a Microsoft Office application executed a console-based application.

## Attacker's goals

An attacker attempts to gain code execution via an Office application or via an Office document.

## Investigative actions

Check the source of the file or email (received by mail or loaded locally). Investigate the child processes for malicious activity and network connections to an external host.
