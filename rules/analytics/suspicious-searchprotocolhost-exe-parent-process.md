# Suspicious SearchProtocolHost.exe parent process

ID: analytics/suspicious-searchprotocolhost-exe-parent-process
Severity: Medium
Type: analytics_bioc
MITRE: User Execution (T1204), System Binary Proxy Execution (T1218)
Tactics: Execution (TA0002), Stealth (TA0005)
Data sources: XDR Agent

SearchProtocolHost.exe has been launched from a process that is different from SearchIndexer.exe This may indicate malicious activity (such as malware later being injected to it, or it being used for phantom DLL hijacking).

## Goal

Gain code execution on the host and evade security controls.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
