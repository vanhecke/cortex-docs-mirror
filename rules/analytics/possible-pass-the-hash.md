# Possible Pass-the-Hash

ID: analytics/possible-pass-the-hash
Severity: Low
Type: analytics_bioc
MITRE: Use Alternate Authentication Material: Pass the Hash (T1550.002)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent
Modules: Identity Analytics

An account was successfully logged on to with new credentials. This login type is rare and may be an attacker's attempt to pass-the-hash and move laterally within a network.

## Goal

An attacker is attempting to steal credentials and move laterally within a network.

## Response

Audit all login events and review for discrepancies. Look for LSASS process access, an indication of an attacker attempting to obtain password hashes. Check for the RunAs command with the /netonly option.
