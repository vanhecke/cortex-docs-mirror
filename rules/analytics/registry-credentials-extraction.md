# Registry credentials extraction
Sev: Informational
Tactic: Credential Access (TA0006)
Tech: Unsecured Credentials: Credentials in Registry (T1552.002)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/registry-credentials-extraction

## Description

Attackers may extract credentials from the Registry using system commands.

## Attacker's goals

Extract stored credentials from the Windows Registry.

## Investigative actions

Review the full command line used to query the registry. Check the user who executed the command. Determine if this is part of a legitimate administrative task or a credential harvesting attempt.

## Variations (fields that differ from the rule above)

### Registry credentials extraction from an untrusted actor
Sev: Low
