# Remember password history
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: LOKALISE_ORGANIZATION
FID: 160002730
FType: Remember password history is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/remember-password-history

## Description

The setting prevents users from reusing previous passwords. Recommended Value: Should be one of these values: [ 3 passwords remembered ], [ 4 passwords remembered ], [ 5 passwords remembered ], [ 6 passwords remembered ], [ 7 passwords remembered ], [ 8 passwords remembered ], [ 9 passwords remembered ], [ 10 passwords remembered ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'profile icon' at the bottom left panel. Select the team. Click on 'Team settings' option. Click on 'Advanced Security' from the extended left panel. Navigate to the 'Secure password configuration' section. Select the checkbox next to 'Enable secure password configuration'. Select the checkbox next to 'Remember password history'. Select the suggested value for 'Remember password history' from the drop-down. Click on the 'Save' button.
