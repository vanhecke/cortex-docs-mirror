# Rare communication over email ports to external email server by unsigned process

ID: analytics/rare-communication-over-email-ports-to-external-email-server-by-unsigned-process
Severity: Low
Type: analytics_bioc
MITRE: Non-Application Layer Protocol (T1095)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent
Tags: EDR Windows C2 Analytics

These methods are used by malware and attackers to leak data and remain undetected.

## Goal

Attackers might use well-known email ports as a C&C channel to evade detection and firewall rules.

## Response

Check whether the initiator process is benign or normal for the host and/or user performing it. Check whether additional malicious commands were executed from the same process.
