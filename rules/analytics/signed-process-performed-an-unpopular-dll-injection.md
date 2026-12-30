# Signed process performed an unpopular DLL injection

ID: analytics/signed-process-performed-an-unpopular-dll-injection
Severity: Informational
Type: analytics_bioc
MITRE: Process Injection (T1055)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: Injection Analytics

A signed process performed an unpopular DLL injection into another process.

## Goal

Attackers may inject code into processes to evade process-based defenses, as well as possibly elevate privileges.

## Response

Check whether the injecting process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Signed process that got injected performed an unpopular and suspicious dll injection

Name: Signed process that got injected performed an unpopular and suspicious dll injection
Severity: High

## Variation 2: Signed process that got injected performed an unpopular and suspicious dll injection

Name: Signed process that got injected performed an unpopular and suspicious dll injection
Severity: Medium

## Variation 3: Signed process that got injected performed an unpopular dll injection

Name: Signed process that got injected performed an unpopular dll injection
Severity: Medium

## Variation 4: Signed process performed an unpopular DLL injection

Severity: Low
