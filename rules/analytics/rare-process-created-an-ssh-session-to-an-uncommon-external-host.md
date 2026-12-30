# Rare process created an SSH session to an uncommon external host

ID: analytics/rare-process-created-an-ssh-session-to-an-uncommon-external-host
Severity: Low
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071)
Tactics: Command and Control (TA0011)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent, Third-Party Firewalls
Tags: EDR Windows C2 Analytics

Rare process created an SSH session to an uncommon external host.

## Goal

Attackers may use SSH or any similar utility to as a Command and Control (C2) channel or to exfiltrate data to a remote host.

## Response

Investigate the actor process and its causality. Review the external IP/domain using known intelligence tools. Search for processes or files that were accessed by this SSH instance.

## Variation 1: Rare process created an SSH session to a domain with an uncommon TLD

Name: Rare process created an SSH session to a domain with an uncommon TLD
Severity: Medium
Description: Rare process created an SSH session to a domain with an uncommon TLD.

## Variation 2: Rare process created an SSH session to an globally uncommon external host

Name: Rare process created an SSH session to an globally uncommon external host
Description: Rare process created an SSH session to an globally uncommon external host.

## Variation 3: Rare process created an SSH session to an external host

Name: Rare process created an SSH session to an external host
Severity: Informational
Description: Rare process created an SSH session to an external host.
