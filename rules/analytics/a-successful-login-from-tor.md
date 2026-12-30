# A Successful login from TOR

ID: analytics/a-successful-login-from-tor
Severity: High
Type: analytics_bioc
MITRE: Proxy: Multi-hop Proxy (T1090.003), Valid Accounts (T1078)
Tactics: Initial Access (TA0001), Command and Control (TA0011)
Data sources: XDR Agent
Modules: Identity Analytics

A successful login from a TOR exit node.

## Goal

Gain initial access to the organization while anonymizing the source of the activity.

## Response

Block all web traffic to and from public Tor entry and exit nodes. Search for additional logins from the same user around the alert timestamp.
