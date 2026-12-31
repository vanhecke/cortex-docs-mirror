# Service Accounts with Unused Administrative Permissions
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: ACTIVE_DIRECTORY_SERVICE_PRINCIPAL_APP; AWS_IAM_ROLE; AZURE_MANAGED_IDENTITY_USER_ASSIGNED_IDENTITIES; GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
Clouds: AWS; AZURE; GCP
FID: 40005059
FType: Service accounts with unused administrative permissions found
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/service-accounts-with-unused-administrative-permissions

## Description

Identifies service accounts which are granted administrative permissions and have not used them in the past 90 days or more. Sensitive accounts such as those with administrative permissions are considered high value to attackers and tend to be targeted. As such, the number of such accounts should be reduced to the bare minimum, based on usage requirements.

## Remediation

GCP: Google Cloud IAM Service Account - Remove unused Administrative permissions from service account AWS: AWS IAM Role - Remove unused Administrative permissions from the IAM Role AZURE: Active Directory Service Principal App - Remove unused Administrative permissions from the application Azure Managed Identity User Assigned Identities - Remove unused Administrative permissions from the managed identity
