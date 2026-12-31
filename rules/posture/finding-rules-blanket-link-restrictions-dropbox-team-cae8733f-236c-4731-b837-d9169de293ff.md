# Blanket link restrictions
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DROPBOX_TEAM
FID: 160000902
FType: Mass deletion is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/blanket-link-restrictions-dropbox-team-cae8733f-236c-4731-b837-d9169de293ff

## Description

By enabling this, only members of the folder will be able to access content via links. This overrides any link restrictions that individual team members may have set on the folder level. Recommended Value: Should be equal to [ Off ]

## Remediation

Remediation Instructions: Log into the dropbox application. Click on 'Admin console' menu from left menu bar. Click on 'Settings' menu from left menu bar. Click on 'Sharing' option under 'Content' section. Select suggested value for 'Blanket link restrictions' switch button. Click on 'Save' button.
