# Guest User with Config Access to Sensitive Data

ID: posture/detection-rules-guest-user-with-config-access-to-sensitive-data
Severity: Medium
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Azure guest users that have configuration permissions on one or more assets containing sensitive data. External B2B identities are not governed by the organization's full identity lifecycle and may increase the risk of security control or access policy changes if compromised. Configuration access should be limited to the minimum actions and destination assets required.

## Response

Manual steps: Azure Active Directory User - Review and restrict the identity's access across sensitive data assets: Sign in to the Azure portal and locate the source identity {entity}. Review its role assignments across sensitive data assets. Revoke assignments that are not required, and replace remaining access with least-privilege roles scoped to necessary actions and destinations. Validate that {entity} can access only the required sensitive data assets.
