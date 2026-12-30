# Possible data obfuscation

ID: analytics/possible-data-obfuscation
Severity: Informational
Type: analytics_bioc
MITRE: Deobfuscate/Decode Files or Information (T1140)
Tactics: Stealth (TA0005)
Data sources: XDR Agent
Tags: Kubernetes - AGENT, Containers

A command that can be used for file obfuscation was executed with an uncommon command line.

## Goal

Attackers may use obfuscated files to cover their tracks.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.

## Variation 1: Possible data obfuscation in a Kubernetes pod

Name: Possible data obfuscation in a Kubernetes pod
Severity: Low
