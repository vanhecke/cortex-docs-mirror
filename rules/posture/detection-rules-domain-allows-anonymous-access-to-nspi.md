# Domain allows anonymous access to NSPI

ID: posture/detection-rules-domain-allows-anonymous-access-to-nspi
Severity: Medium
Type: Detection
Tactics: TA0043 (TA0043) (TA0043)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Active Directory domains where anonymous access to the NSPI protocol is allowed. This configuration allows attackers to enumerate all users in the forest without authentication.

## Response

Disable anonymous access to the NSPI interface by setting the 8th character of the dsHeuristics attribute to '0'. Use ADSIEdit or PowerShell to modify the dsHeuristics attribute on the CN=Directory Service,CN=Windows NT,CN=Services,CN=Configuration partition. Verify that no legitimate applications depend on anonymous NSPI access before making the change.
