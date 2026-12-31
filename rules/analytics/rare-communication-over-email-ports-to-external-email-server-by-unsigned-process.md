# Rare communication over email ports to external email server by unsigned process
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Non-Application Layer Protocol (T1095)
ReqData: XDR Agent
Tags: EDR Windows C2 Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/rare-communication-over-email-ports-to-external-email-server-by-unsigned-process

## Description

These methods are used by malware and attackers to leak data and remain undetected.

## Attacker's goals

Attackers might use well-known email ports as a C&C channel to evade detection and firewall rules.

## Investigative actions

Check whether the initiator process is benign or normal for the host and/or user performing it. Check whether additional malicious commands were executed from the same process.
