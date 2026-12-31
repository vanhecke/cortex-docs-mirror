# Rundll32.exe running with no command-line arguments
Sev: Medium
Tactic: Stealth (TA0005)
Tech: System Binary Proxy Execution: Rundll32 (T1218.011)
ReqData: XDR Agent
Tags: LOLBIN Execution Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rundll32-exe-running-with-no-command-line-arguments

## Description

Rundll32.exe is meant to run with parameters, so the absence of them is extremely suspicious; this behavior is used in the default configuration of Cobalt Strike.

## Attacker's goals

Run as a signed Microsoft executables to avoid detection. Rundll32 is the default process used by Cobalt Strike for running post-exploitation tools.

## Investigative actions

Check for any injection event to the Rundll32 process. Check the causality of execution for any injections.
