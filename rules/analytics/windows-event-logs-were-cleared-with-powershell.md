# Windows event logs were cleared with PowerShell

ID: analytics/windows-event-logs-were-cleared-with-powershell
Severity: Informational
Type: analytics_bioc
MITRE: Disable or Modify Tools: Clear Windows Event Logs (T1685.005)
Tactics: Defense Impairment (TA0112)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Windows event logs were cleared or deleted with PowerShell.

## Goal

Attackers may clear events from Windows event logs to remove traces of their malicious activity.

## Response

Validate if the script that was executed is from a legitimate IT activity. Look for additional suspicious actions that were executed on the host.

## Variation 1: Suspicious clear or delete security provider event logs with PowerShell

Name: Suspicious clear or delete security provider event logs with PowerShell
Severity: High

## Variation 2: Suspicious clear or delete default providers event logs with PowerShell

Name: Suspicious clear or delete default providers event logs with PowerShell
Severity: Medium

## Variation 3: Windows event logs were cleared with uncommon PowerShell command line

Name: Windows event logs were cleared with uncommon PowerShell command line
Severity: Low
