# A Successful VPN connection from TOR

ID: analytics/a-successful-vpn-connection-from-tor
Severity: High
Type: analytics_bioc
MITRE: Proxy: Multi-hop Proxy (T1090.003), Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Command and Control (TA0011)
Data sources: Palo Alto Networks Global Protect, Third-Party VPNs
Modules: Identity Analytics

A successful VPN connection from a TOR exit node.

## Goal

Gain initial access to organization and hiding itself.

## Response

Block all web traffic to and from public Tor entry and exit nodes. Search for additional logins from the same user around the alert timestamp.

## Variation 1: A Successful VPN connection from TOR via Mobile Device

Name: A Successful VPN connection from TOR via Mobile Device
Severity: Medium
