# Service Accounts with Unused Read Permissions
Sev: Low
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: ACTIVE_DIRECTORY_SERVICE_PRINCIPAL_APP; AWS_IAM_ROLE; AZURE_MANAGED_IDENTITY_USER_ASSIGNED_IDENTITIES; GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
Clouds: AWS; AZURE; GCP
FID: 40005063
FType: Service accounts with unused read permissions found
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/service-accounts-with-unused-read-permissions

## Description

Identifies service accounts which are granted read permissions and have not used them in the past 90 days or more. Following the principle of least privilege and limiting unused permissions minimizes the attack surface that can be exploited by adversaries within the environment. As such, unused privileges should be removed, based on usage requirements.

## Remediation

GCP: Google Cloud IAM Service Account - Remove unused Read permissions from service account AWS: AWS IAM Role - Remove unused Read permissions from the IAM Role AZURE: Active Directory Service Principal App - Remove unused Read permissions from the application Azure Managed Identity User Assigned Identities - Remove unused Read permissions from the managed identity
