# Abnormal communication with a rare combination of TLS and HTTP User Agent

ID: analytics/abnormal-communication-with-a-rare-combination-of-tls-and-http-user-agent
Severity: Low
Type: analytics_bioc
MITRE: Web Service (T1102), Exfiltration Over Web Service (T1567)
Tactics: Command and Control (TA0011), Exfiltration (TA0010)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent

Abnormal communication with a rare combination of TLS and HTTP User Agent to an external address.

## Goal

Data exfiltration, attack tool staging or command and control channel through a trusted service.

## Response

Examine the legitimacy of the application that produced this rare TLS fingerprint with the external server. Examine the parent process of this application. Check for anomalies at the time when the communication occurred. Verify if the outbound communication is being routed through a legitimate HTTP tunneling solution.

## Variation 1: Abnormal communication with a rare combination of TLS and HTTP User Agent to an instant messaging server

Name: Abnormal communication with a rare combination of TLS and HTTP User Agent to an instant messaging server
Description: Abnormal communication with a rare combination of TLS and HTTP User Agent to an instant messaging server.

## Variation 2: Abnormal communication with a rare combination of TLS and HTTP User Agent to a globally rare domain

Name: Abnormal communication with a rare combination of TLS and HTTP User Agent to a globally rare domain
Description: Abnormal communication with a rare combination of TLS and HTTP User Agent to a globally rare domain.
