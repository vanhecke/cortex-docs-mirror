# NGFW: Internal Host Resolved a Rare Malicious Domain
Sev: Informational
Tactic: Command and Control (TA0011)
Tech: Application Layer Protocol: DNS (T1071.004)
ReqData: Palo Alto Networks Firewall EAL Logs; Palo Alto Networks Firewall traffic Logs; Third-Party Firewalls; XDR Agent; Palo Alto Networks Firewall threat Logs
Tags: Analytics Enhanced NGFW
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/ngfw-internal-host-resolved-a-rare-malicious-domain

## Description

An internal host resolved an external domain that a Palo Alto Networks firewall categorized as malware-related, the firewall only detected the resolution without blocking it, and the domain is rarely resolved across the organization and globally. This pattern is consistent with malware reaching its infrastructure while prevention was not in effect.

## Attacker's goals

Communicate with malware running on your network to control its activities, deliver updates, or take inventory of infected machines.

## Investigative actions

Identify the process or user that triggered the resolution of the domain and determine whether the traffic is malicious. Determine whether the domain belongs to a reputable organization or is used by a legitimate service. Check whether the firewall subsequently blocked or should block traffic to this domain. Look for other endpoints in the organization that are also resolving this domain.

## Variations (fields that differ from the rule above)

### NGFW: Internal Host Resolved a Rare Malicious Domain (Ransomware)
Sev: Medium

### NGFW: Internal Host Resolved a Rare Malicious Domain (Compromised Website)
Sev: Medium
