# Dynamic resource sets
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: OKTA_INSTANCE
FID: 160000057
FType: Dynamic resource sets is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/dynamic-resource-sets

## Description

Admins can exclude resources from a resource set. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In the Admin Console, go to Settings > Features. All features that your organization is eligible for, based on your subscription, are listed. Select whether you want to auto-enroll your organisation in all future Early Access features. You'll receive an email when your organisation is auto-enrolled in an EA feature or if the auto-enrolment fails. Auto-enrollment also includes Early Access features with known limitations; do not immediately prompt you to view or accept these limitations. Verify any features that have dependencies or limitations; to enable certain features, you may need to remove any listed dependencies or restrictions. Click on the toggle button next to "Dynamic Resource Sets" to enable. Create a condition. The condition requires a resource. In the Admin Console, go to "Security Administrators". Go to the "Resources" tab. Select "Edit" > "Resource Set" > "Edit Resource Set" for a resource set with apps or groups, or create a new resource set by clicking on "Create". Click the pencil icon next to the resource; a dialog opens. Type the name of the resource that you want to exclude in the "Select Applications" field. Click "Apply". Click "Save".
