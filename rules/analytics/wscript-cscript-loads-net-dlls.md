# Wscript/Cscript loads .NET DLLs

ID: analytics/wscript-cscript-loads-net-dlls
Severity: Low
Type: analytics_bioc
MITRE: Process Injection (T1055)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: LOLBIN Execution Analytics

An unusual script loads .NET DLLs, possibly indicating JScriptToDotnet execution.

## Goal

Gain code execution on the host.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
