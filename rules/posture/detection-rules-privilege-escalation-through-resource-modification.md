# Privilege Escalation Through Resource Modification
Sev: High
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: OCI_API_MANAGEMENT_API_GATEWAY; OCI_BIGDATA_SERVICE_INSTANCE; OCI_COMPUTE_INSTANCE; OCI_CONTAINERS_ARTIFACTS_KUBERNETES_CLUSTER; OCI_DATAFLOW_APPLICATION; OCI_FUNCTIONS; OCI_GENAI_AGENT; OCI_IAM_USER
Clouds: OCI
FID: 40005049
FType: Privilege escalation through resource modification found
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/privilege-escalation-through-resource-modification

## Description

Identifies entities which are granted a combination of permissions that when used in conjunction, could allow the modification of resources in order to gain additional permissions. This introduces unnecessary risk to the environment, adding a potential privilege escalation path to be exploited by adversaries.

## Remediation

OCI: OCI IAM User - Review the detected privilege escalation scenarios OCI Compute Instance - Review the detected privilege escalation scenarios OCI Functions - Review the detected privilege escalation scenarios OCI API Management API Gateway - Review the detected privilege escalation scenarios OCI Dataflow Application - Review the detected privilege escalation scenarios OCI Big Data Service Instance - Review the detected privilege escalation scenarios OCI Generative AI Agent - Review the detected privilege escalation scenarios OCI Containers Artifacts Kubernetes Cluster - Review the detected privilege escalation scenarios
