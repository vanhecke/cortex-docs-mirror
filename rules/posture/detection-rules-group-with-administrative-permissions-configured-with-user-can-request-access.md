# Group with Administrative Permissions Configured with 'User Can Request Access'

ID: posture/detection-rules-group-with-administrative-permissions-configured-with-user-can-request-access
Severity: Critical
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies OCI IAM groups that have administrative permissions and are configured to allow users to request access (self-join). This toxic combination means any user in the OCI tenancy can request to join a group that grants admin-level permissions, creating a privilege escalation path.

## Response

OCI: OCI IAM Group - Disable 'User Can Request Access' on the OCI IAM Group
