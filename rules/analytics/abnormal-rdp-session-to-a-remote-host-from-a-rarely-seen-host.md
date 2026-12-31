# Abnormal RDP session to a remote host from a rarely seen host
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Remote Services: Remote Desktop Protocol (T1021.001)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent; Third-Party Firewalls
Tags: NDR Lateral Movement Analytics, NDR Unmanaged Subnet Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/abnormal-rdp-session-to-a-remote-host-from-a-rarely-seen-host

## Description

The endpoint performed a rare RDP session to a remote host.

## Attacker's goals

Attackers may attempt to move laterally over the network by using compromised accounts or machines to connect to remote hosts using the RDP protocol.

## Investigative actions

Inspect the legitimacy of the user which the RDP made the connection with. Verify that this isn't IT activity.

## Variations (fields that differ from the rule above)

### Abnormal RDP session to a remote host from a rarely seen host on a VPN client subnet
