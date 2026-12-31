# Suspicious PowerSploit's recon module (PowerView) used to search for exposed hosts
Sev: Medium
Tactic: Discovery (TA0007)
Tech: Remote System Discovery (T1018)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-powersploit-s-recon-module-powerview-used-to-search-for-exposed-hosts

## Description

An attacker may use PowerSploit to reconnaissance the network for exposed hosts to move laterally to.

## Attacker's goals

Collect information about the host, network and user configuration for lateral movement and privilege escalation.

## Investigative actions

Verify that the relevant function was indeed run by PowerSploit (https://powersploit.readthedocs.io/#recon). Understand what information the attacker had gathered from the command and investigate relevant assets.
