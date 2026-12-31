# Executable or Script file written by a web server process
Sev: Low
Tactic: Initial Access (TA0001); Persistence (TA0003)
Tech: External Remote Services (T1133); Server Software Component: Web Shell (T1505.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Webshell Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/executable-or-script-file-written-by-a-web-server-process

## Description

An uncommon executable or script file was created, written, or renamed by a web server process.

## Attacker's goals

Gain the ability to execute commands on the host and establish persistence.

## Investigative actions

Review web server access logs for suspicious requests or uploads. Inspect the dropped file to determine whether it contains malicious content.

## Variations (fields that differ from the rule above)

### A driver was written by a web server process

**Description:**
An uncommon driver file was created, written, or renamed by a web server process.

### Executable or Script file written by a web server process in an internet facing server

### Executable or Script file written by a web server process with connections from various sources and high web traffic

### Executable or Script file written by a web server process by an AI agent
