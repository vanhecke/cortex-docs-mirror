# Service Accounts with Unused Administrative Permissions

ID: posture/detection-rules-service-accounts-with-unused-administrative-permissions
Severity: Medium
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies service accounts which are granted administrative permissions and have not used them in the past 90 days or more. Sensitive accounts such as those with administrative permissions are considered high value to attackers and tend to be targeted. As such, the number of such accounts should be reduced to the bare minimum, based on usage requirements.

## Response

GCP: Google Cloud IAM Service Account - Remove unused Administrative permissions from service account AWS: AWS IAM Role - Remove unused Administrative permissions from the IAM Role AZURE: Active Directory Service Principal App - Remove unused Administrative permissions from the application Azure Managed Identity User Assigned Identities - Remove unused Administrative permissions from the managed identity
