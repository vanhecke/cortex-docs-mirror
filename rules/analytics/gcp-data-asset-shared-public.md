# GCP data asset shared public
Sev: Low
Tactic: Defense Impairment (TA0112)
Tech: Disable or Modify Tools (T1685)
ReqData: Gcp Audit Log
DetMods: Cloud
Tags: Cloud Data Asset Public Exposure, Data Detection & Response
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/gcp-data-asset-shared-public

## Description

The GCP data asset was publicly shared.

## Attacker's goals

The attacker wants to maintain indirect control over the resource. The attacker intends to allow public access, making it harder to detect future activity. Attackers are constantly monitoring for public assets to steal sensitive information.

## Investigative actions

Check if the identity intended to change the state of the data asset to public. Change the access policy for the affected asset. Restrict permissions for the identity if needed.
