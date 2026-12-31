# Incoming Internal Sharing Restrictions
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SYNCPLICITY_ORGANIZATION
FID: 160002840
FType: Incoming Internal Sharing Restrictions is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/incoming-internal-sharing-restrictions

## Description

This policy setting allows for the restriction of incoming internal folder sharing between groups within the company. Recommended Value: Should be equal to [ Internal sharing from specific group ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' in the top right corner. Click on 'Policies'. Click on the 'Policy Sets' tab. Click on the policy set name from the list. Expand the 'Security' section under policies. Click on 'Internal Sharing Restrictions' to expand. Navigate to the 'Incoming Internal Sharing Restrictions'. Select the suggested value from the options listed. Select any option from the drop-down. Enter the specific group name in the textbox. Enable the 'Enforce read-only (Reader) permissions on received folders' checkbox. Click on the 'Save' button.
