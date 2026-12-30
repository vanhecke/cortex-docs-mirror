# Publicly Accessible Secret

ID: posture/detection-rules-publicly-accessible-secret
Severity: Critical
Type: Detection
MITRE: T1555 (T1555) (T1555)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies secrets with a resource-based policies that allows public access, which are encrypted with KMS keys which can be used by anyone for decryption.

## Response

AWS: AWS Secrets Manager Secret - Remove the public access to the secret
