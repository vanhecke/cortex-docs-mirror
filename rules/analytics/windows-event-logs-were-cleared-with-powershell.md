# Windows event logs were cleared with PowerShell
Sev: Informational
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools: Clear Windows Event Logs (T1685.005)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/windows-event-logs-were-cleared-with-powershell

## Description

Windows event logs were cleared or deleted with PowerShell.

## Attacker's goals

Attackers may clear events from Windows event logs to remove traces of their malicious activity.

## Investigative actions

Validate if the script that was executed is from a legitimate IT activity. Look for additional suspicious actions that were executed on the host.

## Variations (fields that differ from the rule above)

### Suspicious clear or delete security provider event logs with PowerShell
Sev: High

### Suspicious clear or delete default providers event logs with PowerShell
Sev: Medium

### Windows event logs were cleared with uncommon PowerShell command line
Sev: Low
