# Unsigned and unpopular process performed a DLL injection

ID: analytics/unsigned-and-unpopular-process-performed-a-dll-injection
Severity: Low
Type: analytics_bioc
MITRE: Process Injection (T1055)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: Injection Analytics

An unsigned process with low popularity injected a dll into another process.

## Goal

Attackers may inject DLLs into processes to evade process-based defenses, as well as possibly elevate privileges.

## Response

Check whether the injecting process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Unsigned and unpopular process performed process hollowing DLL injection

Name: Unsigned and unpopular process performed process hollowing DLL injection
Severity: High

## Variation 2: Unsigned and unpopular process performed queue APC DLL injection

Name: Unsigned and unpopular process performed queue APC DLL injection
Severity: High

## Variation 3: Unsigned and unpopular process performed a DLL injection to a sensitive process

Name: Unsigned and unpopular process performed a DLL injection to a sensitive process
Severity: Medium

## Variation 4: Unsigned and unpopular process performed a DLL injection to a commonly abused process

Name: Unsigned and unpopular process performed a DLL injection to a commonly abused process
Severity: High

## Variation 5: Unsigned and unpopular process performed a DLL injection to a security vendor signed process

Name: Unsigned and unpopular process performed a DLL injection to a security vendor signed process
Severity: Medium
