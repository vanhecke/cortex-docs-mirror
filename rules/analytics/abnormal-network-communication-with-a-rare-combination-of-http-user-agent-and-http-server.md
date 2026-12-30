# Abnormal network communication with a rare combination of HTTP User Agent and HTTP Server

ID: analytics/abnormal-network-communication-with-a-rare-combination-of-http-user-agent-and-http-server
Severity: Informational
Type: analytics_bioc
MITRE: Web Service (T1102), Exfiltration Over Web Service (T1567)
Tactics: Command and Control (TA0011), Exfiltration (TA0010)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent

Abnormal network communication with a rare combination of HTTP User Agent and HTTP Server to an external address.

## Goal

Data exfiltration, attack tool staging or command and control channel through a trusted service.

## Response

Examine the legitimacy of the application that produced this rare combination of HTTP User Agent with the external HTTP Server. Examine the parent process of this application. Check for anomalies at the time when the communication occurred.

## Variation 1: Abnormal network communication with a rare combination of HTTP User Agent and HTTP Server where both the User Agent and the HTTP Server are rare

Name: Abnormal network communication with a rare combination of HTTP User Agent and HTTP Server where both the User Agent and the HTTP Server are rare
Severity: Low
