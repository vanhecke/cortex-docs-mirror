# Possible Search For Password Files

ID: analytics/possible-search-for-password-files
Severity: Medium
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials In Files (T1552.001)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent

Attackers often search for files that have passwords in them.

## Goal

Gain user-account credentials.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Possible Search For Password Files was initiated By An AI Agent

Name: Possible Search For Password Files was initiated By An AI Agent
