# Suspicious process modified RC script file
Sev: Low
Tactic: Persistence (TA0003); Privilege Escalation (TA0004)
Tech: Boot or Logon Initialization Scripts: RC Scripts (T1037.004)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-process-modified-rc-script-file

## Description

A suspicious process modified an RC script file. These files allow system administrators to map and start custom services at startup for different run levels. This may be done to establish persistence.

## Attacker's goals

Adversaries may establish persistence by modifying RC scripts, which are executed during a Unix-like system's startup.

## Investigative actions

Check the modified RC script file and try to understand the impact of the file modification.

## Variations (fields that differ from the rule above)

### Suspicious process modified RC script file in a Kubernetes pod
