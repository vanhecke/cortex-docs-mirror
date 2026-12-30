# Unusual process accessed the PowerShell history file

ID: analytics/unusual-process-accessed-the-powershell-history-file
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: PowerShell (T1059.001)
Tactics: Execution (TA0002)
Data sources: XDR Agent

An abnormal process accessed the PowerShell console history file. This may be a sign of malicious PowerShell execution without directly invoking the powershell.exe binary.

## Goal

An attacker is attempting to run PowerShell without powershell.exe to evade detection.

## Response

Investigate the process and command line executed and whether it's benign or normal for this host.
