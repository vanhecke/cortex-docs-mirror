# Azure user not restricted to create Microsoft Entra Security Group

ID: posture/detection-rules-azure-user-not-restricted-to-create-microsoft-entra-security-group
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Unrestricted creation of Microsoft Entra Security Groups allows non-administrators to manage access controls within the Azure environment. This misconfiguration exposes the organization to unauthorized access and privilege escalation. Azure's Microsoft Entra ID allows for managing security groups, controlling access to resources. If all users can create security groups, attackers with compromised accounts could establish new groups with elevated permissions, granting access to sensitive resources or modifying existing permissions. This enables lateral movement and data exfiltration. The impact of this misconfiguration is significant, potentially leading to data breaches, unauthorized access to sensitive resources, and compromised applications. Restricting group creation to administrators ensures only authorized personnel can manage access controls, minimizing the risk of unauthorized access. To mitigate this, implement role-based access control (RBAC) to limit 'Microsoft Entra Security Group creation' permissions to designated administrators only. Regularly review and audit assigned roles and permissions, ensuring only necessary access is granted. Monitor for any unusual security group creation activity from untrusted IP addresses.

## Response

Manual steps: Azure Active Directory Authorization Policy - Manual remediation steps: Log in to Azure Portal and search for 'Microsoft Entra ID' Select 'Microsoft Entra ID' Under 'Manage' select 'Groups' Under 'Settings' select 'General' Under 'Security Groups' section, set 'Users can create security groups in Azure portals, API or PowerShell' to No Select 'Save'
