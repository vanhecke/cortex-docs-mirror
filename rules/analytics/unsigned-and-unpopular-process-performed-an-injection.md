# Unsigned and unpopular process performed an injection
Sev: Low
Tactic: Stealth (TA0005)
Tech: Process Injection (T1055)
ReqData: XDR Agent
Tags: Injection Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/unsigned-and-unpopular-process-performed-an-injection

## Description

An unsigned process with low popularity injected code to another process.

## Attacker's goals

Attackers may inject code into processes to evade process-based defenses, as well as possibly elevate privileges.

## Investigative actions

Check whether the injecting process is benign and if this was a desired behavior as part of its normal execution flow.

## Variations (fields that differ from the rule above)

### Unsigned and unpopular process performed process hollowing injection
Sev: High

### Unsigned and unpopular process performed queue APC injection
Sev: High

### Unsigned and unpopular process performed injection into a sensitive process
Sev: Medium

### Unsigned and unpopular process performed injection into svchost.exe
Sev: High
Tactic: Stealth (TA0005); Privilege Escalation (TA0004)

**Description:**
An unsigned process with low popularity injected code to another process. This process attempted to obtain System user permissions.

### Unsigned and unpopular process performed injection into a commonly abused process
Sev: High

### Unsigned and unpopular process performed injection into a process signed by a security vendor
Sev: Medium

### Unsigned and unpopular process executed by a scheduled task performed an injection
