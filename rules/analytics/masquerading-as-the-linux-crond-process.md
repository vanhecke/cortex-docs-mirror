# Masquerading as the Linux crond process
Sev: Low
Tactic: Stealth (TA0005)
Tech: Masquerading: Masquerade Task or Service (T1036.004)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/masquerading-as-the-linux-crond-process

## Description

Copies a file and renames it as crond.

## Attacker's goals

Attackers may masquerade as the crond executable.

## Investigative actions

Verify that this isn't IT activity. Look for other hosts executing similar commands.

## Variations (fields that differ from the rule above)

### Masquerading as the Linux crond process from a Kubernetes pod
