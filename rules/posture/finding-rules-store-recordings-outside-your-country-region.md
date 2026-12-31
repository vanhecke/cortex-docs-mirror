# Store recordings outside your country/region
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT
FID: 160001457
FType: Store recordings outside your country/region is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/store-recordings-outside-your-country-region

## Description

If you want to store meeting recordings outside of your country/region, turn on both this setting and Meeting recording. This setting isn't applicable to recordings stored in OneDrive or SharePoint. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the Microsoft Teams Admin portal (https://admin.teams.microsoft.com). Expand 'Meetings' from left panel. Click on 'Meeting Policies'. Click on 'Global (Org-wide default)' policy name. Navigate to 'Recording & transcription' section. Toggle the 'Store recordings outside of your country or region' to suggested value. Click on 'Save' button.
