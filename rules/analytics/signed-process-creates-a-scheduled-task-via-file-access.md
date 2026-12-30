# Signed process creates a scheduled task via file access

ID: analytics/signed-process-creates-a-scheduled-task-via-file-access
Severity: Informational
Type: analytics_bioc
MITRE: Scheduled Task/Job (T1053)
Tactics: Execution (TA0002), Persistence (TA0003)
Data sources: XDR Agent
Tags: Scheduled tasks Analytics

A signed process created a scheduled task via file access. Attackers may create scheduled tasks for execution and to establish persistence.

## Goal

An attacker may gain persistence and execute malicious tools via scheduled tasks.

## Response

Check the created task file and look for the action triggered by the task.

## Variation 1: Signed process running from an untrusted directory creates a scheduled task via file access

Name: Signed process running from an untrusted directory creates a scheduled task via file access
Severity: Low
