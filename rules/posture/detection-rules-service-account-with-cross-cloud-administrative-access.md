# Service Account with Cross Cloud Administrative Access
Sev: High
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
Clouds: GCP
FID: 40005057
FType: Service account with cross cloud administrative access found
GenFinding: yes
Tactic: TA0008 (TA0008)
Tech: T1021 (T1021)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/service-account-with-cross-cloud-administrative-access

## Description

Identifies Service Account which are granted administrative permissions in different cloud provider environments. This could allow an adversary who gained access to the Service Account the possibility to move laterally between the environments, enhancing potential impact and blast radius across cloud environments.

## Remediation

GCP: Google Cloud IAM Service Account - Remove the cross cloud access, Remove the Administrative permissions
