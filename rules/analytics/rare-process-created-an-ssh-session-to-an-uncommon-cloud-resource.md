# Rare process created an SSH session to an uncommon cloud resource
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent; Third-Party Firewalls
Tags: EDR Windows C2 Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-process-created-an-ssh-session-to-an-uncommon-cloud-resource

## Description

A rare process created an SSH session to an uncommon cloud resource.

## Attacker's goals

Attackers may use SSH or any similar utility as a Command and Control (C2) channel or to exfiltrate data to a remote host.

## Investigative actions

Investigate the actor process and its causality. Review the remote cloud asset, is it managed by the organization or a partner? Search for processes or files that were accessed by this SSH instance.
