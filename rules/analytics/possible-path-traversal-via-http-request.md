# Possible path traversal via HTTP request
Sev: Low
Tactic: Discovery (TA0007)
Tech: File and Directory Discovery (T1083)
ReqData: Palo Alto Networks Firewall EAL Logs; XDR Agent
Tags: Webshell Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/possible-path-traversal-via-http-request

## Description

The endpoint received a suspicious URI via an HTTP request that resembles a path traversal attempt.

## Attacker's goals

Attackers may exploit server components or misconfigurations to access arbitrary sensitive files on the web server.

## Investigative actions

Inspect the legitimacy of the URI path. Ensure that the rare URI is not a legitimate result of routine development actions on the web server.

## Variations (fields that differ from the rule above)

### Possible sensitive path traversal via HTTP request
Sev: Medium

### Possible path traversal via HTTP request from a TOR exit node
Sev: Medium

### Possible credential path traversal via HTTP request
Sev: Medium
