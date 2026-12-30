# GCP data asset shared public

ID: analytics/gcp-data-asset-shared-public
Severity: Low
Type: analytics_bioc
MITRE: Disable or Modify Tools (T1685)
Tactics: Defense Impairment (TA0112)
Data sources: Gcp Audit Log
Modules: Cloud
Tags: Cloud Data Asset Public Exposure, Data Detection & Response

The GCP data asset was publicly shared.

## Goal

The attacker wants to maintain indirect control over the resource. The attacker intends to allow public access, making it harder to detect future activity. Attackers are constantly monitoring for public assets to steal sensitive information.

## Response

Check if the identity intended to change the state of the data asset to public. Change the access policy for the affected asset. Restrict permissions for the identity if needed.
