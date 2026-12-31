# Uncommon PowerShell commands used to create or alter scheduled task parameters
Sev: Low
Tactic: Persistence (TA0003)
Tech: Scheduled Task/Job: Scheduled Task (T1053.005)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-powershell-commands-used-to-create-or-alter-scheduled-task-parameters

## Description

Attackers may create or alter scheduled task parameters to gain higher privileges or persistence on the system.

## Attacker's goals

Create a new scheduled task or alter an existing one to gain persistence in the system or to gain higher privileges.

## Investigative actions

Examine the PowerShell command to identify suspicious scheduled task creation or modification. Inspect the system for suspicious activity that is triggered by a scheduled task.
