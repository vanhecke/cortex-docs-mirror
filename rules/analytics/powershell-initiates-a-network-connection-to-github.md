# PowerShell Initiates a Network Connection to GitHub

ID: analytics/powershell-initiates-a-network-connection-to-github
Severity: Low
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: PowerShell (T1059.001)
Tactics: Execution (TA0002)
Data sources: Palo Alto Networks Url Logs

PowerShell initiates a Network Connection to GitHub with an uncommon command line. This may have legitimate uses, but this technique is frequently used by attackers to serve malicious payloads.

## Goal

Download a second stage payload for execution.

## Response

Check if the initiator process is malicious. Check for additional file/network operations by the same PowerShell instance.
