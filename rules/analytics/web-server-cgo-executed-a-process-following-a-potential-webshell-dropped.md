# Web server CGO executed a process following a potential Webshell dropped

ID: analytics/web-server-cgo-executed-a-process-following-a-potential-webshell-dropped
Severity: Informational
Type: analytics
MITRE: Server Software Component: Web Shell (T1505.003)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Webshell Analytics

A process was executed by a web server CGO following a potential drop of a webshell file.

## Goal

Gaining the ability to execute commands on the host, as well as persistence.

## Response

Investigate the web server access logs for suspicious behavior. Check if the dropped file contains malicious content.
