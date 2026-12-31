# Microsoft Office process spawns a commonly abused process
Sev: Low
Tactic: Execution (TA0002); Initial Access (TA0001)
Tech: User Execution (T1204); Phishing: Spearphishing Attachment (T1566.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/microsoft-office-process-spawns-a-commonly-abused-process

## Description

Microsoft Office process spawns a commonly abused process with an uncommon command.

## Attacker's goals

An attacker attempts to gain code execution via a phishing document.

## Investigative actions

Check the source of the document (received by mail or loaded locally). Investigate the child processes for malicious activity and network connections to an external host.
