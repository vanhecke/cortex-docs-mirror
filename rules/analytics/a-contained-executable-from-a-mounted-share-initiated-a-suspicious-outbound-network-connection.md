# A contained executable from a mounted share initiated a suspicious outbound network connection

ID: analytics/a-contained-executable-from-a-mounted-share-initiated-a-suspicious-outbound-network-connection
Severity: Medium
Type: analytics_bioc
MITRE: Escape to Host (T1611)
Tactics: Privilege Escalation (TA0004)
Data sources: XDR Agent

A contained executable from a mounted share initiated a suspicious outbound network connection. Running binaries from a mounted share is highly dangerous and not typical.

## Goal

Gain high privileged command execution on the host machine via one of its running containers.

## Response

Check if the requested IP address is known or malicious. Investigate the contained process and its process tree.

## Variation 1: A contained executable from a mounted share initiated a suspicious outbound network connection

Description: A cloud machine contained executable from a mounted share initiated a suspicious outbound network connection. Running binaries from a mounted share is highly dangerous and not typical.
