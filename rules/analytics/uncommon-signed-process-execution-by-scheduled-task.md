# Uncommon signed process execution by scheduled task

ID: analytics/uncommon-signed-process-execution-by-scheduled-task
Severity: Informational
Type: analytics_bioc
MITRE: Scheduled Task/Job (T1053)
Tactics: Persistence (TA0003)
Data sources: XDR Agent
Tags: Scheduled tasks Analytics

An uncommon process was executed by a scheduled task.

## Goal

Attackers may attempt to gain persistence, privilege escalation or proxy execution on the endpoint using scheduled tasks.

## Response

Review the process executed by the schedule task. Investigate the specific scheduled task execution chain. Check if the vendor is known in the organization for creating scheduled tasks to execute his product.

## Variation 1: Uncommon Microsoft signed process execution by scheduled task

Name: Uncommon Microsoft signed process execution by scheduled task

## Variation 2: Uncommon signed process execution by scheduled task on a sensitive server

Name: Uncommon signed process execution by scheduled task on a sensitive server
Severity: Low

## Variation 3: Rare signed process execution by scheduled task

Name: Rare signed process execution by scheduled task
Severity: Low
Description: A rare process was executed by a scheduled task.
