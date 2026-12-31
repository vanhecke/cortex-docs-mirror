# Slack Connect: Adjust banner visibility on Enterprise Grid
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001971
FType: Adjust banner visibility on Enterprise Grid is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/slack-connect-adjust-banner-visibility-on-enterprise-grid

## Description

Org Owners and Org Admins can adjust the banner to be more visible to help their members distinguish between internal conversations and conversations with external people. Recommended Value: Should be equal to [ High ]

## Remediation

Remediation Instructions: Click your organization name in the sidebar. Hover over Tools & settings, then click Organization settings. Click Slack Connect in the sidebar, then select Settings. Next to "Visibility of external organizations in conversations", select Edit. Choose a visibility option, then click Save.
