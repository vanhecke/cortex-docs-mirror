# Service Accounts with Unused Config Permissions

ID: posture/detection-rules-service-accounts-with-unused-config-permissions
Severity: Low
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies service accounts which are granted config permissions and have not used them in the past 90 days or more. Following the principle of least privilege and limiting unused permissions minimizes the attack surface that can be exploited by adversaries within the environment. As such, unused privileges should be removed, based on usage requirements.

## Response

GCP: Google Cloud IAM Service Account - Remove unused Config permissions from service account AWS: AWS IAM Role - Remove unused Config permissions from the IAM Role AZURE: Active Directory Service Principal App - Remove unused Config permissions from the application Azure Managed Identity User Assigned Identities - Remove unused Config permissions from the managed identity
