# Unsigned process injecting into a Windows system binary with no command line
Sev: Medium
Tactic: Stealth (TA0005); Privilege Escalation (TA0004)
Tech: Process Injection (T1055)
ReqData: XDR Agent
Tags: Injection Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unsigned-process-injecting-into-a-windows-system-binary-with-no-command-line

## Description

An attacker may be trying to avoid detection by injecting their malicious code into a legitimate Windows system binary.

## Attacker's goals

Attackers may inject code into processes to evade process-based defenses, as well as possibly elevate privileges.

## Investigative actions

Check whether the injecting process is benign and if this was a desired behavior as part of its normal execution flow.
