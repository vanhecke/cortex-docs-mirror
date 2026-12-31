# Service Account with Administrative Permissions can be impersonated by a Third-Party Vendor
Sev: High
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_ROLE; GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
Clouds: AWS; GCP
FID: 40005023
FType: Service account With administrative permissions can be impersonated By a third-party vendor found
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1199 (T1199)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/service-account-with-administrative-permissions-can-be-impersonated-by-a-third-party-vendor

## Description

Identifies Service Accounts with Administrative permissions that can be impersonated by third-party vendors. This could allow an adversary who gained access to the trusted vendor to impersonate the Service Account and utilize its administrative permissions to further compromise the environment. Since the trusted account is vendor-managed, there is no visibility into its security posture, leaving a blind spot in the environment's perimeter.

## Remediation

AWS: AWS IAM Role - Remove administrative permissions from the Role, Remove the third party access GCP: Google Cloud IAM Service Account - Remove Administrative permissions from service account, Remove the third party access to the service account
