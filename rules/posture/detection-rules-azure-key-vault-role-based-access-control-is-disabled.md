# Azure Key Vault Role Based Access control is disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_KEY_VAULT
Clouds: AZURE
FID: 60000969
FType: Azure Key Vault Role Based Access control is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-key-vault-role-based-access-control-is-disabled

## Description

Azure Key Vaults lacking Role-Based Access Control (RBAC) pose a significant security risk. Unauthorized access to sensitive data stored within these vaults is possible without proper access controls. Azure Key Vault's RBAC feature allows granular control over access to secrets, keys, and certificates. Disabling RBAC eliminates this crucial layer of security, leaving the vault vulnerable to various attacks, such as unauthorized data exfiltration or modification. Attackers could potentially exploit this misconfiguration to gain complete control over sensitive cryptographic material. The impact of this misconfiguration includes data breaches, compromised secrets, and disruption of services reliant on the compromised Key Vault. Implementing RBAC ensures only authorized users and services can access vault resources, aligning with the principle of least privilege and reducing the attack surface. To mitigate this risk, enable RBAC on all Azure Key Vaults and implement the principle of least privilege by assigning only necessary 'get', 'set', 'list', and 'delete' permissions to users and service principals. Regularly review and audit assigned roles to identify and revoke unnecessary access.

## Remediation

Manual steps: Azure Key Vault - Manual remediation steps: Note: Setting Azure RBAC permission model invalidates all access policies permissions. It can cause outages when equivalent Azure roles aren't assigned. Login to the Azure portal Select 'All services' > 'Key vaults' Select the reported Key vault Select 'Access configuration' under the 'Settings' section Select 'Azure role-based access control' under 'Permission model' and click 'Apply' at the bottom of the page Next assign a Role to grant access to the Key vault Select 'Access control (IAM)' from the left panel Open the 'Add role assignment' pane Select the appropriate role under 'Role' (e.g., 'Key Vault Contributor') Assign the role to a user, group, or application by searching for the name or ID under 'Select members' Click 'Review + Assign' to apply the changes
