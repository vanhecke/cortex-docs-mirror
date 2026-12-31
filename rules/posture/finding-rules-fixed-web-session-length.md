# Fixed web session length
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000931
FType: Fixed web session length is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/fixed-web-session-length

## Description

Allows admins to control the interval during which team members can be logged in to dropbox.com (for example, one week or one month).Web session control helps safeguard access to organization data by allowing admins to control how long team members can be logged into dropbox.com. Recommended Value: Should be one of these values: [ 1 day ], [ 1 week ], [ 2 weeks ], [ 1 month ], [ 3 months ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Web session control' option under 'Additional settings' section. Select suggested value for 'Fixed session length' dropdown. Click on 'Save' button.
