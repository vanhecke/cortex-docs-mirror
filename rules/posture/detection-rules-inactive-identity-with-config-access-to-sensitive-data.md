# Inactive Identity with Config Access to Sensitive Data
Sev: Medium
Type: Detection
Cat: DATA
Module: DSPM
Assets: ACTIVE_DIRECTORY_SERVICE_PRINCIPAL_APP; AWS_IAM_ROLE; AWS_IAM_USER; AZURE_ACTIVE_DIRECTORY_USER; AZURE_MANAGED_IDENTITY_USER_ASSIGNED_IDENTITIES; GOOGLE_CLOUD_IAM_SERVICE_ACCOUNT; GOOGLE_DOMAIN_USERS
Clouds: AWS; AZURE; GCP
GenFinding: no
Tactic: TA0002 (TA0002)
Tech: T1651 (T1651)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/inactive-identity-with-config-access-to-sensitive-data

## Description

Identifies inactive identities that retain configuration permissions on assets containing sensitive data. The issue aggregates all matched sensitive destinations and configuration actions for each source identity. Dormant credentials attract less monitoring, and standing configuration access increases the impact if an identity is compromised. Unnecessary access should be revoked and the inactive identity disabled.

## Remediation

Manual steps: AWS IAM User, AWS IAM Role - Review and restrict the identity's access across sensitive data assets: Sign in to the AWS Management Console and open IAM. Review the policies and assignments that grant {entity} access to sensitive data assets. Revoke access that is not required, and replace remaining permissions with least-privilege policies limited to necessary actions and destinations. Validate that {entity} can access only the required sensitive data assets. Azure Active Directory User, Azure Managed Identity User Assigned Identities, Active Directory Service Principal App - Review and restrict the identity's access across sensitive data assets: Sign in to the Azure portal and locate the source identity {entity}. Review its role assignments across sensitive data assets. Revoke assignments that are not required, and replace remaining access with least-privilege roles scoped to necessary actions and destinations. Validate that {entity} can access only the required sensitive data assets. Google Domain Users, Google Cloud IAM Service Account - Review and restrict the identity's access across sensitive data assets: Sign in to the Google Cloud console and open IAM & Admin. Review the role bindings that grant {entity} access to sensitive data assets. Revoke bindings that are not required, and replace remaining access with least-privilege roles scoped to necessary actions and destinations. Validate that {entity} can access only the required sensitive data assets.
