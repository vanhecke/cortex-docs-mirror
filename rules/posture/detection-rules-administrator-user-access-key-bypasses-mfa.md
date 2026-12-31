# Administrator User Access Key Bypasses MFA
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: CIEM
Assets: AWS_IAM_ACCESS_KEY; AWS_IAM_SERVICE_SPECIFIC_CREDENTIAL
Clouds: AWS
GenFinding: no
Tactic: TA0006 (TA0006)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/administrator-user-access-key-bypasses-mfa

## Description

Identifies administrator users with MFA enabled who have active access keys. Access keys provide programmatic access that completely bypasses Multi-Factor Authentication, allowing anyone with the key to authenticate as the user without an additional verification step. Since the user has administrative permissions, a compromised access key could grant an adversary full administrative control over the environment, rendering the MFA protection ineffective.

## Remediation

AWS: AWS IAM Access Key - Deactivate and delete the access key AWS IAM Service Specific Credential - Deactivate and delete the service-specific credential
