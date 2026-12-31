# Outgoing Internal Sharing Restrictions
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002839
FType: Outgoing Internal Sharing Restrictions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/outgoing-internal-sharing-restrictions

## Description

This policy setting allows for the restriction of outgoing internal folder sharing between groups within the company. Recommended Value: Should be equal to [ Internal sharing to specific groups ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Security' section under policies. Click on the 'Internal Sharing Restrictions' to expand. Navigate to the 'Outgoing Internal Sharing Restrictions'. Select the suggested value from the options listed. Select any option from the drop-down. Enter the specific group name in the textbox. Click on the 'Save' button.
