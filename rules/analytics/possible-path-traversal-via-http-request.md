# Possible path traversal via HTTP request

ID: analytics/possible-path-traversal-via-http-request
Severity: Low
Type: analytics_bioc
MITRE: File and Directory Discovery (T1083)
Tactics: Discovery (TA0007)
Data sources: Palo Alto Networks Firewall EAL Logs, XDR Agent
Tags: Webshell Analytics

The endpoint received a suspicious URI via an HTTP request that resembles a path traversal attempt.

## Goal

Attackers may exploit server components or misconfigurations to access arbitrary sensitive files on the web server.

## Response

Inspect the legitimacy of the URI path. Ensure that the rare URI is not a legitimate result of routine development actions on the web server.

## Variation 1: Possible sensitive path traversal via HTTP request

Name: Possible sensitive path traversal via HTTP request
Severity: Medium

## Variation 2: Possible path traversal via HTTP request from a TOR exit node

Name: Possible path traversal via HTTP request from a TOR exit node
Severity: Medium

## Variation 3: Possible credential path traversal via HTTP request

Name: Possible credential path traversal via HTTP request
Severity: Medium
