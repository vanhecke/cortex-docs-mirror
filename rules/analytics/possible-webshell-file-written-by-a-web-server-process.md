# Possible webshell file written by a web server process
Sev: Low
Tactic: Initial Access (TA0001); Persistence (TA0003)
Tech: External Remote Services (T1133); Server Software Component: Web Shell (T1505.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Webshell Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-webshell-file-written-by-a-web-server-process

## Description

An uncommon file with a web file extension was created, written or renamed by a web server process.

## Attacker's goals

Gaining the ability to execute commands on the host, as well as persistence.

## Investigative actions

Investigate the web server access logs for suspicious behavior. Check if the dropped file contains malicious content.

## Variations (fields that differ from the rule above)

### Possible webshell file written by a node web server process
Sev: Informational

### Possible webshell file written by a web server process in an internet facing server

### Possible webshell file written by a web server process with connections from various sources and high web traffic

### Possible webshell file written by a web server process by an AI agent
