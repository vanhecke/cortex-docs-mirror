# User with Administrative Permissions Has Active Access Keys Which Are Unused Over 90 Days
Sev: High
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_USER
Clouds: AWS
FID: 40005046
FType: User with Administrative Permissions Has Active Access Keys Which Are Unused Over 90 Days found
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/user-with-administrative-permissions-has-active-access-keys-which-are-unused-over-90-days

## Description

Identifies users which are granted Administrative permissions and have active access keys that were unused for over 90 days. This introduces unnecessary risk to the environment, adding a potential avenue for initial access to be exploited by adversaries.

## Remediation

AWS: AWS IAM User - Disable inactive IAM User access keys
