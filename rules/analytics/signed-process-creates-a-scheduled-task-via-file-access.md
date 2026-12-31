# Signed process creates a scheduled task via file access
Sev: Informational
Tactic: Execution (TA0002); Persistence (TA0003)
Tech: Scheduled Task/Job (T1053)
ReqData: XDR Agent
Tags: Scheduled tasks Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/signed-process-creates-a-scheduled-task-via-file-access

## Description

A signed process created a scheduled task via file access. Attackers may create scheduled tasks for execution and to establish persistence.

## Attacker's goals

An attacker may gain persistence and execute malicious tools via scheduled tasks.

## Investigative actions

Check the created task file and look for the action triggered by the task.

## Variations (fields that differ from the rule above)

### Signed process running from an untrusted directory creates a scheduled task via file access
Sev: Low
