# Bitsadmin.exe persistence using command-line callback

ID: analytics/bitsadmin-exe-persistence-using-command-line-callback
Severity: Medium
Type: analytics_bioc
MITRE: BITS Jobs (T1197)
Tactics: Persistence (TA0003)
Data sources: XDR Agent

BITSAdmin.exe was used with a command-line that may indicate malware trying to gain persistence on the machine.

## Goal

Gain persistence using the legitimate bitsadmin 'setnotifycmdline' mechanism, which triggers process executions once a Bits job is done or fails.

## Response

Check if the command line contains any malicious indicators. Check if the parent process is suspicious. Check if the command-line used to persist is malicious or references a malicious binary.
