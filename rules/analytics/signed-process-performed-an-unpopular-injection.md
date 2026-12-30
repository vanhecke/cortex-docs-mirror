# Signed process performed an unpopular injection

ID: analytics/signed-process-performed-an-unpopular-injection
Severity: Informational
Type: analytics_bioc
MITRE: Process Injection (T1055)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: Injection Analytics

A signed process performed an unpopular injection to another process.

## Goal

Attackers may inject code into processes to evade process-based defenses, as well as possibly elevate privileges.

## Response

Check whether the injecting process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Signed process that got injected performed an unpopular and suspicious injection

Name: Signed process that got injected performed an unpopular and suspicious injection
Severity: Medium

## Variation 2: Signed process that got injected performed an unpopular and suspicious injection

Name: Signed process that got injected performed an unpopular and suspicious injection
Severity: Medium

## Variation 3: Signed process that got injected performed an unpopular injection

Name: Signed process that got injected performed an unpopular injection
Severity: Medium

## Variation 4: Commonly abused signed process performed a globally unpopular injection to a Microsoft signed process

Name: Commonly abused signed process performed a globally unpopular injection to a Microsoft signed process
Severity: Medium

## Variation 5: Signed process performed an unpopular injection

Severity: Low

## Variation 6: Signed process executed by a scheduled task performed an unpopular injection

Name: Signed process executed by a scheduled task performed an unpopular injection
Severity: Low
