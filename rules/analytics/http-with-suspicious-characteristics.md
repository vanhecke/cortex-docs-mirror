# HTTP with suspicious characteristics
Sev: Low
Tactic: Command and Control (TA0011); Exfiltration (TA0010)
Tech: Web Service (T1102); Exfiltration Over Web Service (T1567)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent
ActP: 14 Days
TestP: 2 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/http-with-suspicious-characteristics

## Description

Uncommon HTTP communication was performed by the host that might indicate its attempt to hide malicious activities.

## Attacker's goals

Data exfiltration, attack tool staging or command and control channel through a trusted service.

## Investigative actions

Examine the legitimacy of the application that produced this uncommon connection. Examine the parent process of this application. Check for anomalies at the time when the communication occurred.

## Variations (fields that differ from the rule above)

### HTTP with suspicious characteristics which is repetitive

**Description:**
Repetitevne HTTP communication was performed by the host that might indicate its attempt to hide malicious activities.

### HTTP with suspicious characteristics to an IP address

**Description:**
Uncommon HTTP communication to IP address was performed by the host that might indicate its attempt to hide malicious activities.

### HTTP with suspicious characteristics that always fails
Sev: Informational

**Description:**
Unsuccessful HTTP communication to IP address was performed by the host that might indicate its attempt to hide malicious activities.
