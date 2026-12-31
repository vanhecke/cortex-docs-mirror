# Excluded Users from Policy
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: ZOHO_ONE_ORGANIZATION
FID: 160002938
FType: Excluded Users from Policy is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/excluded-users-from-policy

## Description

The default policy will apply to all users in the organization unless they have a higher-priority policy. Recommended Value: Should be equal to [ 0 ]

## Remediation

Remediation Instructions: Log into the application. Click on the gear icon of the 'Configure Settings' in the upper right corner. Click on 'Security' from the extended left panel. Click on 'Getting started' under the 'Security Policies' tab. Click on 'Default Policy' and the side dashboard will open. Click on '+' icon to add users to be exempt from this policy. Enter the suggested value in the 'Select Users' textbox. Click on the 'Exclude' button.
