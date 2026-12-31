# Possible compromised machine account
Sev: Medium
Tactic: Execution (TA0002)
Tech: User Execution (T1204)
ReqData: XDR Agent
Tags: Non-Human Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/possible-compromised-machine-account

## Description

A Kerberos TGT for machine account has been used and does not match the hostname.

## Attacker's goals

Gain a special user Kerberos ticket to move laterally.

## Investigative actions

Check the source host for possible credential dumping. Check the delegated account credentials and if it has high privileges. Check the ticket destination to verify whether it is a sensitive asset.
