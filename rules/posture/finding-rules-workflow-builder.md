# Workflow Builder
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SLACK_ORGANIZATION
FID: 160001958
FType: Workflow Builder is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/workflow-builder

## Description

When you disable Workflow Builder, members can't create new workflows. Workflows that are currently running will still be available for members to use and for creators to update. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: From your desktop, click your organization name in the sidebar. Hover over Tools & settings, then click Organization settings. Click Settings on the left, then select Organization settings. Click Disable next to Workflow Builder. Click Disable button to finish.
