# Suspicious systemd timer activity

ID: analytics/suspicious-systemd-timer-activity
Severity: Low
Type: analytics_bioc
MITRE: Scheduled Task/Job: Systemd Timers (T1053.006)
Tactics: Execution (TA0002), Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: XDR Agent

Suspicious systemd timer activity, which may indicate an attempt to establish persistence.

## Goal

An adversary may use systemd timers to execute malicious code at system startup or on a scheduled basis for persistence.

## Response

Check the systemd timer file change and try to understand the impact of the systemd timers change.
