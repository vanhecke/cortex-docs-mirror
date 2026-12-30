# Suspicious HTTP parameters detected

ID: analytics/suspicious-http-parameters-detected
Severity: Medium
Type: analytics_bioc
MITRE: External Remote Services (T1133), Server Software Component: Web Shell (T1505.003)
Tactics: Initial Access (TA0001), Persistence (TA0003)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent
Tags: Webshell Analytics

The endpoint received suspicious HTTP parameters via an HTTP request, which may indicate attempts to exploit server components or web shell activity.

## Goal

Attackers may exploit server components or misconfigurations to access arbitrary sensitive files on the web server.

## Response

Inspect the legitimacy of the URI path and the parameters values sent to the server. Ensure that the rare URI is not a legitimate result of routine development actions on the web server.
