# Unusual DB process spawning a shell

ID: analytics/unusual-db-process-spawning-a-shell
Severity: Informational
Type: analytics_bioc
MITRE: Exploit Public-Facing Application (T1190), Exploitation of Remote Services (T1210)
Tactics: Initial Access (TA0001), Lateral Movement (TA0008)
Data sources: XDR Agent
Tags: Shell Analytics

A DB related process abnormally spawned a shell. This might indicate an exploitation attempt.

## Goal

Obtain access to either the database or its hosting machine for various purposes like privilege escalation, lateral movement, and data theft.

## Response

Review the commands/processes executed by the shell for malicious actions. Check if and what else the DB process has executed. Check for any additional alerts raised in the context of the DB process. Audit the query/access logs of the DB for suspicious actions (Such as SQL injection or similar).

## Variation 1: Unusual DB process spawning a shell with a possible reconnaissance command

Name: Unusual DB process spawning a shell with a possible reconnaissance command
Severity: Low

## Variation 2: Unusual DB process spawning a shell with a possible web download/access command

Name: Unusual DB process spawning a shell with a possible web download/access command
Severity: Low

## Variation 3: Unusual DB process spawning a shell with an unusual command line

Name: Unusual DB process spawning a shell with an unusual command line
Severity: Low
