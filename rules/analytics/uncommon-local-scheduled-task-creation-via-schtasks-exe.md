# Uncommon local scheduled task creation via schtasks.exe

ID: analytics/uncommon-local-scheduled-task-creation-via-schtasks-exe
Severity: Informational
Type: analytics_bioc
MITRE: Scheduled Task/Job (T1053)
Tactics: Persistence (TA0003)
Data sources: XDR Agent
Tags: Scheduled tasks Analytics

The schtasks.exe command enables creating, deleting, querying, changing, running, and ending scheduled tasks on a local or remote computer. Adversaries may attempt to use the command to gain persistence on this host using scheduled tasks.

## Goal

Attackers may attempt to use the command to gain persistence on the endpoint using scheduled tasks.

## Response

Review the process that creates the schedule task. Investigate the specific scheduled task execution chain.

## Variation 1: Uncommon local scheduled task creation via schtasks.exe by a remote actor

Name: Uncommon local scheduled task creation via schtasks.exe by a remote actor

## Variation 2: Uncommon scheduled task created by an unsigned and rare actor via schtasks.exe

Name: Uncommon scheduled task created by an unsigned and rare actor via schtasks.exe
Severity: Low

## Variation 3: Uncommon scheduled task created by an unsigned actor via schtasks.exe

Name: Uncommon scheduled task created by an unsigned actor via schtasks.exe
Severity: Low

## Variation 4: Uncommon scheduled task created by a signed actor from a rare vendor via schtasks.exe

Name: Uncommon scheduled task created by a signed actor from a rare vendor via schtasks.exe
Severity: Low
