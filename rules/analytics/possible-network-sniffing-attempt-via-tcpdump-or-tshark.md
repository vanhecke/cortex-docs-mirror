# Possible network sniffing attempt via tcpdump or tshark

ID: analytics/possible-network-sniffing-attempt-via-tcpdump-or-tshark
Severity: Low
Type: analytics_bioc
MITRE: Network Sniffing (T1040)
Tactics: Credential Access (TA0006), Discovery (TA0007)
Data sources: XDR Agent

Attackers may monitor network traffic for cleartext credentials or to learn the network's configuration.

## Goal

Gain user-account credentials.

## Response

Check whether the executing process is benign and if this was a desired behavior as part of its normal execution flow.
