# Suspicious SearchProtocolHost.exe parent process
Sev: Medium
Tactic: Execution (TA0002); Stealth (TA0005)
Tech: User Execution (T1204); System Binary Proxy Execution (T1218)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 6 Hours
src: analytics-alerts/alerts-by-name/suspicious-searchprotocolhost-exe-parent-process

## Description

SearchProtocolHost.exe has been launched from a process that is different from SearchIndexer.exe This may indicate malicious activity (such as malware later being injected to it, or it being used for phantom DLL hijacking).

## Attacker's goals

Gain code execution on the host and evade security controls.

## Investigative actions

[shared B0248]
