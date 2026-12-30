# Web server CGO executed an uncommon process

ID: analytics/web-server-cgo-executed-an-uncommon-process
Severity: Informational
Type: analytics_bioc
MITRE: External Remote Services (T1133), Server Software Component: Web Shell (T1505.003)
Tactics: Initial Access (TA0001), Persistence (TA0003)
Data sources: XDR Agent
Tags: Webshell Analytics

An uncommon process was executed by a web server CGO, which might indicate a Webshell activity or a web server exploit.

## Goal

Gaining the ability to execute commands on the host, as well as persistence.

## Response

Investigate the web server access logs for suspicious behavior. Check if the executed process is malicious or executes a suspicious action.

## Variation 1: Web server CGO executed a LOLBIN process with direct IP in the command line

Name: Web server CGO executed a LOLBIN process with direct IP in the command line
Severity: High
Description: A LOLBIN process with a direct IP in the command line was executed by a web server CGO, which might indicate a Webshell activity or a web server exploit.
