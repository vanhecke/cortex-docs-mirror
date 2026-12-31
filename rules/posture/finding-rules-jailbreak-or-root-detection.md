# Jailbreak or Root Detection
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001937
FType: Jailbreak or Root Detection is not blocked
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/jailbreak-or-root-detection

## Description

When this setting is enabled, members will be blocked from accessing any workspaces in their org if their device appears to be jailbroken or rooted. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Manage Organization' in the top right corner. Click on 'Security' from the left panel and click on 'Security settings'. Navigate to the 'Device setting' section. Navigate to 'Jailbreak or Root Detection'. Click the 'Enable' button.
