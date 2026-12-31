# Sudoedit Brute force attempt
Sev: Medium
Tactic: Privilege Escalation (TA0004)
Tech: Exploitation for Privilege Escalation (T1068)
ReqData: XDR Agent
ActP: 14 Days
TestP: 1 Hour
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/sudoedit-brute-force-attempt

## Description

An unusual amount of sudoedit commands executed in a short period of time. This may indicate an attempt to exploit CVE-2021-3156.

## Attacker's goals

The attacker may gain higher privileges via exploitation of sudoedit.

## Investigative actions

Verify that the current version of sudo in not vulnerable to CVE-2021-3156.
