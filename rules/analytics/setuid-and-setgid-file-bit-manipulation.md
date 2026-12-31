# Setuid and Setgid file bit manipulation
Sev: Low
Tactic: Privilege Escalation (TA0004)
Tech: Abuse Elevation Control Mechanism: Setuid and Setgid (T1548.001)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/setuid-and-setgid-file-bit-manipulation

## Description

The setuid or setgid bits were set on a file.

## Attacker's goals

Attackers may try to run the executable application as a different user.

## Investigative actions

Verify that this isn't IT activity. Look for other hosts executing similar commands.

## Variations (fields that differ from the rule above)

### Setuid and Setgid file bit manipulation in a Kubernetes pod
