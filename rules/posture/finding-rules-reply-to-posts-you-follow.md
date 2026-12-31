# Reply to posts you follow
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000222
FType: Reply to posts you follow is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/reply-to-posts-you-follow

## Description

Allows users to reply to Slack messages in threads of posts they follow; part of general Slack threading features enabled by the integration. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Navigate to APM. Select sensitive-data-scanner. Click on Organization settings and change it to Personal settings. Click on Preferences, scroll to the bottom. In the Email me the following Notifications section click on the check box to enable the option.
