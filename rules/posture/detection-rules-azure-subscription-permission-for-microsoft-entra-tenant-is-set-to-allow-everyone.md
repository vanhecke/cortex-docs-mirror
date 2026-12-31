# Azure subscription permission for Microsoft Entra tenant is set to 'Allow everyone'
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBSCRIPTION_TENANT_POLICY
Clouds: AZURE
FID: 60000970
FType: Azure subscription permission for Microsoft Entra tenant is set to 'Allow everyone'
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-subscription-permission-for-microsoft-entra-tenant-is-set-to-allow-everyone

## Description

Unrestricted Azure subscription access to the Microsoft Entra tenant allows any user to add or remove subscriptions, creating a significant security risk. This misconfiguration enables unauthorized access and potential data breaches. The 'Subscription entering Microsoft Entra tenant' and 'Subscription leaving Microsoft Entra tenant' settings within Azure govern the ability of subscriptions to join or leave the Microsoft Entra tenant. Leaving these settings at 'Allow everyone' bypasses access controls, potentially allowing malicious actors to add compromised subscriptions, exfiltrating data or deploying malware. The impact of this misconfiguration is the potential for unauthorized access to Azure resources associated with added subscriptions. Restricting access ensures only authorized subscriptions can interact with the tenant, thus mitigating the risk of data breaches and unauthorized resource manipulation. A strong security posture mandates careful control over subscription lifecycle management. To remediate, configure both 'Subscription entering Microsoft Entra tenant' and 'Subscription leaving Microsoft Entra tenant' permissions to 'Permit no one'. Then, explicitly grant these permissions only to authorized users or service principals through role-based access control (RBAC), ensuring a least-privilege model for managing tenant subscription access.

## Remediation

To configure policy settings to control the movement of Azure subscriptions from and into Microsoft Entra tenant follow the below URL: https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/manage-azure-subscription-policy#setting-subscription-policy
