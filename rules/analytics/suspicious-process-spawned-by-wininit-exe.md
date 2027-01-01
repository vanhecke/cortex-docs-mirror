# Suspicious Process Spawned by wininit.exe
Sev: Medium
Tactic: Stealth (TA0005)
Tech: Masquerading (T1036)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-process-spawned-by-wininit-exe

## Description

An unusual process was spawned by wininit.exe, possibly indicating malicious local or remote code execution.

## Attacker's goals

Gain code execution on the host.

## Investigative actions

[shared B0244]
