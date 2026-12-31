# Office process spawned with suspicious command-line arguments
Sev: Low
Tactic: Stealth (TA0005)
Tech: Process Injection: Process Hollowing (T1055.012)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/office-process-spawned-with-suspicious-command-line-arguments

## Description

An Office process was executed with LOLBIN-like command-line arguments. This behavior is exhibited in the VBA-RunPE tool that executes executables from the memory of Word/Excel/PowerPoint.

## Attacker's goals

Execute arbitrary code or run malicious applications undetected.

## Investigative actions

Check the file that spawns the office application and search for macros, formulas, or scripts.

## Variations (fields that differ from the rule above)

### Masqueraded office process spawned with suspicious command-line arguments
Sev: Medium
Tech: Process Injection: Process Hollowing (T1055.012); Masquerading (T1036)

**Description:**
An executable masquerading an office process was executed with LOLBIN-like command-line arguments.

### PowerPoint process accesses a suspicious PPAM file

**Description:**
A PowerPoint process opened a PPAM file which might be used to execute malicious code.
