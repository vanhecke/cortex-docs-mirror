# Display the organization branding on notification and warning pages
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001407
FType: Display the organization branding on notification and warning pages is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/display-the-organization-branding-on-notification-and-warning-pages

## Description

This option shows your organization's branding on warning pages. Branding helps users identify legitimate warnings, because default Microsoft warning pages are often used by attackers. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log in to 'Microsoft Defender'. From the left panel, under 'Email & collaboration', select 'Policies & rules'. On the 'Policies & rules' page , select 'Threat policies'. On the 'Threat policies' page, under 'Policies' section select 'Safe Links' option. Click on the policy name from the list of policies. On the policy panel, scroll till the end of the 'Protection settings' section and click on 'Edit protection settings'. On the 'URL & click protection settings' panel, under the 'Click protection settings' section, under the 'Track user clicks' section, select suggested value for 'Display the organization branding on notification and warning pages'. Click on 'Save'.
