# Unusual process accessed the PowerShell history file
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: PowerShell (T1059.001)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-process-accessed-the-powershell-history-file

## Description

An abnormal process accessed the PowerShell console history file. This may be a sign of malicious PowerShell execution without directly invoking the powershell.exe binary.

## Attacker's goals

An attacker is attempting to run PowerShell without powershell.exe to evade detection.

## Investigative actions

Investigate the process and command line executed and whether it's benign or normal for this host.
