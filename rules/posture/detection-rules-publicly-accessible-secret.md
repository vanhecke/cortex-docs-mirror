# Publicly Accessible Secret
Sev: Critical
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_SECRETS_MANAGER_SECRET
Clouds: AWS
FID: 40005045
FType: Publicly accessible secret found
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1555 (T1555)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/publicly-accessible-secret

## Description

Identifies secrets with a resource-based policies that allows public access, which are encrypted with KMS keys which can be used by anyone for decryption.

## Remediation

AWS: AWS Secrets Manager Secret - Remove the public access to the secret
