# Unsigned and unpopular process performed an injection

ID: analytics/unsigned-and-unpopular-process-performed-an-injection
Severity: Low
Type: analytics_bioc
MITRE: Process Injection (T1055)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: Injection Analytics

An unsigned process with low popularity injected code to another process.

## Goal

Attackers may inject code into processes to evade process-based defenses, as well as possibly elevate privileges.

## Response

Check whether the injecting process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Unsigned and unpopular process performed process hollowing injection

Name: Unsigned and unpopular process performed process hollowing injection
Severity: High

## Variation 2: Unsigned and unpopular process performed queue APC injection

Name: Unsigned and unpopular process performed queue APC injection
Severity: High

## Variation 3: Unsigned and unpopular process performed injection into a sensitive process

Name: Unsigned and unpopular process performed injection into a sensitive process
Severity: Medium

## Variation 4: Unsigned and unpopular process performed injection into svchost.exe

Name: Unsigned and unpopular process performed injection into svchost.exe
Severity: High
Description: An unsigned process with low popularity injected code to another process. This process attempted to obtain System user permissions.
Tactics: Stealth (TA0005), Privilege Escalation (TA0004)

## Variation 5: Unsigned and unpopular process performed injection into a commonly abused process

Name: Unsigned and unpopular process performed injection into a commonly abused process
Severity: High

## Variation 6: Unsigned and unpopular process performed injection into a process signed by a security vendor

Name: Unsigned and unpopular process performed injection into a process signed by a security vendor
Severity: Medium

## Variation 7: Unsigned and unpopular process executed by a scheduled task performed an injection

Name: Unsigned and unpopular process executed by a scheduled task performed an injection
