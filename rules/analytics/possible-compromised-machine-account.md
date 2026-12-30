# Possible compromised machine account

ID: analytics/possible-compromised-machine-account
Severity: Medium
Type: analytics_bioc
MITRE: User Execution (T1204)
Tactics: Execution (TA0002)
Data sources: XDR Agent
Tags: Non-Human Identity Analytics

A Kerberos TGT for machine account has been used and does not match the hostname.

## Goal

Gain a special user Kerberos ticket to move laterally.

## Response

Check the source host for possible credential dumping. Check the delegated account credentials and if it has high privileges. Check the ticket destination to verify whether it is a sensitive asset.
