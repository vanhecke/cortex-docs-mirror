# Commonly abused AutoIT script drops an executable file to disk

ID: analytics/commonly-abused-autoit-script-drops-an-executable-file-to-disk
Severity: Informational
Type: analytics_bioc
MITRE: Command and Scripting Interpreter: AutoHotKey & AutoIT (T1059.010), Command and Scripting Interpreter: Windows Command Shell (T1059.003)
Tactics: Execution (TA0002)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

AutoIT scripts have legitimate uses but are often abused by malware to execute in a signed process context.

## Goal

Gain code execution on the host and evade security controls.

## Response

Check whether the command line executed is benign or normal for the host and/or user performing it. Check whether the user from the command line is an administrator or other sensitive account.
