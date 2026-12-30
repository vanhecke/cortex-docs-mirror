# A suspicious direct syscall was executed

ID: analytics/a-suspicious-direct-syscall-was-executed
Severity: Low
Type: analytics_bioc
MITRE: Native API (T1106)
Tactics: Execution (TA0002)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Direct Syscall Analytics

A suspicious direct syscall was executed.

## Goal

An attacker might try to use direct syscalls to evade detection from a legitimate program.

## Response

Investigate the direct syscall-mapped image to verify if it is malicious. Check if this direct syscall is part of the process execution flow.

## Variation 1: A suspicious direct syscall was executed by unsigned process from a user folder

Name: A suspicious direct syscall was executed by unsigned process from a user folder
Severity: High
Description: A suspicious direct syscall was executed by unsigned process from a user folder.

## Variation 2: A suspicious direct syscall was executed by a DLL host application

Name: A suspicious direct syscall was executed by a DLL host application
Severity: Medium
Description: A suspicious direct syscall was executed by a DLL host application.
