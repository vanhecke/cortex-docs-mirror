# Registry credentials extraction

ID: analytics/registry-credentials-extraction
Severity: Informational
Type: analytics_bioc
MITRE: Unsecured Credentials: Credentials in Registry (T1552.002)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent

Attackers may extract credentials from the Registry using system commands.

## Goal

Extract stored credentials from the Windows Registry.

## Response

Review the full command line used to query the registry. Check the user who executed the command. Determine if this is part of a legitimate administrative task or a credential harvesting attempt.

## Variation 1: Registry credentials extraction from an untrusted actor

Name: Registry credentials extraction from an untrusted actor
Severity: Low
