# Abnormal communication with a rare combination of TLS and HTTP User Agent
Sev: Low
Tactic: Command and Control (TA0011); Exfiltration (TA0010)
Tech: Web Service (T1102); Exfiltration Over Web Service (T1567)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/abnormal-communication-with-a-rare-combination-of-tls-and-http-user-agent

## Description

Abnormal communication with a rare combination of TLS and HTTP User Agent to an external address.

## Attacker's goals

Data exfiltration, attack tool staging or command and control channel through a trusted service.

## Investigative actions

Examine the legitimacy of the application that produced this rare TLS fingerprint with the external server. Examine the parent process of this application. Check for anomalies at the time when the communication occurred. Verify if the outbound communication is being routed through a legitimate HTTP tunneling solution.

## Variations (fields that differ from the rule above)

### Abnormal communication with a rare combination of TLS and HTTP User Agent to an instant messaging server

**Description:**
Abnormal communication with a rare combination of TLS and HTTP User Agent to an instant messaging server.

### Abnormal communication with a rare combination of TLS and HTTP User Agent to a globally rare domain

**Description:**
Abnormal communication with a rare combination of TLS and HTTP User Agent to a globally rare domain.
