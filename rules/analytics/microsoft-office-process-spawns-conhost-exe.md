# Microsoft Office process spawns conhost.exe

ID: analytics/microsoft-office-process-spawns-conhost-exe
Severity: Low
Type: analytics_bioc
MITRE: User Execution: Malicious File (T1204.002), Phishing (T1566)
Tactics: Execution (TA0002), Initial Access (TA0001)
Data sources: XDR Agent

This unusual parent-child relationship may indicate that a Microsoft Office application executed a console-based application.

## Goal

An attacker attempts to gain code execution via an Office application or via an Office document.

## Response

Check the source of the file or email (received by mail or loaded locally). Investigate the child processes for malicious activity and network connections to an external host.
