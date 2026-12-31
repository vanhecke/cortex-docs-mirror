# A suspicious direct syscall was executed
Sev: Low
Tactic: Execution (TA0002)
Tech: Native API (T1106)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Direct Syscall Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-suspicious-direct-syscall-was-executed

## Description

A suspicious direct syscall was executed.

## Attacker's goals

An attacker might try to use direct syscalls to evade detection from a legitimate program.

## Investigative actions

Investigate the direct syscall-mapped image to verify if it is malicious. Check if this direct syscall is part of the process execution flow.

## Variations (fields that differ from the rule above)

### A suspicious direct syscall was executed by unsigned process from a user folder
Sev: High

**Description:**
A suspicious direct syscall was executed by unsigned process from a user folder.

### A suspicious direct syscall was executed by a DLL host application
Sev: Medium

**Description:**
A suspicious direct syscall was executed by a DLL host application.
