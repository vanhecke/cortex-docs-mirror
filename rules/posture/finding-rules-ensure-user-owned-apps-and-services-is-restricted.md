# Ensure 'User owned apps and services' is restricted
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000313
FType: User owned apps and services' is restricted is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-user-owned-apps-and-services-is-restricted

## Description

Ensure 'User owned apps and services' is restricted, Improves security by limiting user-owned apps and services that can interact with the O365 application. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To prohibit users installing Office Store add-ins and starting 365 trials: Navigate to Microsoft 365 admin center https://admin.microsoft.com. Click to expand Settings Select Org settings. Under Services select User owned apps and services. Uncheck Let users access the Office Store and Let users start trials on behalf of your organization. Click Save. Note - Due to temporary limitations, only "Let users access the Office Store" will be taken into account in scoring this control. It is suggested to uncheck both settings for the sake of better posture.
