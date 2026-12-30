# Suspicious successful RDP connection to localhost

ID: analytics/suspicious-successful-rdp-connection-to-localhost
Severity: Informational
Type: analytics_bioc
MITRE: External Remote Services (T1133)
Tactics: Initial Access (TA0001)
Data sources: XDR Agent
Modules: Identity Analytics
Tags: Enhanced RDP Analytics

An unusual process created a successful RDP connection to localhost. This may indicate the use of a tunnel to bypass a firewall.

## Goal

The attacker attempts to gain access to the accounts through RDP from an external source.

## Response

Investigate the actor process to determine if it was used for legitimate purposes or malicious activity. Identify the user performing RDP and check that it is authorized. Follow further actions done by the user.

## Variation 1: Suspicious successful RDP connection to localhost via reverse SSH tunnel

Name: Suspicious successful RDP connection to localhost via reverse SSH tunnel
Severity: Low
Description: An unusual process created a successful RDP connection to localhost. The command line indicates the usage of SSH tunnel to bypass the firewall.

## Variation 2: Suspicious successful RDP connection to localhost on DC server

Name: Suspicious successful RDP connection to localhost on DC server
Severity: Low
Description: An unusual process created a successful RDP connection to localhost on a DC server. This may indicate the use of a tunnel to bypass a firewall.
