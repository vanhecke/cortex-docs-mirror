# Unsigned process injecting into a Windows system binary with no command line

ID: analytics/unsigned-process-injecting-into-a-windows-system-binary-with-no-command-line
Severity: Medium
Type: analytics_bioc
MITRE: Process Injection (T1055)
Tactics: Stealth (TA0005), Privilege Escalation (TA0004)
Data sources: XDR Agent
Tags: Injection Analytics

An attacker may be trying to avoid detection by injecting their malicious code into a legitimate Windows system binary.

## Goal

Attackers may inject code into processes to evade process-based defenses, as well as possibly elevate privileges.

## Response

Check whether the injecting process is benign and if this was a desired behavior as part of its normal execution flow.
