# An uncommon lolbin execution by scheduled task

ID: analytics/an-uncommon-lolbin-execution-by-scheduled-task
Severity: Informational
Type: analytics_bioc
MITRE: Scheduled Task/Job (T1053)
Tactics: Persistence (TA0003)
Data sources: XDR Agent
Tags: Scheduled tasks Analytics

A lolbin was executed with uncommon commandline by a scheduled task.

## Goal

Attackers may attempt to gain persistence, privilege escalation or proxy execution on the endpoint using scheduled tasks.

## Response

Review the lolbin's command line executed by the schedule task. Investigate the specific scheduled task execution chain. Investigate how the scheduled task was created and the actor who created it.

## Variation 1: An uncommon lolbin execution by scheduled task on a sensitive server

Name: An uncommon lolbin execution by scheduled task on a sensitive server

## Variation 2: A rare and commonly-abused lolbin execution by scheduled task

Name: A rare and commonly-abused lolbin execution by scheduled task
Description: A commonly abused lolbin was executed with uncommon commandline by a scheduled task.
