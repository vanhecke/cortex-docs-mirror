# NGFW: Internal Host Resolved a Rare Malicious Domain

ID: analytics/ngfw-internal-host-resolved-a-rare-malicious-domain
Severity: Informational
Type: analytics_bioc
MITRE: Application Layer Protocol: DNS (T1071.004)
Tactics: Command and Control (TA0011)
Data sources: Palo Alto Networks Firewall EAL Logs, Palo Alto Networks Firewall traffic Logs, Third-Party Firewalls, XDR Agent, Palo Alto Networks Firewall threat Logs
Tags: Analytics Enhanced NGFW

An internal host resolved an external domain that a Palo Alto Networks firewall categorized as malware-related, the firewall only detected the resolution without blocking it, and the domain is rarely resolved across the organization and globally. This pattern is consistent with malware reaching its infrastructure while prevention was not in effect.

## Goal

Communicate with malware running on your network to control its activities, deliver updates, or take inventory of infected machines.

## Response

Identify the process or user that triggered the resolution of the domain and determine whether the traffic is malicious. Determine whether the domain belongs to a reputable organization or is used by a legitimate service. Check whether the firewall subsequently blocked or should block traffic to this domain. Look for other endpoints in the organization that are also resolving this domain.

## Variation 1: NGFW: Internal Host Resolved a Rare Malicious Domain (Ransomware)

Name: NGFW: Internal Host Resolved a Rare Malicious Domain (Ransomware)
Severity: Medium

## Variation 2: NGFW: Internal Host Resolved a Rare Malicious Domain (Compromised Website)

Name: NGFW: Internal Host Resolved a Rare Malicious Domain (Compromised Website)
Severity: Medium
