# Injection into rundll32.exe

ID: analytics/injection-into-rundll32-exe
Severity: Informational
Type: analytics_bioc
MITRE: Process Injection (T1055)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: Injection Analytics

A process injected into an instance of rundll32.exe.

## Goal

Attackers may inject code into processes to evade process-based defenses, as well as possibly elevate privileges.

## Response

Check whether the injecting process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Injection into rundll32.exe which was executed by a scheduled task

Name: Injection into rundll32.exe which was executed by a scheduled task
Severity: Low
