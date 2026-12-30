# Rare process created an SSH session to an uncommon cloud resource

ID: analytics/rare-process-created-an-ssh-session-to-an-uncommon-cloud-resource
Severity: Low
Type: analytics_bioc
MITRE: Application Layer Protocol (T1071)
Tactics: Command and Control (TA0011)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent, Third-Party Firewalls
Tags: EDR Windows C2 Analytics

A rare process created an SSH session to an uncommon cloud resource.

## Goal

Attackers may use SSH or any similar utility as a Command and Control (C2) channel or to exfiltrate data to a remote host.

## Response

Investigate the actor process and its causality. Review the remote cloud asset, is it managed by the organization or a partner? Search for processes or files that were accessed by this SSH instance.
