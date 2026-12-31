# Workflows Execution Log Streaming
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000080
FType: Workflows Execution Log Streaming is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/workflows-execution-log-streaming

## Description

Enables the streaming of workflow execution logs to a downstream endpoint chosen by the customer. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible to use, based on your subscription, are listed. Select whether you want to auto-enroll your organization in all future Early Access features. You'll receive an email when your organization is auto-enrolled in an EA feature, or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations; and do not immediately prompt you to view or accept these limitations. Verify any features that have dependencies or limitations. To enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to Workflows/Execution Log Streaming to enable.
