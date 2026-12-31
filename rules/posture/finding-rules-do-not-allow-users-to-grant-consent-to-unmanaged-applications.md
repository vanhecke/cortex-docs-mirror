# Do not allow users to grant consent to unmanaged applications
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000259
FType: Do not allow users to grant consent to unmanaged applications is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/do-not-allow-users-to-grant-consent-to-unmanaged-applications

## Description

Tighten the security of your services by regulating the access of third-party integrated apps. Only allow access to necessary apps that support robust security controls. Third-party applications are not created by Microsoft so there is a possibility they could be used for malicious purposes like exfiltrating data from your tenancy. Attackers can maintain persistent access to your services through these integrated apps without relying on compromised accounts. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to the Microsoft Entra Admin Center and expand Users from the side navigation pane. Select User settings Under Default user role permissions toggle the Users can register applications radio button to no. Click Save at the bottom of the page.
