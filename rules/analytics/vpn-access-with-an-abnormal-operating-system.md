# VPN access with an abnormal operating system

ID: analytics/vpn-access-with-an-abnormal-operating-system
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts: Domain Accounts (T1078.002)
Tactics: Initial Access (TA0001)
Data sources: Palo Alto Networks Global Protect, Third-Party VPNs
Modules: Identity Analytics

A user accessed a VPN with an abnormal operating system.

## Goal

Use a legitimate user and connect to a VPN service to gain access to the network.

## Response

See whether the service authentication was successful. Confirm that the activity is benign (e.g. the user has really moved to a new operating system). Follow actions and suspicious activities regarding the user.

## Variation 1: VPN access with a suspicious operating system

Name: VPN access with a suspicious operating system
Severity: Medium

## Variation 2: VPN access from an abnormal operating system with suspicious characteristics

Name: VPN access from an abnormal operating system with suspicious characteristics
Severity: Low
Description: A user accessed a VPN from an abnormal operating system with some more suspicious characteristics that flagged this login attempt as a suspicious login.
