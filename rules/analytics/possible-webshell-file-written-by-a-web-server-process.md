# Possible webshell file written by a web server process

ID: analytics/possible-webshell-file-written-by-a-web-server-process
Severity: Low
Type: analytics_bioc
MITRE: External Remote Services (T1133), Server Software Component: Web Shell (T1505.003)
Tactics: Initial Access (TA0001), Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Webshell Analytics

An uncommon file with a web file extension was created, written or renamed by a web server process.

## Goal

Gaining the ability to execute commands on the host, as well as persistence.

## Response

Investigate the web server access logs for suspicious behavior. Check if the dropped file contains malicious content.

## Variation 1: Possible webshell file written by a node web server process

Name: Possible webshell file written by a node web server process
Severity: Informational

## Variation 2: Possible webshell file written by a web server process in an internet facing server

Name: Possible webshell file written by a web server process in an internet facing server

## Variation 3: Possible webshell file written by a web server process with connections from various sources and high web traffic

Name: Possible webshell file written by a web server process with connections from various sources and high web traffic

## Variation 4: Possible webshell file written by a web server process by an AI agent

Name: Possible webshell file written by a web server process by an AI agent
