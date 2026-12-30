# Uncommon communication to an instant messaging server

ID: analytics/uncommon-communication-to-an-instant-messaging-server
Severity: Informational
Type: analytics_bioc
MITRE: Web Service (T1102)
Tactics: Command and Control (TA0011)
Data sources: XDR Agent

A rare communication between a process to a known instant messaging server.

## Goal

Data exfiltration or attack tool staging through a trusted service.

## Response

Examine the legitimacy of the application that made the communication with the provider's server. Examine the parent process of this application. Check for anomalies regarding the time frame where the communication occurred.

## Variation 1: Uncommon communication to an instant messaging server by a suspicious process

Name: Uncommon communication to an instant messaging server by a suspicious process
Severity: Low
Description: A rare communication by a suspicious process to a known instant messaging server.

## Variation 2: Uncommon communication to an instant messaging server by an uncommon scripting engine execution

Name: Uncommon communication to an instant messaging server by an uncommon scripting engine execution
Severity: Low
Description: A rare communication by an uncommon execution of a scripting engine to a known instant messaging server.
