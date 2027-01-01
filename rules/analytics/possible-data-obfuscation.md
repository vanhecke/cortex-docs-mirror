# Possible data obfuscation
Sev: Informational
Tactic: Stealth (TA0005)
Tech: Deobfuscate/Decode Files or Information (T1140)
ReqData: XDR Agent
Tags: Kubernetes - AGENT, Containers
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-data-obfuscation

## Description

A command that can be used for file obfuscation was executed with an uncommon command line.

## Attacker's goals

Attackers may use obfuscated files to cover their tracks.

## Investigative actions

[shared B0244]

## Variations (fields that differ from the rule above)

### Possible data obfuscation in a Kubernetes pod
Sev: Low
