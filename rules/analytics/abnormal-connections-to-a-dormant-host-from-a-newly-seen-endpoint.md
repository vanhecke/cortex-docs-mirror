# Abnormal connections to a dormant host from a newly seen endpoint
Sev: Informational
Tactic: Discovery (TA0007)
Tech: Remote System Discovery (T1018)
ReqData: Palo Alto Networks Firewall traffic Logs; XDR Agent
ActP: 14 Days
TestP: 6 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/abnormal-connections-to-a-dormant-host-from-a-newly-seen-endpoint

## Description

The endpoint has performed multiple connections to an endpoint that is relatively inactive on the network.

## Attacker's goals

While probing the network, an attacker may discover dormant hosts. These inactive systems can then be used for lateral movement or privilege escalation.

## Investigative actions

Validate that the source is not a sanctioned port scanner. Check for suspicious artifacts in the endpoint profile.

## Variations (fields that differ from the rule above)

### Abnormal connections to a dormant host
Sev: Low
