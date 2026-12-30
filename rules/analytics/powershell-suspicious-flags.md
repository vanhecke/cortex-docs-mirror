# PowerShell suspicious flags

ID: analytics/powershell-suspicious-flags
Severity: Medium
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: PowerShell (T1059.001)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: LOLBIN Execution Analytics

Abbreviated flags in PowerShell indicate malicious intent.

## Goal

Run code to perform actions or download other malicious programs.

## Response

Check if the initiator process is malicious. Check for other operations by the PowerShell instance.

## Variation 1: PowerShell suspicious flags by an AI agent

Name: PowerShell suspicious flags by an AI agent
