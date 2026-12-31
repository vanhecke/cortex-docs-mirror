# Service Account with Log Tampering Permissions can be impersonated by All Users
Sev: High
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_ROLE; GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
Clouds: AWS; GCP
FID: 40005027
FType: Service account with log tampering permissions can be impersonated by all users found
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1199 (T1199)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/service-account-with-log-tampering-permissions-can-be-impersonated-by-all-users

## Description

Identifies Service Accounts with Log Tampering permissions that can be impersonated by all users. This could allow an adversary to impersonate the Service Account (regardless of their original account and Service Account) and utilize its permissions to compromise the environment and cover their tracks by altering or removing log entries, hindering detection and response capabilities.

## Remediation

AWS: AWS IAM Role - Remove Log Tampering permissions from the Role, Remove the public access GCP: Google Cloud IAM Service Account - Remove Log Tampering permissions from service account, Remove the excessive access to the service account
