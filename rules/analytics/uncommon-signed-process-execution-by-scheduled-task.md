# Uncommon signed process execution by scheduled task
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Scheduled Task/Job (T1053)
ReqData: XDR Agent
Tags: Scheduled tasks Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-signed-process-execution-by-scheduled-task

## Description

An uncommon process was executed by a scheduled task.

## Attacker's goals

Attackers may attempt to gain persistence, privilege escalation or proxy execution on the endpoint using scheduled tasks.

## Investigative actions

Review the process executed by the schedule task. Investigate the specific scheduled task execution chain. Check if the vendor is known in the organization for creating scheduled tasks to execute his product.

## Variations (fields that differ from the rule above)

### Uncommon Microsoft signed process execution by scheduled task

### Uncommon signed process execution by scheduled task on a sensitive server
Sev: Low

### Rare signed process execution by scheduled task
Sev: Low

**Description:**
A rare process was executed by a scheduled task.
