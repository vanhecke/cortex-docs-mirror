# An executable was written and executed by a web server

ID: analytics/an-executable-was-written-and-executed-by-a-web-server
Severity: Low
Type: analytics
MITRE: Server Software Component: Web Shell (T1505.003)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Webshell Analytics

Web server process had written an executable file that was executed shortly after.

## Goal

Gaining the ability to execute commands on the host, as well as persistence.

## Response

Investigate the web server access logs for suspicious behavior. Check if the dropped file contains malicious content.
