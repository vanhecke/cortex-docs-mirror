# IBM Cloud user with IAM policies provide administrative privileges for Secrets Manager service
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_POLICY; IBM_IAM_USER
Clouds: IBM_CLOUD
FID: 60000792
FType: IBM Cloud user with IAM policies provide administrative privileges for Secrets Manager service
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-user-with-iam-policies-provide-administrative-privileges-for-secrets-manager-service

## Description

Users holding the 'Administrator' role for the Secrets Manager service can read, rotate, and destroy the secrets that other systems in the account depend on. An access policy that grants a user 'Administrator' on Secrets Manager without narrowing the scope to a resource group, secret group, or service instance turns one person's sign-in into access to all of them. User accounts are reached through credentials that can be phished, reused across sites, or left active after someone changes role, so the secret store is only as protected as the weakest authentication path into that account. Secrets Manager sits at the root of the credential hierarchy, so its compromise cascades. An attacker who reads its contents inherits every identity those secrets represent, and one who deletes or rotates them can break authentication across unrelated services at once, turning a confidentiality breach into an availability incident. Assign users the least privileged role that supports their work, using a reader role limited to the specific secret group they need in place of 'Administrator', and scope each policy to a single instance or resource group. Grant elevated access through a group whose membership is reviewed on a fixed cadence, enforce multifactor authentication, and remove policies promptly when a user changes role or leaves.

## Remediation

Manual steps: IBM IAM User, IBM IAM Policy - Manual remediation steps: Log in to the IBM Cloud console. In the IBM Cloud console, click 'Manage' on the title bar > 'Access (IAM)', click on 'Users' in the left panel. Select the user which is reported and you want to edit access for. Go to 'Access' tab and under the 'Access policies' section> Click on three dots on the right corner of a row for the policy which is having Administrator permission on 'Secrets Manager' service. Click on Remove OR Edit to assign limited permission to the policy. Review the policy details that you're about to Edit/Remove, and confirm by clicking Save/Remove.
