# Workflow Admin Role
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000064
FType: Workflow Admin Role is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/workflow-admin-role

## Description

Enables the assignment of a Workflows Administrator admin role, which requires the enablement of both the Workflows Access Control and the Workflows Provisioning features. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible for use, based on your subscription, are listed. Select whether you want to auto-enroll your organization in all future Early Access features. You'll receive an email when your organization is auto-enrolled in an EA feature or if the auto-enrollment fails. Auto-enrollment also includes Early Access features with known limitations and will not immediately prompt you to view or accept the limitations. Verify any features that have dependencies or limitations; to enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to Workflow Admin Role to enable.
