# Injection into rundll32.exe
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Process Injection (T1055)
ReqData: XDR Agent
Tags: Injection Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/injection-into-rundll32-exe

## Description

A process injected into an instance of rundll32.exe.

## Attacker's goals

Attackers may inject code into processes to evade process-based defenses, as well as possibly elevate privileges.

## Investigative actions

Check whether the injecting process is benign and if this was a desired behavior as part of its normal execution flow.

## Variations (fields that differ from the rule above)

### Injection into rundll32.exe which was executed by a scheduled task
Sev: Low
