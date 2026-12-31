# A Successful login from TOR
Sev: High
Tactic: Initial Access (TA0001); Command and Control (TA0011)
Tech: Proxy: Multi-hop Proxy (T1090.003); Valid Accounts (T1078)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Hour
src: analytics-alerts/alerts-by-name/a-successful-login-from-tor

## Description

A successful login from a TOR exit node.

## Attacker's goals

Gain initial access to the organization while anonymizing the source of the activity.

## Investigative actions

Block all web traffic to and from public Tor entry and exit nodes. Search for additional logins from the same user around the alert timestamp.
