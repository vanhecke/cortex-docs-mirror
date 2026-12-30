# Python HTTP server started

ID: analytics/python-http-server-started
Severity: Informational
Type: analytics_bioc
MITRE: Exfiltration Over Alternative Protocol: Exfiltration Over Unencrypted Non-C2 Protocol (T1048.003)
Tactics: Exfiltration (TA0010)
Data sources: XDR Agent

Python HTTP server started - possible exfiltration over HTTP.

## Goal

Attackers might use a Python server as a C&C or exfiltration channel.

## Response

Check whether the initiator process is benign or normal for the host and/or user performing it.
