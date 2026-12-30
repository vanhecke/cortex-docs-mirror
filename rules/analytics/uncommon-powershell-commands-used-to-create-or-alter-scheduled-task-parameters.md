# Uncommon PowerShell commands used to create or alter scheduled task parameters

ID: analytics/uncommon-powershell-commands-used-to-create-or-alter-scheduled-task-parameters
Severity: Low
Type: analytics_bioc
MITRE: Scheduled Task/Job: Scheduled Task (T1053.005)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

Attackers may create or alter scheduled task parameters to gain higher privileges or persistence on the system.

## Goal

Create a new scheduled task or alter an existing one to gain persistence in the system or to gain higher privileges.

## Response

Examine the PowerShell command to identify suspicious scheduled task creation or modification. Inspect the system for suspicious activity that is triggered by a scheduled task.
