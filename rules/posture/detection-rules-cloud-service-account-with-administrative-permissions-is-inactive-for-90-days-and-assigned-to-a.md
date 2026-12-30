# Cloud Service Account with Administrative Permissions is Inactive for 90 Days and Assigned to a Resource

ID: posture/detection-rules-cloud-service-account-with-administrative-permissions-is-inactive-for-90-days-and-assigned-to-a
Severity: Medium
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Service Accounts which are granted Administrative permissions and are inactive for over 90 days while being assigned to a resource. This introduces unnecessary risk to the environment, adding a potential avenue for initial access to be exploited by adversaries.

## Response

AWS: AWS IAM Role - Delete inactive customer-managed IAM Role, Remove administrative permissions from customer-managed IAM Role, Remove assignments for Identity Center reserved role from IAM Identity Center, Update role configuration in Infrastructure as Code GCP: Google Cloud IAM Service Account - Disable inactive GCP service account
