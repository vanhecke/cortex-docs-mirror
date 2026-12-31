# Service Account With Administrative Permissions can be impersonated By All Users
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_ROLE; GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
Clouds: AWS; GCP
FID: 40005021
FType: Service account With administrative permissions can be impersonated By all users found
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1199 (T1199)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/service-account-with-administrative-permissions-can-be-impersonated-by-all-users

## Description

Identifies Service Accounts with Administrative permissions that can be impersonated by all users. This could allow an adversary to impersonate the Service Account (regardless of their original account and Service Account) and utilize its administrative permissions to further compromise the environment.

## Remediation

AWS: AWS IAM Role - Remove administrative permissions from the Role, Remove the public access GCP: Google Cloud IAM Service Account - Remove Administrative permissions from service account, Remove the excessive access to the service account
