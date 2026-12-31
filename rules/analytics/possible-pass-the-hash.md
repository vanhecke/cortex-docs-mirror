# Possible Pass-the-Hash
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Use Alternate Authentication Material: Pass the Hash (T1550.002)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-pass-the-hash

## Description

An account was successfully logged on to with new credentials. This login type is rare and may be an attacker's attempt to pass-the-hash and move laterally within a network.

## Attacker's goals

An attacker is attempting to steal credentials and move laterally within a network.

## Investigative actions

Audit all login events and review for discrepancies. Look for LSASS process access, an indication of an attacker attempting to obtain password hashes. Check for the RunAs command with the /netonly option.
