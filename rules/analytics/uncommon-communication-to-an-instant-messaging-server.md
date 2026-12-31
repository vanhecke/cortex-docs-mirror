# Uncommon communication to an instant messaging server
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Web Service (T1102)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/uncommon-communication-to-an-instant-messaging-server

## Description

A rare communication between a process to a known instant messaging server.

## Attacker's goals

Data exfiltration or attack tool staging through a trusted service.

## Investigative actions

Examine the legitimacy of the application that made the communication with the provider's server. Examine the parent process of this application. Check for anomalies regarding the time frame where the communication occurred.

## Variations (fields that differ from the rule above)

### Uncommon communication to an instant messaging server by a suspicious process
Sev: Low

**Description:**
A rare communication by a suspicious process to a known instant messaging server.

### Uncommon communication to an instant messaging server by an uncommon scripting engine execution
Sev: Low

**Description:**
A rare communication by an uncommon execution of a scripting engine to a known instant messaging server.
