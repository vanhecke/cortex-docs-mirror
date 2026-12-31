# Web server CGO executed an uncommon process
Sev: Informational
Tactic: Initial Access (TA0001); Persistence (TA0003)
Tech: External Remote Services (T1133); Server Software Component: Web Shell (T1505.003)
ReqData: XDR Agent
Tags: Webshell Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/web-server-cgo-executed-an-uncommon-process

## Description

An uncommon process was executed by a web server CGO, which might indicate a Webshell activity or a web server exploit.

## Attacker's goals

Gaining the ability to execute commands on the host, as well as persistence.

## Investigative actions

Investigate the web server access logs for suspicious behavior. Check if the executed process is malicious or executes a suspicious action.

## Variations (fields that differ from the rule above)

### Web server CGO executed a LOLBIN process with direct IP in the command line
Sev: High

**Description:**
A LOLBIN process with a direct IP in the command line was executed by a web server CGO, which might indicate a Webshell activity or a web server exploit.
