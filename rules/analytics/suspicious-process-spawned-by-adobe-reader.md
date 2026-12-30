# Suspicious Process Spawned by Adobe Reader

ID: analytics/suspicious-process-spawned-by-adobe-reader
Severity: Low
Type: analytics_bioc
MITRE: Phishing: Spearphishing Attachment (T1566.001)
Tactics: Initial Access (TA0001)
Data sources: XDR Agent

Unusual process spawned by Adobe Reader with an uncommon command line.

## Goal

An attacker attempts to gain code execution via a phishing document.

## Response

Check the source of the document (received by mail or loaded locally). Investigate the child processes for malicious activity and network connections to an external host.
