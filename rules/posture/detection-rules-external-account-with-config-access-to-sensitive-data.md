# External Account with Config Access to Sensitive Data
Sev: Medium
Type: Detection
Cat: DATA
Module: DSPM
Assets: ACTIVE_DIRECTORY_SERVICE_PRINCIPAL_APP; AWS_IAM_ROLE; AZURE_MANAGED_IDENTITY_USER_ASSIGNED_IDENTITIES; GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT
Clouds: AWS; AZURE; GCP
GenFinding: no
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/external-account-with-config-access-to-sensitive-data

## Description

Identifies roles and service accounts that external accounts can assume or impersonate, and that hold Config access to sensitive data. Anyone who uses the role gets its permissions, so the external account effectively has Config access to the data. External identities are governed outside the organization and their standing access increases the likelihood and impact of sensitive-data exposure. Restrict the access to documented business need.

## Remediation

Manual steps: AWS IAM Role - Review and restrict the identity's access across sensitive data assets: Sign in to the AWS Management Console and open IAM. Review the policies and assignments that grant {entity} access to sensitive data assets. Revoke access that is not required, and replace remaining permissions with least-privilege policies limited to necessary actions and destinations. Validate that {entity} can access only the required sensitive data assets. Azure Managed Identity User Assigned Identities, Active Directory Service Principal App - Review and restrict the identity's access across sensitive data assets: Sign in to the Azure portal and locate the source identity {entity}. Review its role assignments across sensitive data assets. Revoke assignments that are not required, and replace remaining access with least-privilege roles scoped to necessary actions and destinations. Validate that {entity} can access only the required sensitive data assets. Google Cloud IAM Service Account - Review and restrict the identity's access across sensitive data assets: Sign in to the Google Cloud console and open IAM & Admin. Review the role bindings that grant {entity} access to sensitive data assets. Revoke bindings that are not required, and replace remaining access with least-privilege roles scoped to necessary actions and destinations. Validate that {entity} can access only the required sensitive data assets.
