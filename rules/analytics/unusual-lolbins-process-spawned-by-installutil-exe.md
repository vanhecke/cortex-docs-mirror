# Unusual Lolbins Process Spawned by InstallUtil.exe

ID: analytics/unusual-lolbins-process-spawned-by-installutil-exe
Severity: Low
Type: analytics_bioc
MITRE: System Binary Proxy Execution: InstallUtil (T1218.004)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: LOLBIN Execution Analytics

An unusual process was spawned by InstallUtil.exe, possibly indicating malicious local or remote code execution.

## Goal

Gain code execution on the host.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
