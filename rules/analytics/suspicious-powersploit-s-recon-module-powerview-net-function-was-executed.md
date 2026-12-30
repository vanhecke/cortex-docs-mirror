# Suspicious PowerSploit's recon module (PowerView) net function was executed

ID: analytics/suspicious-powersploit-s-recon-module-powerview-net-function-was-executed
Severity: Medium
Type: analytics_bioc
MITRE: Remote System Discovery (T1018)
Tactics: Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

An attacker may use PowerSploit to reconnaissance the network.

## Goal

Collect information about the host, network and user configuration for lateral movement and privilege escalation.

## Response

Verify that the relevant function was indeed run by PowerSploit (https://powersploit.readthedocs.io/#recon). Understand what information the attacker had gathered from the command and investigate relevant assets.

## Variation 1: Suspicious PowerSploit's recon module (PowerView) net function was executed by an AI agent

Name: Suspicious PowerSploit's recon module (PowerView) net function was executed by an AI agent
