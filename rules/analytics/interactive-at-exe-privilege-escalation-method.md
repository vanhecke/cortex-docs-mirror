# Interactive at.exe privilege escalation method

ID: analytics/interactive-at-exe-privilege-escalation-method
Severity: Low
Type: analytics_bioc
MITRE: Scheduled Task/Job (T1053), Scheduled Task/Job: At (T1053.002)
Tactics: Execution (TA0002), Privilege Escalation (TA0004)
Data sources: XDR Agent
Tags: Scheduled tasks Analytics

Detects an interactive AT scheduled task, which may be used as a form of privilege escalation.

## Goal

Attackers may attempt to use the command to gain persistence on the endpoint using recurring tasks.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
