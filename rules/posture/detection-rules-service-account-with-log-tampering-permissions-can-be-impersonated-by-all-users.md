# Service Account with Log Tampering Permissions can be impersonated by All Users

ID: posture/detection-rules-service-account-with-log-tampering-permissions-can-be-impersonated-by-all-users
Severity: High
Type: Detection
MITRE: T1199 (T1199) (T1199)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Service Accounts with Log Tampering permissions that can be impersonated by all users. This could allow an adversary to impersonate the Service Account (regardless of their original account and Service Account) and utilize its permissions to compromise the environment and cover their tracks by altering or removing log entries, hindering detection and response capabilities.

## Response

AWS: AWS IAM Role - Remove Log Tampering permissions from the Role, Remove the public access GCP: Google Cloud IAM Service Account - Remove Log Tampering permissions from service account, Remove the excessive access to the service account
