# Organization level: Allow sharing via embed
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001268
FType: Allow sharing via embed is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-allow-sharing-via-embed

## Description

Company Admins on the Enterprise plan can configure the ability to embed Miro boards in supported apps. With this setting turned on, users can embed their Miro boards even if public sharing is restricted in your organization or teams. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Navigate to the 'Sharing' section under Security settings. Scroll down to the 'Content' section. Toggle the 'Allow sharing via embed' option as per the suggested value.
