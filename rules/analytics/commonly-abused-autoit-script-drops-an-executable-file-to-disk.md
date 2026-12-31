# Commonly abused AutoIT script drops an executable file to disk
Sev: Informational
Tactic: Execution (TA0002)
Tech: Command and Scripting Interpreter: AutoHotKey & AutoIT (T1059.010); Command and Scripting Interpreter: Windows Command Shell (T1059.003)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/commonly-abused-autoit-script-drops-an-executable-file-to-disk

## Description

AutoIT scripts have legitimate uses but are often abused by malware to execute in a signed process context.

## Attacker's goals

Gain code execution on the host and evade security controls.

## Investigative actions

Check whether the command line executed is benign or normal for the host and/or user performing it. Check whether the user from the command line is an administrator or other sensitive account.
