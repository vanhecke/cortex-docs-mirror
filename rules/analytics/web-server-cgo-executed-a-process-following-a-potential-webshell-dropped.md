# Web server CGO executed a process following a potential Webshell dropped
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Server Software Component: Web Shell (T1505.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Webshell Analytics
ActP: 14 Days
TestP: 4 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/web-server-cgo-executed-a-process-following-a-potential-webshell-dropped

## Description

A process was executed by a web server CGO following a potential drop of a webshell file.

## Attacker's goals

Gaining the ability to execute commands on the host, as well as persistence.

## Investigative actions

Investigate the web server access logs for suspicious behavior. Check if the dropped file contains malicious content.
