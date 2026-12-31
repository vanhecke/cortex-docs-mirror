# Suspicious successful RDP connection to localhost
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: External Remote Services (T1133)
ReqData: XDR Agent
DetMods: Identity Analytics
Tags: Enhanced RDP Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/suspicious-successful-rdp-connection-to-localhost

## Description

An unusual process created a successful RDP connection to localhost. This may indicate the use of a tunnel to bypass a firewall.

## Attacker's goals

The attacker attempts to gain access to the accounts through RDP from an external source.

## Investigative actions

Investigate the actor process to determine if it was used for legitimate purposes or malicious activity. Identify the user performing RDP and check that it is authorized. Follow further actions done by the user.

## Variations (fields that differ from the rule above)

### Suspicious successful RDP connection to localhost via reverse SSH tunnel
Sev: Low

**Description:**
An unusual process created a successful RDP connection to localhost. The command line indicates the usage of SSH tunnel to bypass the firewall.

### Suspicious successful RDP connection to localhost on DC server
Sev: Low

**Description:**
An unusual process created a successful RDP connection to localhost on a DC server. This may indicate the use of a tunnel to bypass a firewall.
