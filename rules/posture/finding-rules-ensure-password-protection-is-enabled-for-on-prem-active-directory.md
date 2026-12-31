# Ensure password protection is enabled for on-prem Active Directory
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000284
FType: Password protection is enabled for on-prem Active Directory is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-password-protection-is-enabled-for-on-prem-active-directory

## Description

Ensure that password protection, such as complexity requirements and account lockout policies, is enabled for your on-premises Active Directory to strengthen user authentication and protect against brute force attacks or unauthorized access attempts. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To setup Microsoft Entra ID Password Protection, use the following steps: Download and install the Microsoft Entra ID Password Proxies and DC Agents from the following location: https://www.microsoft.com/download/details.aspx?id=57071 After the installation is complete, login to https://admin.microsoft.com as a Global Administrator. Go to Admin centers and click on Microsoft Entra ID. Select Microsoft Entra ID then Security on the left side navigation followed by Authentication methods. Select Password protection and toggle Enable password protection on Windows Server Active Directory to Yes and Mode to Enforced Click Save at the top of the right pane.
