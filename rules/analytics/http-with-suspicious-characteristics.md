# HTTP with suspicious characteristics

ID: analytics/http-with-suspicious-characteristics
Severity: Low
Type: analytics
MITRE: Web Service (T1102), Exfiltration Over Web Service (T1567)
Tactics: Command and Control (TA0011), Exfiltration (TA0010)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent

Uncommon HTTP communication was performed by the host that might indicate its attempt to hide malicious activities.

## Goal

Data exfiltration, attack tool staging or command and control channel through a trusted service.

## Response

Examine the legitimacy of the application that produced this uncommon connection. Examine the parent process of this application. Check for anomalies at the time when the communication occurred.

## Variation 1: HTTP with suspicious characteristics which is repetitive

Name: HTTP with suspicious characteristics which is repetitive
Description: Repetitevne HTTP communication was performed by the host that might indicate its attempt to hide malicious activities.

## Variation 2: HTTP with suspicious characteristics to an IP address

Name: HTTP with suspicious characteristics to an IP address
Description: Uncommon HTTP communication to IP address was performed by the host that might indicate its attempt to hide malicious activities.

## Variation 3: HTTP with suspicious characteristics that always fails

Name: HTTP with suspicious characteristics that always fails
Severity: Informational
Description: Unsuccessful HTTP communication to IP address was performed by the host that might indicate its attempt to hide malicious activities.
