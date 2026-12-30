# Service Account with Administrative Permissions can be impersonated from External Accounts

ID: posture/detection-rules-service-account-with-administrative-permissions-can-be-impersonated-from-external-accounts
Severity: High
Type: Detection
MITRE: T1199 (T1199) (T1199)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Service Accounts with Administrative permissions that can be impersonated from external sources. This could allow an adversary who gained access to the trusted external source to impersonate the Service Account and utilize its administrative permissions to further compromise the environment. Since the trusted source is external, there is no visibility into its security posture, leaving a blind spot in the environment's perimeter.

## Response

AWS: AWS IAM Role - Remove administrative permissions from the Role, Remove the external access GCP: Google Cloud IAM Service Account - Remove Administrative permissions from service account, Remove the excessive access to the service account
