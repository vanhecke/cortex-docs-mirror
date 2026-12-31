# PowerShell used to remove mailbox export request logs
Sev: High
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: PowerShell (T1059.001)
ReqData: Windows Event Collector; XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/powershell-used-to-remove-mailbox-export-request-logs

## Description

An attacker may use PowerShell to remove evidence of an export request for a mailbox as part of the clean-up stage.

## Attacker's goals

Remove evidence for mailbox export commands.

## Investigative actions

Examine the PowerShell command to identify which mailbox has been compromised. Investigate the host that executes the command for potential further exploitation.
