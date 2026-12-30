# Service Account with Log Tampering Permissions can be impersonated by a Service Account in a Different Account Within The Organization

ID: posture/detection-rules-service-account-with-log-tampering-permissions-can-be-impersonated-by-a-service-account-in-a
Severity: Medium
Type: Detection
MITRE: T1199 (T1199) (T1199)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies service accounts with Log Tampering permissions that can be impersonated by a Service Account in a different account within the organization. This could allow an adversary who gained access to the trusted account to impersonate the Service Account, moving laterally between the accounts, while utilizing its permissions to compromise the environment and cover their tracks by altering or removing log entries, hindering detection and response capabilities.

## Response

AWS: AWS IAM Role - Remove Log Tampering permissions from the Role, Remove the cross-account access GCP: Google Cloud IAM Service Account - Remove Log Tampering permissions from service account, Remove the cross-project access to the service account
