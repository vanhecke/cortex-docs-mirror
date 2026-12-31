# Abnormal RDP connections to multiple hosts from a rarely seen host
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Remote Desktop Protocol (T1021.001)
ReqData: XDR Agent
Tags: NDR Lateral Movement Analytics, Enhanced RDP Analytics, NDR Unmanaged Subnet Analytics
ActP: 14 Days
TestP: 5 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/abnormal-rdp-connections-to-multiple-hosts-from-a-rarely-seen-host

## Description

The endpoint attempted to initiate rare RDP connections to multiple hosts.

## Attacker's goals

Attackers may attempt to move laterally across the network by using compromised accounts or machines to connect to remote hosts via the RDP protocol.

## Investigative actions

Inspect the legitimacy of the user initiating the RDP connections. Verify that this activity is not part of routine IT operations.

## Variations (fields that differ from the rule above)

### Abnormal RDP connections to multiple hosts from a rarely seen host on a VPN client subnet
