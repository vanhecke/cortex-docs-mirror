# Unsigned process creates a scheduled task via file access

ID: analytics/unsigned-process-creates-a-scheduled-task-via-file-access
Severity: Low
Type: analytics_bioc
MITRE: Scheduled Task/Job (T1053)
Tactics: Execution (TA0002), Persistence (TA0003)
Data sources: XDR Agent
Tags: Scheduled tasks Analytics

A scheduled task was created via file access from an unsigned process. This is uncommon and may indicate malicious activity.

## Goal

Attackers may attempt to gain persistence on the endpoint using scheduled tasks.

## Response

Review the process executed by the schedule task. Investigate the specific scheduled task execution chain.

## Variation 1: Unsigned process creates a scheduled task via file access on a sensitive server

Name: Unsigned process creates a scheduled task via file access on a sensitive server
Severity: Medium
