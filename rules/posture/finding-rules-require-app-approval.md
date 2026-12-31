# Require App Approval
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001938
FType: App Approval is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/require-app-approval

## Description

By enabling this setting app approval to pre-approve or restrict certain apps for their workspace can be managed. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Settings' from the left panel and click on the 'Organization policies' option. Click on the 'Apps' tab. Navigate to 'App management' and click on the 'Add Policy button'. Select the suggested value for 'Require App Approval' checkbox. Select any option from drop-down if 'People who can manage Sign in with Slack restrictions:'. Click on the 'Save Policy' button.
