# Service Account With Administrative Permissions can be impersonated By All Users

ID: posture/detection-rules-service-account-with-administrative-permissions-can-be-impersonated-by-all-users
Severity: Critical
Type: Detection
MITRE: T1199 (T1199) (T1199)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Service Accounts with Administrative permissions that can be impersonated by all users. This could allow an adversary to impersonate the Service Account (regardless of their original account and Service Account) and utilize its administrative permissions to further compromise the environment.

## Response

AWS: AWS IAM Role - Remove administrative permissions from the Role, Remove the public access GCP: Google Cloud IAM Service Account - Remove Administrative permissions from service account, Remove the excessive access to the service account
