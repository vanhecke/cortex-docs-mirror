# Python HTTP server started
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Exfiltration Over Alternative Protocol: Exfiltration Over Unencrypted Non-C2 Protocol (T1048.003)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/python-http-server-started

## Description

Python HTTP server started - possible exfiltration over HTTP.

## Attacker's goals

Attackers might use a Python server as a C&C or exfiltration channel.

## Investigative actions

Check whether the initiator process is benign or normal for the host and/or user performing it.
