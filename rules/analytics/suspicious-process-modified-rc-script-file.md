# Suspicious process modified RC script file

ID: analytics/suspicious-process-modified-rc-script-file
Severity: Low
Type: analytics_bioc
MITRE: Boot or Logon Initialization Scripts: RC Scripts (T1037.004)
Tactics: Persistence (TA0003), Privilege Escalation (TA0004)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Containers

A suspicious process modified an RC script file. These files allow system administrators to map and start custom services at startup for different run levels. This may be done to establish persistence.

## Goal

Adversaries may establish persistence by modifying RC scripts, which are executed during a Unix-like system's startup.

## Response

Check the modified RC script file and try to understand the impact of the file modification.

## Variation 1: Suspicious process modified RC script file in a Kubernetes pod

Name: Suspicious process modified RC script file in a Kubernetes pod
