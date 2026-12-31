# An uncommon lolbin execution by scheduled task
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Scheduled Task/Job (T1053)
ReqData: XDR Agent
Tags: Scheduled tasks Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-uncommon-lolbin-execution-by-scheduled-task

## Description

A lolbin was executed with uncommon commandline by a scheduled task.

## Attacker's goals

Attackers may attempt to gain persistence, privilege escalation or proxy execution on the endpoint using scheduled tasks.

## Investigative actions

Review the lolbin's command line executed by the schedule task. Investigate the specific scheduled task execution chain. Investigate how the scheduled task was created and the actor who created it.

## Variations (fields that differ from the rule above)

### An uncommon lolbin execution by scheduled task on a sensitive server

### A rare and commonly-abused lolbin execution by scheduled task

**Description:**
A commonly abused lolbin was executed with uncommon commandline by a scheduled task.
