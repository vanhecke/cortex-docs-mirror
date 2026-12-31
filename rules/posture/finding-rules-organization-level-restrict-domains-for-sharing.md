# Organization level: Restrict domains for sharing
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001250
FType: Restrict domains for sharing is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-restrict-domains-for-sharing

## Description

This setting allows the management of boards, and projects can be shared outside the organization's domain. If users restrict sharing outside the allowed domains, Company users will only be able to share their boards with members from those domains. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Scroll down to the 'Sharing' section under Security settings. Navigate to the 'Restrict Domains for Sharing' section. Enter the domains you want to allow for sharing, separating multiple domains with commas (e.g., example.com, anotherdomain.com). Toggle the 'Restrict domains for sharing' option as per the suggested value.
