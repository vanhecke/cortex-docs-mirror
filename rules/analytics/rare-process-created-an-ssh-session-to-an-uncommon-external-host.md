# Rare process created an SSH session to an uncommon external host
Sev: Low
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol (T1071)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent; Third-Party Firewalls
Tags: EDR Windows C2 Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/rare-process-created-an-ssh-session-to-an-uncommon-external-host

## Description

Rare process created an SSH session to an uncommon external host.

## Attacker's goals

Attackers may use SSH or any similar utility to as a Command and Control (C2) channel or to exfiltrate data to a remote host.

## Investigative actions

Investigate the actor process and its causality. Review the external IP/domain using known intelligence tools. Search for processes or files that were accessed by this SSH instance.

## Variations (fields that differ from the rule above)

### Rare process created an SSH session to a domain with an uncommon TLD
Sev: Medium

**Description:**
Rare process created an SSH session to a domain with an uncommon TLD.

### Rare process created an SSH session to an globally uncommon external host

**Description:**
Rare process created an SSH session to an globally uncommon external host.

### Rare process created an SSH session to an external host
Sev: Informational

**Description:**
Rare process created an SSH session to an external host.
