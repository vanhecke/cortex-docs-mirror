# An executable was written and executed by a web server
Sev: Low
Tactic: Persistence (TA0003)
Tech: Server Software Component: Web Shell (T1505.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Webshell Analytics
ActP: 14 Days
TestP: 2 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-executable-was-written-and-executed-by-a-web-server

## Description

Web server process had written an executable file that was executed shortly after.

## Attacker's goals

Gaining the ability to execute commands on the host, as well as persistence.

## Investigative actions

Investigate the web server access logs for suspicious behavior. Check if the dropped file contains malicious content.
