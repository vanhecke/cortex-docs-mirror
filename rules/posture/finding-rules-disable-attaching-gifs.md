# Disable attaching GIFs
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001959
FType: Attaching GIFs is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/disable-attaching-gifs

## Description

When you enable attaching GIFs, members will be able to select GIFs when composing messages in Slack. This feature is powered by Tenor, a third-party service. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From your desktop, click your organization name in the sidebar. Hover over Tools & settings, then click Organization settings. Click Settings on the left, then select Organization settings. Next to Attach a GIF, click Edit. Check the box next to Disable the GIF picker, then click Save.
