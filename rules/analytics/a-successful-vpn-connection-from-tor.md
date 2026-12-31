# A Successful VPN connection from TOR
Sev: High
Tactic: Initial Access (TA0001); Command and Control (TA0011)
Tech: Proxy: Multi-hop Proxy (T1090.003); Valid Accounts (T1078)
ReqData: Palo Alto Networks Global Protect; Third-Party VPNs
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/a-successful-vpn-connection-from-tor

## Description

A successful VPN connection from a TOR exit node.

## Attacker's goals

Gain initial access to organization and hiding itself.

## Investigative actions

Block all web traffic to and from public Tor entry and exit nodes. Search for additional logins from the same user around the alert timestamp.

## Variations (fields that differ from the rule above)

### A Successful VPN connection from TOR via Mobile Device
Sev: Medium
