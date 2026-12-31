# Rundll32.exe spawns conhost.exe
Sev: Medium
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution: Rundll32 (T1218.011)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rundll32-exe-spawns-conhost-exe

## Description

This unusual parent-child process relationship may indicate that an attacker has abused rundll32.exe to run a console-based application such as PowerShell.

## Attacker's goals

Evading detections by running code from a signed Microsoft executable.

## Investigative actions

[shared B0248]
