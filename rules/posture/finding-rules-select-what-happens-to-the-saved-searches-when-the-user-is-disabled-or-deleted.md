# Select what happens to the saved searches when the user is disabled or deleted
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE
FID: 160002570
FType: Select what happens to the saved searches when the user is disabled or deleted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/select-what-happens-to-the-saved-searches-when-the-user-is-disabled-or-deleted

## Description

If this setting is enabled, any user who is disabled or deleted will trigger an action on their saved searches. Recommended Value: Should be equal to [ Remove public links (includes BI links) for all saved searches where the user is an owner, regardless of whether they are shared with someone. For the shared ones, transfer ownership to the first user that the filter is shared with ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'Select what happens to the saved searches when the user is disabled or deleted' section. Toggle or select the 'Select what happens to the saved searches when the user is disabled or deleted' to the suggested value.
