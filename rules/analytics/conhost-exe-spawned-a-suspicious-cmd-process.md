# Conhost.exe spawned a suspicious cmd process

ID: analytics/conhost-exe-spawned-a-suspicious-cmd-process
Severity: Low
Type: analytics_bioc
MITRE: System Binary Proxy Execution (T1218)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: LOLBIN Execution Analytics

Attackers may abuse the conhost process to execute malicious files and evade detection.

## Goal

Investigate the processes being spawned on the host for malicious activities.

## Response

An adversary may use the conhost process to evade detection.

## Variation 1: Conhost.exe spawned a suspicious powershell encoded command

Name: Conhost.exe spawned a suspicious powershell encoded command
Severity: High

## Variation 2: Conhost.exe spawned a suspicious scripting process with long command line

Name: Conhost.exe spawned a suspicious scripting process with long command line
Severity: Medium

## Variation 3: Conhost.exe spawned a suspicious child process

Name: Conhost.exe spawned a suspicious child process
Severity: Medium
