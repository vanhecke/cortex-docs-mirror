# Service account is a Domain Admin

ID: posture/detection-rules-service-account-is-a-domain-admin
Severity: Medium
Type: Detection
Tactics: TA0006 (TA0006) (TA0006), TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies service accounts that are members of the Domain Admins group. Service accounts with excessive privileges increase risk if compromised, as they provide a high-privilege attack path.

## Response

Remove the service account from the Domain Admins group. Create a dedicated security group with only the minimum permissions required for the service to function. Migrate the service to use a Group Managed Service Account (gMSA) with least-privilege access.
