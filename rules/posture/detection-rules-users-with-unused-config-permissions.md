# Users with Unused Config Permissions
Sev: Low
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_USER; AZURE_ACTIVE_DIRECTORY_USER; GOOGLE_DOMAIN_USERS; OCI_IAM_USER
Clouds: AWS; AZURE; GCP; OCI
FID: 40005053
FType: Users with unused config permissions found
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/users-with-unused-config-permissions

## Description

Identifies users which are granted config permissions and have not used them in the past 90 days or more. Following the principle of least privilege and limiting unused permissions minimizes the attack surface that can be exploited by adversaries within the environment. As such, unused privileges should be removed, based on usage requirements.

## Remediation

GCP: Google Domain Users - Remove unused Config permissions from the user AWS: AWS IAM User - Remove unused Config permissions from the user AZURE: Azure Active Directory User - Remove unused Config permissions from the user OCI: OCI IAM User - Remove unused Config permissions from the user
