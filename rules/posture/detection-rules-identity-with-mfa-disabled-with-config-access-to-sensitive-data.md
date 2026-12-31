# Identity with MFA Disabled with Config Access to Sensitive Data
Sev: Medium
Type: Detection
Cat: DATA
Module: DSPM
Assets: AWS_IAM_USER; AZURE_ACTIVE_DIRECTORY_USER; GOOGLE_DOMAIN_USERS
Clouds: AWS; AZURE; GCP
GenFinding: no
Tactic: TA0001 (TA0001)
Tech: T1078 (T1078)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/identity-with-mfa-disabled-with-config-access-to-sensitive-data

## Description

Identifies user identities with multi-factor authentication (MFA) disabled that hold configuration permissions on assets containing sensitive data. Standing configuration access without MFA increases the impact of compromised credentials. MFA should be enabled and unnecessary access revoked.

## Remediation

Manual steps: AWS IAM User - Review and restrict the identity's access across sensitive data assets: Sign in to the AWS Management Console and open IAM. Review the policies and assignments that grant {entity} access to sensitive data assets. Revoke access that is not required, and replace remaining permissions with least-privilege policies limited to necessary actions and destinations. Validate that {entity} can access only the required sensitive data assets. Azure Active Directory User - Review and restrict the identity's access across sensitive data assets: Sign in to the Azure portal and locate the source identity {entity}. Review its role assignments across sensitive data assets. Revoke assignments that are not required, and replace remaining access with least-privilege roles scoped to necessary actions and destinations. Validate that {entity} can access only the required sensitive data assets. Google Domain Users - Review and restrict the identity's access across sensitive data assets: Sign in to the Google Cloud console and open IAM & Admin. Review the role bindings that grant {entity} access to sensitive data assets. Revoke bindings that are not required, and replace remaining access with least-privilege roles scoped to necessary actions and destinations. Validate that {entity} can access only the required sensitive data assets.
