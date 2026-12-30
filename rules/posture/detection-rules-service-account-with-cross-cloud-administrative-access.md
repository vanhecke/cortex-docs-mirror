# Service Account with Cross Cloud Administrative Access

ID: posture/detection-rules-service-account-with-cross-cloud-administrative-access
Severity: High
Type: Detection
MITRE: T1021 (T1021) (T1021)
Tactics: TA0008 (TA0008) (TA0008)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Service Account which are granted administrative permissions in different cloud provider environments. This could allow an adversary who gained access to the Service Account the possibility to move laterally between the environments, enhancing potential impact and blast radius across cloud environments.

## Response

GCP: Google Cloud IAM Service Account - Remove the cross cloud access, Remove the Administrative permissions
