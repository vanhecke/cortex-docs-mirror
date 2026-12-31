# Azure subscriptions with custom roles are overly permissive
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_ROLE_DEFINITION
Clouds: AZURE
FID: 60000385
FType: Azure subscriptions with custom roles are overly permissive
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-subscriptions-with-custom-roles-are-overly-permissive

## Description

Overly permissive custom roles in Azure subscriptions pose a significant security risk, allowing unauthorized access and potential data breaches. These roles, if not properly configured, grant excessive privileges beyond what's necessary for legitimate operations. Azure's role-based access control (RBAC) allows creating custom roles, but misconfiguration can grant 'Owner' or other highly privileged roles to users or groups unnecessarily. Attackers exploiting this could gain complete control over resources, leading to data exfiltration, unauthorized modifications, or service disruptions. The impact of this misconfiguration includes data loss, system compromise, and regulatory non-compliance. Following the principle of least privilege ensures that only the minimum necessary permissions are granted, minimizing the impact of potential compromises. This strengthens the overall security posture by limiting the blast radius of any successful attack. To mitigate this, regularly review and audit all custom roles. Ensure that each role only includes the absolute minimum required 'permissions' for its intended function. Regularly review user and group assignments to identify and remove any unnecessary permissions. Implement a robust change management process for all role modifications.

## Remediation

Manual steps: Azure Role Definition - Manual remediation steps: Check the usage of the role identified. Verify impact caused by Updating/deleting the role. Then follow below URL for updating or deleting custom role: https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles-portal#update-a-custom-role
