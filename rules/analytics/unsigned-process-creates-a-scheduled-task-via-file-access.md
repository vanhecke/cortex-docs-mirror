# Unsigned process creates a scheduled task via file access
Sev: Low
Tactic: Execution (TA0002); Persistence (TA0003)
Tech: Scheduled Task/Job (T1053)
ReqData: XDR Agent
Tags: Scheduled tasks Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unsigned-process-creates-a-scheduled-task-via-file-access

## Description

A scheduled task was created via file access from an unsigned process. This is uncommon and may indicate malicious activity.

## Attacker's goals

Attackers may attempt to gain persistence on the endpoint using scheduled tasks.

## Investigative actions

Review the process executed by the schedule task. Investigate the specific scheduled task execution chain.

## Variations (fields that differ from the rule above)

### Unsigned process creates a scheduled task via file access on a sensitive server
Sev: Medium
