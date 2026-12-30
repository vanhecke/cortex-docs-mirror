# Rare SMB session to a remote host

ID: analytics/rare-smb-session-to-a-remote-host
Severity: Low
Type: analytics_bioc
MITRE: Remote Services (T1021)
Tactics: Lateral Movement (TA0008)
Data sources: Palo Alto Networks Firewall traffic Logs, XDR Agent, Third-Party Firewalls
Tags: NDR Lateral Movement Analytics

The endpoint performed a rare SMB activity to a remote host.

## Goal

Attackers may use the SMB protocol in an attempt to move laterally in the network, and expand their foothold in the organization.

## Response

Check whether the username used in the SMB connection is legitimate. Verify that this isn't IT activity.

## Variation 1: Rare SMB session to a remote host

Severity: Informational
