# Azure Guest User Invite not restricted to users with specific admin role
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_ACTIVE_DIRECTORY_AUTHORIZATION_POLICY
Clouds: AZURE
FID: 60000986
FType: Azure Guest User Invite not restricted to users with specific admin role
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-guest-user-invite-not-restricted-to-users-with-specific-admin-role

## Description

Unrestricted guest user invitations in Azure Active Directory allow any user to invite external guests, bypassing access controls and increasing the risk of unauthorized access. This misconfiguration exposes the organization to potential data breaches and compromises. Azure Active Directory's guest user invitation feature allows organizations to collaborate with external users. However, failing to restrict invitations to specific administrative roles creates a significant security risk. Untrusted users could invite malicious actors, granting them access to sensitive data and resources. This lack of control could lead to lateral movement within the organization's environment, resulting in a full-blown security breach. The impact of this misconfiguration could range from data exfiltration to complete account takeover. Restricting invitations to specific admin roles ensures only authorized personnel can invite guests, thereby minimizing the attack surface and maintaining control over access. This best practice enhances the security posture and reduces the risk of unauthorized access. To mitigate this, configure Azure Active Directory to restrict guest user invitations to users with specific administrative roles, such as 'Global Administrator' or 'User Administrator'. Regularly review and update the list of authorized users. Implement robust monitoring and alerting to detect suspicious guest user invitations.

## Remediation

Manual steps: Azure Active Directory Authorization Policy - Manual remediation steps: Log in to Azure Portal and search for 'Microsoft Entra ID' Select 'Microsoft Entra ID' Under 'Manage' select 'External Identities' Select 'External collaboration settings' Under 'Guest invite settings' section, select "Only users assigned to specific admin roles can invite guest users" Select 'Save'
