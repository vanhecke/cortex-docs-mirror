# Rare unsigned process execution by scheduled task

ID: analytics/rare-unsigned-process-execution-by-scheduled-task
Severity: Low
Type: analytics_bioc
MITRE: Scheduled Task/Job (T1053)
Tactics: Persistence (TA0003)
Data sources: XDR Agent
Tags: Scheduled tasks Analytics

Rare and unsigned process was executed by a scheduled task.

## Goal

Attackers may attempt to gain persistence on the endpoint using scheduled tasks.

## Response

Review the process executed by the schedule task. Investigate the specific scheduled task execution chain.

## Variation 1: Uncommon unsigned process execution by scheduled task

Name: Uncommon unsigned process execution by scheduled task
Severity: Informational
Description: Uncommon and unsigned process was executed by a scheduled task.

## Variation 2: Process, with a rare untrusted signature, execution by scheduled task

Name: Process, with a rare untrusted signature, execution by scheduled task
Description: Process with a rare and untrusted signature was executed by a scheduled task.

## Variation 3: Rare unsigned process execution from a suspicious folder by scheduled task

Name: Rare unsigned process execution from a suspicious folder by scheduled task
Description: Rare and unsigned process was execution from a suspicious folder by a scheduled task.

## Variation 4: Rare unsigned process execution with high entropy by scheduled task

Name: Rare unsigned process execution with high entropy by scheduled task
Description: Rare and unsigned process was execution with high entropy by a scheduled task.

## Variation 5: Rare unsigned process execution with high integrity level by scheduled task

Name: Rare unsigned process execution with high integrity level by scheduled task
Description: Rare and unsigned process was execution with high integrity level by a scheduled task.

## Variation 6: Rare unsigned process execution by scheduled task on a sensitive server

Name: Rare unsigned process execution by scheduled task on a sensitive server
Severity: Medium
