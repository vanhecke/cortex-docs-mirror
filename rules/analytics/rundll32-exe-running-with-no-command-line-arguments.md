# Rundll32.exe running with no command-line arguments

ID: analytics/rundll32-exe-running-with-no-command-line-arguments
Severity: Medium
Type: analytics_bioc
MITRE: System Binary Proxy Execution: Rundll32 (T1218.011)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: LOLBIN Execution Analytics

Rundll32.exe is meant to run with parameters, so the absence of them is extremely suspicious; this behavior is used in the default configuration of Cobalt Strike.

## Goal

Run as a signed Microsoft executables to avoid detection. Rundll32 is the default process used by Cobalt Strike for running post-exploitation tools.

## Response

Check for any injection event to the Rundll32 process. Check the causality of execution for any injections.
