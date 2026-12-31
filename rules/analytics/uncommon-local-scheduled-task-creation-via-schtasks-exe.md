# Uncommon local scheduled task creation via schtasks.exe
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Scheduled Task/Job (T1053)
ReqData: XDR Agent
Tags: Scheduled tasks Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-local-scheduled-task-creation-via-schtasks-exe

## Description

The schtasks.exe command enables creating, deleting, querying, changing, running, and ending scheduled tasks on a local or remote computer. Adversaries may attempt to use the command to gain persistence on this host using scheduled tasks.

## Attacker's goals

Attackers may attempt to use the command to gain persistence on the endpoint using scheduled tasks.

## Investigative actions

Review the process that creates the schedule task. Investigate the specific scheduled task execution chain.

## Variations (fields that differ from the rule above)

### Uncommon local scheduled task creation via schtasks.exe by a remote actor

### Uncommon scheduled task created by an unsigned and rare actor via schtasks.exe
Sev: Low

### Uncommon scheduled task created by an unsigned actor via schtasks.exe
Sev: Low

### Uncommon scheduled task created by a signed actor from a rare vendor via schtasks.exe
Sev: Low
