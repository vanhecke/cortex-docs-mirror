# Indirect command execution using the Program Compatibility Assistant

ID: analytics/indirect-command-execution-using-the-program-compatibility-assistant
Severity: Medium
Type: analytics_bioc
MITRE: Indirect Command Execution (T1202)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

Pcalua.exe (Program Compatibility Assistant) is used for running old programs that have compatibility issues. Attackers can use pcalua.exe to indirectly execute their malicious programs.

## Goal

Evading detection by indirectly executing their malicious programs.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
