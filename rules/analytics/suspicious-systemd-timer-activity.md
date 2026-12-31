# Suspicious systemd timer activity
Sev: Low
Tactic: Execution (TA0002); Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Scheduled Task/Job: Systemd Timers (T1053.006)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-systemd-timer-activity

## Description

Suspicious systemd timer activity, which may indicate an attempt to establish persistence.

## Attacker's goals

An adversary may use systemd timers to execute malicious code at system startup or on a scheduled basis for persistence.

## Investigative actions

Check the systemd timer file change and try to understand the impact of the systemd timers change.
