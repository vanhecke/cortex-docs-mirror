# Possible use of a networking driver for network sniffing

ID: analytics/possible-use-of-a-networking-driver-for-network-sniffing
Severity: Informational
Type: analytics_bioc
MITRE: Network Sniffing (T1040)
Tactics: Credential Access (TA0006), Discovery (TA0007)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)

A process wrote a known networking driver with network sniffing capabilities to disk, attackers can use it to sniff passwords and other credentials from the network.

## Goal

Enable access to raw network traffic via promiscuous mode, allowing an attacker to sniff credentials and other sensitive data from the organization's network, and in some cases interfere with network communications.

## Response

Verify whether the process is expected and recognized by IT or the user. Check whether the driver was installed recently. If it was installed using sc.exe, this may indicate malicious activity. Review who executed sc.exe to validate legitimacy.

## Variation 1: Possible use of a networking driver for network sniffing

Severity: Medium
Description: A process wrote a known and rare networking driver with network sniffing capabilities to not standard location for drivers on the disk, attackers can use it to sniff passwords and other credentials from the network.

## Variation 2: Possible use of a networking driver for network sniffing

Severity: Low
Description: A process wrote a known networking driver with network sniffing capabilities to not standard location for drivers on the disk, attackers can use it to sniff passwords and other credentials from the network.
