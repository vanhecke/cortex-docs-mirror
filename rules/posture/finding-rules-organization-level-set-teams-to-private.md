# Organization level: Set teams to private
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MIRO_ORGANIZATION
FID: 160001262
FType: Set teams to private is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/organization-level-set-teams-to-private

## Description

Team privacy is a company-level functionality that sets the visibility of both teams and users. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' from the top right corner. Click on the 'Admin Console' menu. In the Admin panel, click on 'Security' from the left-hand menu. Navigate to the 'Sharing' section under Security settings. Scroll down to the 'Team privacy' section. Toggle the 'Set teams to private' option as per the suggested value.
