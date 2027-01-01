# Indirect command execution using the Program Compatibility Assistant
Sev: Medium
Tactic: Stealth (TA0005)
Tech: Indirect Command Execution (T1202)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/indirect-command-execution-using-the-program-compatibility-assistant

## Description

Pcalua.exe (Program Compatibility Assistant) is used for running old programs that have compatibility issues. Attackers can use pcalua.exe to indirectly execute their malicious programs.

## Attacker's goals

Evading detection by indirectly executing their malicious programs.

## Investigative actions

[shared B0244]
