# Only allow apps from the Slack App Directory
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001939
FType: Only allow apps from the Slack App Directory is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/only-allow-apps-from-the-slack-app-directory

## Description

Authorized apps can only be allowed from the Slack App Directory to organization members. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Settings' from the left panel and click on the 'Organization policies' option. Click on the 'Apps' tab. Navigate to the 'Slack Marketplace Installations' section and click on the 'Add Policy button'. Select the suggested value for 'Require apps from Slack Marketplace' checkbox. Click on the 'Save Policy' button.
