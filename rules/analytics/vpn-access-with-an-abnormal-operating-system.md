# VPN access with an abnormal operating system
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Valid Accounts: Domain Accounts (T1078.002)
ReqData: Palo Alto Networks Global Protect; Third-Party VPNs
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/vpn-access-with-an-abnormal-operating-system

## Description

A user accessed a VPN with an abnormal operating system.

## Attacker's goals

Use a legitimate user and connect to a VPN service to gain access to the network.

## Investigative actions

See whether the service authentication was successful. Confirm that the activity is benign (e.g. the user has really moved to a new operating system). Follow actions and suspicious activities regarding the user.

## Variations (fields that differ from the rule above)

### VPN access with a suspicious operating system
Sev: Medium

### VPN access from an abnormal operating system with suspicious characteristics
Sev: Low

**Description:**
A user accessed a VPN from an abnormal operating system with some more suspicious characteristics that flagged this login attempt as a suspicious login.
