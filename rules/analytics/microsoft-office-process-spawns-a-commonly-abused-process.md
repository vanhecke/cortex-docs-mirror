# Microsoft Office process spawns a commonly abused process

ID: analytics/microsoft-office-process-spawns-a-commonly-abused-process
Severity: Low
Type: analytics_bioc
MITRE: User Execution (T1204), Phishing: Spearphishing Attachment (T1566.001)
Tactics: Execution (TA0002), Initial Access (TA0001)
Data sources: XDR Agent

Microsoft Office process spawns a commonly abused process with an uncommon command.

## Goal

An attacker attempts to gain code execution via a phishing document.

## Response

Check the source of the document (received by mail or loaded locally). Investigate the child processes for malicious activity and network connections to an external host.
