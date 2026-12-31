# Suspicious HTTP parameters detected
Sev: Medium
Tactic: Initial Access (TA0001); Persistence (TA0003)
Tech: External Remote Services (T1133); Server Software Component: Web Shell (T1505.003)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent
Tags: Webshell Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-http-parameters-detected

## Description

The endpoint received suspicious HTTP parameters via an HTTP request, which may indicate attempts to exploit server components or web shell activity.

## Attacker's goals

Attackers may exploit server components or misconfigurations to access arbitrary sensitive files on the web server.

## Investigative actions

Inspect the legitimacy of the URI path and the parameters values sent to the server. Ensure that the rare URI is not a legitimate result of routine development actions on the web server.
