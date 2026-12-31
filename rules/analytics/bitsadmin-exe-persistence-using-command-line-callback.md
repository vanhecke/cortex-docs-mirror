# Bitsadmin.exe persistence using command-line callback
Sev: Medium
Tactic: Persistence (TA0003)
Tech: BITS Jobs (T1197)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/bitsadmin-exe-persistence-using-command-line-callback

## Description

BITSAdmin.exe was used with a command-line that may indicate malware trying to gain persistence on the machine.

## Attacker's goals

Gain persistence using the legitimate bitsadmin 'setnotifycmdline' mechanism, which triggers process executions once a Bits job is done or fails.

## Investigative actions

Check if the command line contains any malicious indicators. Check if the parent process is suspicious. Check if the command-line used to persist is malicious or references a malicious binary.
