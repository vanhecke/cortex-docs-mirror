# Enable Per User Concurrent Sessions Limit
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SUMOLOGIC_INSTANCE
FID: 160002090
FType: Per User Concurrent Sessions Limit is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-per-user-concurrent-sessions-limit

## Description

The number of interactive, UI based, sessions an individual user can have open and active per Sumo Logic account. Recommended Value: Should be equal to [ 1 ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Administration' from the left panel. Click on 'Security' under 'Administration'. Navigate to the 'Policies' tab. Set the suggested value for 'Enable Per User Concurrent Sessions Limit' checkbox under the 'Per User Concurrent Sessions Limit' section.
