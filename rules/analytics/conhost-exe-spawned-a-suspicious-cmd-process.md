# Conhost.exe spawned a suspicious cmd process
Sev: Low
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution (T1218)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/conhost-exe-spawned-a-suspicious-cmd-process

## Description

Attackers may abuse the conhost process to execute malicious files and evade detection.

## Attacker's goals

Investigate the processes being spawned on the host for malicious activities.

## Investigative actions

An adversary may use the conhost process to evade detection.

## Variations (fields that differ from the rule above)

### Conhost.exe spawned a suspicious powershell encoded command
Sev: High

### Conhost.exe spawned a suspicious scripting process with long command line
Sev: Medium

### Conhost.exe spawned a suspicious child process
Sev: Medium
