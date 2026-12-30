# Microsoft Office Process Spawning a Suspicious One-Liner

ID: analytics/microsoft-office-process-spawning-a-suspicious-one-liner
Severity: Low
Type: analytics_bioc
MITRE: User Execution (T1204), Phishing: Spearphishing Attachment (T1566.001)
Tactics: Execution (TA0002), Initial Access (TA0001)
Data sources: XDR Agent

A Microsoft Office process spawned a commonly abused process with a full command (not a script), this is a typically malicious behavior.

## Goal

An attacker is trying to gain code execution on the host.

## Response

Check whether the command line executed is benign or normal for the host and/or user performing it. For example, employees working in finance may have legitimate use cases for complex Excel commands.
