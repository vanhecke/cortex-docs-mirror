# Unsigned and unpopular process performed a DLL injection
Sev: Low
Tactic: Stealth (TA0005)
Tech: Process Injection (T1055)
ReqData: XDR Agent
Tags: Injection Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unsigned-and-unpopular-process-performed-a-dll-injection

## Description

An unsigned process with low popularity injected a dll into another process.

## Attacker's goals

Attackers may inject DLLs into processes to evade process-based defenses, as well as possibly elevate privileges.

## Investigative actions

Check whether the injecting process is benign and if this was a desired behavior as part of its normal execution flow.

## Variations (fields that differ from the rule above)

### Unsigned and unpopular process performed process hollowing DLL injection
Sev: High

### Unsigned and unpopular process performed queue APC DLL injection
Sev: High

### Unsigned and unpopular process performed a DLL injection to a sensitive process
Sev: Medium

### Unsigned and unpopular process performed a DLL injection to a commonly abused process
Sev: High

### Unsigned and unpopular process performed a DLL injection to a security vendor signed process
Sev: Medium
