# Suspicious PowerSploit's recon module (PowerView) used to search for exposed hosts

ID: analytics/suspicious-powersploit-s-recon-module-powerview-used-to-search-for-exposed-hosts
Severity: Medium
Type: analytics_bioc
MITRE: Remote System Discovery (T1018)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An attacker may use PowerSploit to reconnaissance the network for exposed hosts to move laterally to.

## Goal

Collect information about the host, network and user configuration for lateral movement and privilege escalation.

## Response

Verify that the relevant function was indeed run by PowerSploit (https://powersploit.readthedocs.io/#recon). Understand what information the attacker had gathered from the command and investigate relevant assets.
