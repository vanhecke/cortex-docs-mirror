# Service Account with Administrative Permissions can be impersonated by a Service Account in a Different Account Within The Organization

ID: posture/detection-rules-service-account-with-administrative-permissions-can-be-impersonated-by-a-service-account-in-a
Severity: Medium
Type: Detection
MITRE: T1199 (T1199) (T1199)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Service Accounts with Administrative permissions that can be impersonated by a Service Account in a different account within the organization. This could allow an adversary who gained access to the trusted account to impersonate the Service Account, moving laterally within the organization and utilizing its administrative permissions to further compromise the environment.

## Response

AWS: AWS IAM Role - Remove administrative permissions from the Role, Remove the cross-account access GCP: Google Cloud IAM Service Account - Remove Administrative permissions from service account, Remove the cross-project access to the service account
