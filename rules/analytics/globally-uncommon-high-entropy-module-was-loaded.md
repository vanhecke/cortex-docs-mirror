# Globally uncommon high entropy module was loaded

ID: analytics/globally-uncommon-high-entropy-module-was-loaded
Severity: Informational
Type: analytics_bioc
MITRE: Obfuscated Files or Information (T1027)
Tactics: Stealth (TA0005)
Data sources: XDR Agent

A module with high entropy and a globally uncommon hash was loaded.

## Goal

Adversaries may attempt to make an executable difficult to discover or analyze by compressing, encrypting, encoding, or otherwise obfuscating its contents.

## Response

Check if the module is either compressed, encrypted, obfuscated or packed.

## Variation 1: Globally uncommon high entropy module was loaded by process which was executed by a scheduled task

Name: Globally uncommon high entropy module was loaded by process which was executed by a scheduled task
Severity: Low

## Variation 2: Globally uncommon high entropy module was loaded by an untrusted actor

Name: Globally uncommon high entropy module was loaded by an untrusted actor
Severity: Low
Description: A module with high entropy and a globally uncommon hash was loaded by an untrusted actor.
