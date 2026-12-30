# Executable or Script file written by a web server process

ID: analytics/executable-or-script-file-written-by-a-web-server-process
Severity: Low
Type: analytics_bioc
MITRE: External Remote Services (T1133), Server Software Component: Web Shell (T1505.003)
Tactics: Initial Access (TA0001), Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Webshell Analytics

An uncommon executable or script file was created, written, or renamed by a web server process.

## Goal

Gain the ability to execute commands on the host and establish persistence.

## Response

Review web server access logs for suspicious requests or uploads. Inspect the dropped file to determine whether it contains malicious content.

## Variation 1: A driver was written by a web server process

Name: A driver was written by a web server process
Description: An uncommon driver file was created, written, or renamed by a web server process.

## Variation 2: Executable or Script file written by a web server process in an internet facing server

Name: Executable or Script file written by a web server process in an internet facing server

## Variation 3: Executable or Script file written by a web server process with connections from various sources and high web traffic

Name: Executable or Script file written by a web server process with connections from various sources and high web traffic

## Variation 4: Executable or Script file written by a web server process by an AI agent

Name: Executable or Script file written by a web server process by an AI agent
