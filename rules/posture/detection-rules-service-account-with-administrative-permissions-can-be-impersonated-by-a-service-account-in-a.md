# Service Account with Administrative Permissions can be impersonated by a Service Account in a Different Account Within The Organization
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_ROLE; GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
Clouds: AWS; GCP
FID: 40005031
FType: Service account with administrative permissions can be impersonated by a role in a different account within the organization found
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1199 (T1199)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/service-account-with-administrative-permissions-can-be-impersonated-by-a-service-account-in-a

## Description

Identifies Service Accounts with Administrative permissions that can be impersonated by a Service Account in a different account within the organization. This could allow an adversary who gained access to the trusted account to impersonate the Service Account, moving laterally within the organization and utilizing its administrative permissions to further compromise the environment.

## Remediation

AWS: AWS IAM Role - Remove administrative permissions from the Role, Remove the cross-account access GCP: Google Cloud IAM Service Account - Remove Administrative permissions from service account, Remove the cross-project access to the service account
