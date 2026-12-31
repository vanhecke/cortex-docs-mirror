# Rare unsigned process execution by scheduled task
Sev: Low
Tactic: Persistence (TA0003)
Tech: Scheduled Task/Job (T1053)
ReqData: XDR Agent
Tags: Scheduled tasks Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-unsigned-process-execution-by-scheduled-task

## Description

Rare and unsigned process was executed by a scheduled task.

## Attacker's goals

Attackers may attempt to gain persistence on the endpoint using scheduled tasks.

## Investigative actions

Review the process executed by the schedule task. Investigate the specific scheduled task execution chain.

## Variations (fields that differ from the rule above)

### Uncommon unsigned process execution by scheduled task
Sev: Informational

**Description:**
Uncommon and unsigned process was executed by a scheduled task.

### Process, with a rare untrusted signature, execution by scheduled task

**Description:**
Process with a rare and untrusted signature was executed by a scheduled task.

### Rare unsigned process execution from a suspicious folder by scheduled task

**Description:**
Rare and unsigned process was execution from a suspicious folder by a scheduled task.

### Rare unsigned process execution with high entropy by scheduled task

**Description:**
Rare and unsigned process was execution with high entropy by a scheduled task.

### Rare unsigned process execution with high integrity level by scheduled task

**Description:**
Rare and unsigned process was execution with high integrity level by a scheduled task.

### Rare unsigned process execution by scheduled task on a sensitive server
Sev: Medium
