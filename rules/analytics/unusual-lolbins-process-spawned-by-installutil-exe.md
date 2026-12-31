# Unusual Lolbins Process Spawned by InstallUtil.exe
Sev: Low
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution: InstallUtil (T1218.004)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unusual-lolbins-process-spawned-by-installutil-exe

## Description

An unusual process was spawned by InstallUtil.exe, possibly indicating malicious local or remote code execution.

## Attacker's goals

Gain code execution on the host.

## Investigative actions

[shared B0248]
