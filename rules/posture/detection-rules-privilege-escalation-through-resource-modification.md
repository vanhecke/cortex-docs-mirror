# Privilege Escalation Through Resource Modification

ID: posture/detection-rules-privilege-escalation-through-resource-modification
Severity: High
Type: Detection
MITRE: T1078.004 (T1078.004) (T1078.004)
Tactics: TA0004 (TA0004) (TA0004)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies entities which are granted a combination of permissions that when used in conjunction, could allow the modification of resources in order to gain additional permissions. This introduces unnecessary risk to the environment, adding a potential privilege escalation path to be exploited by adversaries.

## Response

OCI: OCI IAM User - Review the detected privilege escalation scenarios OCI Compute Instance - Review the detected privilege escalation scenarios OCI Functions - Review the detected privilege escalation scenarios OCI API Management API Gateway - Review the detected privilege escalation scenarios OCI Dataflow Application - Review the detected privilege escalation scenarios OCI Big Data Service Instance - Review the detected privilege escalation scenarios OCI Generative AI Agent - Review the detected privilege escalation scenarios OCI Containers Artifacts Kubernetes Cluster - Review the detected privilege escalation scenarios
