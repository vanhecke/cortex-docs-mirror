# Unusual DB process spawning a shell
Sev: Informational
Tactic: Initial Access (TA0001); Lateral Movement (TA0008)
Tech: Exploit Public-Facing Application (T1190); Exploitation of Remote Services (T1210)
ReqData: XDR Agent
Tags: Shell Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-db-process-spawning-a-shell

## Description

A DB related process abnormally spawned a shell. This might indicate an exploitation attempt.

## Attacker's goals

Obtain access to either the database or its hosting machine for various purposes like privilege escalation, lateral movement, and data theft.

## Investigative actions

Review the commands/processes executed by the shell for malicious actions. Check if and what else the DB process has executed. Check for any additional alerts raised in the context of the DB process. Audit the query/access logs of the DB for suspicious actions (Such as SQL injection or similar).

## Variations (fields that differ from the rule above)

### Unusual DB process spawning a shell with a possible reconnaissance command
Sev: Low

### Unusual DB process spawning a shell with a possible web download/access command
Sev: Low

### Unusual DB process spawning a shell with an unusual command line
Sev: Low
