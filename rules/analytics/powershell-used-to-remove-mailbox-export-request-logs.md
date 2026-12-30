# PowerShell used to remove mailbox export request logs

ID: analytics/powershell-used-to-remove-mailbox-export-request-logs
Severity: High
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: PowerShell (T1059.001)
Tactics: Execution (TA0002)
Data sources: Windows Event Collector, XDR Agent with eXtended Threat Hunting (XTH)

An attacker may use PowerShell to remove evidence of an export request for a mailbox as part of the clean-up stage.

## Goal

Remove evidence for mailbox export commands.

## Response

Examine the PowerShell command to identify which mailbox has been compromised. Investigate the host that executes the command for potential further exploitation.
