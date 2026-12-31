# Rare MS-Update Server was detected
Sev: Informational
Tactic: Initial Access (TA0001)
Tech: Trusted Relationship (T1199)
ReqData: Palo Alto Networks Firewall EAL Logs
ActP: 14 Days
TestP: N/A (single event)
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/rare-ms-update-server-was-detected

## Description

The endpoint requested an MS-Update operation from a rare update server.

## Attacker's goals

The Windows Server Update Services enable machines to discover and download software updates from a dedicated update server. Attackers may use the MS-Update protocol to execute unauthorized code through Microsoft binaries.

## Investigative actions

Inspect the legitimacy of the server as a WSUS functioning server. Verify that your MS-Update network routine is HTTPS enforced* Verify that this MS-Update server is not a newly deployed server as part of a legitimate IT activity.

## Variations (fields that differ from the rule above)

### Rare MS-Update Server was detected
