# Signed process performed an unpopular injection
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Process Injection (T1055)
ReqData: XDR Agent
Tags: Injection Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/signed-process-performed-an-unpopular-injection

## Description

A signed process performed an unpopular injection to another process.

## Attacker's goals

Attackers may inject code into processes to evade process-based defenses, as well as possibly elevate privileges.

## Investigative actions

Check whether the injecting process is benign and if this was a desired behavior as part of its normal execution flow.

## Variations (fields that differ from the rule above)

### Signed process that got injected performed an unpopular and suspicious injection
Sev: Medium

### Signed process that got injected performed an unpopular and suspicious injection
Sev: Medium

### Signed process that got injected performed an unpopular injection
Sev: Medium

### Commonly abused signed process performed a globally unpopular injection to a Microsoft signed process
Sev: Medium

### Signed process performed an unpopular injection
Sev: Low

### Signed process executed by a scheduled task performed an unpopular injection
Sev: Low
