# VPN login attempt by a honey user
Sev: Low
Tactic: Initial Access (TA0001)
Tech: Valid Accounts (T1078)
ReqData: Palo Alto Networks Global Protect; Third-Party VPNs
DetMods: Identity Analytics
Tags: Honey User Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/vpn-login-attempt-by-a-honey-user

## Description

A VPN login attempt was made by a honey user, a decoy account created specifically to detect unauthorized access. This may indicate potential attacker activity.

## Attacker's goals

An attacker is attempting to gain unauthorized access by exploiting valid or stolen credentials.

## Investigative actions

Confirm that the alert was triggered by a honey user account. Check for other login attempts on different accounts from the same source IP. Analyze any subsequent actions performed by the user after the login attempt. Follow further actions performed by the user.

## Variations (fields that differ from the rule above)

### Abnormal VPN login by a honey user
Sev: Medium
