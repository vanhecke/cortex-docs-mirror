# Wscript/Cscript loads .NET DLLs
Sev: Low
Tactic: Stealth (TA0005)
Tech: Process Injection (T1055)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/wscript-cscript-loads-net-dlls

## Description

An unusual script loads .NET DLLs, possibly indicating JScriptToDotnet execution.

## Attacker's goals

Gain code execution on the host.

## Investigative actions

[shared B0248]
