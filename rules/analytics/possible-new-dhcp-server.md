# Possible new DHCP server

ID: analytics/possible-new-dhcp-server
Severity: Medium
Type: analytics_bioc
MITRE: Adversary-in-the-Middle (T1557)
Tactics: Credential Access (TA0006)
Data sources: XDR Agent

A DHCP response was sent from an unknown DHCP server. Attackers may send a DHCP response to a host in his LAN to inject a DNS server, route or WPAD server.

## Goal

The attacker is attempting a man-in-the-middle NTLM relay attack to intercept authentication attempts and move laterally within an environment.

## Response

Check if the source agent is a legitimate DHCP server. Check if the attacked host send DNS queries to an unusual IP. Check if the attacked host send WPAD HTTP/S requests to an unusual host.
