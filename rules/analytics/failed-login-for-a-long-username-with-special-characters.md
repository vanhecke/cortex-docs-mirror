# Failed Login For a Long Username With Special Characters
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Exploit Public-Facing Application (T1190)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/failed-login-for-a-long-username-with-special-characters

## Description

A long username containing special characters failed to log in to the domain.

## Attacker's goals

An attacker is trying to get code execution on internet-facing assets through command injection.

## Investigative actions

Check the host and/or user triggering these failed attempts: Is the host running internet-facing services? Are we looking at sanction vulnerability scanning?
