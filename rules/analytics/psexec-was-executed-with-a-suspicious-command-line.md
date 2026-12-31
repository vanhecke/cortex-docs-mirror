# PsExec was executed with a suspicious command line
Sev: Informational
Tactic: Execution (TA0002); Privilege Escalation (TA0004)
Tech: System Services: Service Execution (T1569.002); Valid Accounts (T1078)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/psexec-was-executed-with-a-suspicious-command-line

## Description

PsExec.exe was executed.

## Attacker's goals

An adversary may attempt to use PsExec to gain execution capabilities, run remote commands or perform privilege escalation.

## Investigative actions

Check if any other suspicious activities happened under the same causality. Confirm the PsExec.exe command is benign.

## Variations (fields that differ from the rule above)

### PsExec was executed with a suspicious command line by a LOLBIN
Sev: Low

**Description:**
PsExec.exe was executed with NT/System privilege level by a LOLBIN.

### PsExec was executed with a suspicious command line by an unsigned actor
Sev: Medium

**Description:**
PsExec.exe was executed with NT/System privilege level by an unsigned actor.

### PsExec was executed with a suspicious command line by an AI agent
Sev: Low

### PsExec was executed with a suspicious command line
Sev: Low

**Description:**
PsExec.exe was executed with NT/System privilege level.

### PsExec was executed with a suspicious command line
Sev: Low

**Description:**
PsExec.exe was executed with plain-text credentials.
