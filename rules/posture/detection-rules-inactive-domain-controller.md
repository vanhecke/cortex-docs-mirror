# Inactive Domain Controller

ID: posture/detection-rules-inactive-domain-controller
Severity: Medium
Type: Detection
Tactics: TA0001 (TA0001) (TA0001), TA0003 (TA0003) (TA0003)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Domain Controllers that have not authenticated to the domain in over 45 days. Lack of domain authentication reveals out-of-sync machines. If an attacker compromises an offline DC and cracks the credentials or re-connects to the domain, they may be able to introduce unwanted changes to Active Directory.

## Response

Investigate why the Domain Controller is inactive. Verify network connectivity, check if it was decommissioned properly, and ensure it is not compromised. If the Domain Controller is no longer needed, demote it using dcpromo and remove its computer account from Active Directory. If it should be active, restore connectivity and force replication using repadmin /syncall.
