# A contained executable from a mounted share initiated a suspicious outbound network connection
Sev: Medium
Tactic: Privilege Escalation (TA0004)
Tech: Escape to Host (T1611)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-contained-executable-from-a-mounted-share-initiated-a-suspicious-outbound-network-connection

## Description

A contained executable from a mounted share initiated a suspicious outbound network connection. Running binaries from a mounted share is highly dangerous and not typical.

## Attacker's goals

Gain high privileged command execution on the host machine via one of its running containers.

## Investigative actions

Check if the requested IP address is known or malicious. Investigate the contained process and its process tree.

## Variations (fields that differ from the rule above)

### A contained executable from a mounted share initiated a suspicious outbound network connection

**Description:**
A cloud machine contained executable from a mounted share initiated a suspicious outbound network connection. Running binaries from a mounted share is highly dangerous and not typical.
