# Abnormal RDP session to a remote host from a rarely seen host

ID: analytics/abnormal-rdp-session-to-a-remote-host-from-a-rarely-seen-host
Severity: Low
Type: analytics_bioc
MITRE: Remote Services: Remote Desktop Protocol (T1021.001)
Tactics: Lateral Movement (TA0008)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent, Third-Party Firewalls
Tags: NDR Lateral Movement Analytics, NDR Unmanaged Subnet Analytics

The endpoint performed a rare RDP session to a remote host.

## Goal

Attackers may attempt to move laterally over the network by using compromised accounts or machines to connect to remote hosts using the RDP protocol.

## Response

Inspect the legitimacy of the user which the RDP made the connection with. Verify that this isn't IT activity.

## Variation 1: Abnormal RDP session to a remote host from a rarely seen host on a VPN client subnet

Name: Abnormal RDP session to a remote host from a rarely seen host on a VPN client subnet
