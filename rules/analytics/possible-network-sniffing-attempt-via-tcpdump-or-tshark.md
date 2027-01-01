# Possible network sniffing attempt via tcpdump or tshark
Sev: Low
Tactic: Credential Access (TA0006); Discovery (TA0007)
Tech: Network Sniffing (T1040)
ReqData: XDR Agent
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-network-sniffing-attempt-via-tcpdump-or-tshark

## Description

Attackers may monitor network traffic for cleartext credentials or to learn the network's configuration.

## Attacker's goals

Gain user-account credentials.

## Investigative actions

[shared B0244]
