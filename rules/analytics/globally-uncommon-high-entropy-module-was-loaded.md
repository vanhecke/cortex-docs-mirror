# Globally uncommon high entropy module was loaded
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Obfuscated Files or Information (T1027)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/globally-uncommon-high-entropy-module-was-loaded

## Description

A module with high entropy and a globally uncommon hash was loaded.

## Attacker's goals

Adversaries may attempt to make an executable difficult to discover or analyze by compressing, encrypting, encoding, or otherwise obfuscating its contents.

## Investigative actions

Check if the module is either compressed, encrypted, obfuscated or packed.

## Variations (fields that differ from the rule above)

### Globally uncommon high entropy module was loaded by process which was executed by a scheduled task
Sev: Low

### Globally uncommon high entropy module was loaded by an untrusted actor
Sev: Low

**Description:**
A module with high entropy and a globally uncommon hash was loaded by an untrusted actor.
