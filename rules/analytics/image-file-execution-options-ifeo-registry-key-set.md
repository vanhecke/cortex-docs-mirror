# Image file execution options (IFEO) registry key set
Sev: Low
Tactic: Privilege Escalation (TA0004); Persistence (TA0003)
Tech: Event Triggered Execution: Image File Execution Options Injection (T1546.012)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/image-file-execution-options-ifeo-registry-key-set

## Description

Attackers may use the Image File Execution Options Registry key to launch their executable whenever the user attempts to execute a certain executable.

## Attacker's goals

Adversaries may establish persistence and/or elevate privileges by executing malicious content triggered by Image File Execution Options debuggers.

## Investigative actions

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow. Look at the debugged process and what it is executing to determine if it is malicious.

## Variations (fields that differ from the rule above)

### Image file execution options (IFEO) registry key set to execute a shell or scripting engine process
Sev: High

### Image file execution options (IFEO) registry key set to activate Windows licenses illegally
Sev: Medium

**Description:**
Attackers may use the Image File Execution Options Registry key to launch their executable whenever the user attempts to execute a certain executable. This is also used by tools that were made to activate Windows licenses illegally.

### Image file execution options (IFEO) registry key set using reg.exe
Sev: High
