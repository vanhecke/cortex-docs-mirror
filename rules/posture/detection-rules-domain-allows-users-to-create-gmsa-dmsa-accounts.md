# Domain allows users to create gMSA/dMSA accounts

ID: posture/detection-rules-domain-allows-users-to-create-gmsa-dmsa-accounts
Severity: Low
Type: Detection
Tactics: TA0003 (TA0003) (TA0003), TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Active Directory domains where unprivileged users are allowed to create gMSA or dMSA accounts. This configuration increases the risk of unauthorized account creation and persistence.

## Response

Restrict gMSA/dMSA account creation permissions to authorized administrators only. Set the 28th character of the dsHeuristics attribute to '1' to block non-admin users from creating Managed Service Accounts. Use ADSIEdit or PowerShell to modify the dsHeuristics attribute on the CN=Directory Service,CN=Windows NT,CN=Services,CN=Configuration partition.
