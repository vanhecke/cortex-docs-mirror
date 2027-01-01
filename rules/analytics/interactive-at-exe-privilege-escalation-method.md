# Interactive at.exe privilege escalation method
Sev: Low
Tactic: Execution (TA0002); Privilege Escalation (TA0004)
Tech: Scheduled Task/Job (T1053); Scheduled Task/Job: At (T1053.002)
ReqData: XDR Agent
Tags: Scheduled tasks Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/interactive-at-exe-privilege-escalation-method

## Description

Detects an interactive AT scheduled task, which may be used as a form of privilege escalation.

## Attacker's goals

Attackers may attempt to use the command to gain persistence on the endpoint using recurring tasks.

## Investigative actions

[shared B0244]
