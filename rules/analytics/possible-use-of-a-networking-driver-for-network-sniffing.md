# Possible use of a networking driver for network sniffing
Sev: Informational
Tactic: Credential Access (TA0006); Discovery (TA0007)
Tech: Network Sniffing (T1040)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-use-of-a-networking-driver-for-network-sniffing

## Description

A process wrote a known networking driver with network sniffing capabilities to disk, attackers can use it to sniff passwords and other credentials from the network.

## Attacker's goals

Enable access to raw network traffic via promiscuous mode, allowing an attacker to sniff credentials and other sensitive data from the organization's network, and in some cases interfere with network communications.

## Investigative actions

Verify whether the process is expected and recognized by IT or the user. Check whether the driver was installed recently. If it was installed using sc.exe, this may indicate malicious activity. Review who executed sc.exe to validate legitimacy.

## Variations (fields that differ from the rule above)

### Possible use of a networking driver for network sniffing
Sev: Medium

**Description:**
A process wrote a known and rare networking driver with network sniffing capabilities to not standard location for drivers on the disk, attackers can use it to sniff passwords and other credentials from the network.

### Possible use of a networking driver for network sniffing
Sev: Low

**Description:**
A process wrote a known networking driver with network sniffing capabilities to not standard location for drivers on the disk, attackers can use it to sniff passwords and other credentials from the network.
