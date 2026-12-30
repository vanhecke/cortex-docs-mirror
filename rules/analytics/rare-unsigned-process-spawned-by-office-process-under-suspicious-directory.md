# Rare Unsigned Process Spawned by Office Process Under Suspicious Directory

ID: analytics/rare-unsigned-process-spawned-by-office-process-under-suspicious-directory
Severity: Low
Type: analytics_bioc
MITRE: User Execution (T1204)
Tactics: Execution (TA0002)
Data sources: XDR Agent

Microsoft Office executed an unsigned process in a suspicious directory. This behavior is common with malicious macros.

## Goal

Attackers execute commands after infiltrating by using phishing or exploiting a vulnerability in an office.

## Response

Investigate the executed process. Investigate the document/email that initiated it.
