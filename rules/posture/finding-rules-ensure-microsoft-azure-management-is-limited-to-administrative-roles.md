# Ensure 'Microsoft Azure Management' is limited to administrative roles
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000281
FType: Microsoft Azure Management' is limited to administrative roles is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-microsoft-azure-management-is-limited-to-administrative-roles

## Description

Limit access to 'Microsoft Azure Management' to users with administrative roles to minimize the risk of unauthorized changes or malicious activities within your Azure environment. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To enable Microsoft Azure Management restrictions: Navigate to the Microsoft Entra ID admin center https://entra.microsoft.com. Click expand Protection > Conditional Access select Policies. Click New Policy and then name the policy. Select Users > Include > All Users Select Users > Exclude > Directory roles and select only administrative roles (See below). Select Cloud apps or actions > Select apps > Select then click the box next to Microsoft Azure Management. Click Select. Select Grant > Block access and click Select. Ensure Enable Policy is On then click Create. WARNING: Exclude Global Administrator at a minimum to avoid being locked out. Report-only is a good option to use when testing any Conditional Access policy for the first time. Below is an example list of Administrator roles that could be excluded: Application administrator Authentication administrator Billing administrator Cloud application administrator Conditional Access administrator Exchange administrator Global administrator Global reader Helpdesk administrator Password administrator Privileged authentication administrator Privileged role administrator Security administrator SharePoint administrator User administrator Default Value: No - Non-administrators can access the Microsoft Entra ID administration portal.
