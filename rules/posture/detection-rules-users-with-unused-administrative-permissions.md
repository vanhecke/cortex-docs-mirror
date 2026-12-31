# Users with Unused Administrative Permissions
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_USER; AZURE_ACTIVE_DIRECTORY_USER; GOOGLE_DOMAIN_USERS; OCI_IAM_USER
Clouds: AWS; AZURE; GCP; OCI
FID: 40005052
FType: Users with unused administrative permissions found
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/users-with-unused-administrative-permissions

## Description

Identifies users which are granted administrative permissions and have not used them in the past 90 days or more. Sensitive accounts such as those with administrative permissions are considered high value to attackers and tend to be targeted. As such, the number of such accounts should be reduced to the bare minimum, based on usage requirements.

## Remediation

GCP: Google Domain Users - Remove unused Administrative permissions from the user AWS: AWS IAM User - Remove unused Administrative permissions from the user AZURE: Azure Active Directory User - Remove unused Administrative permissions from the user OCI: OCI IAM User - Remove unused Administrative permissions from the user
