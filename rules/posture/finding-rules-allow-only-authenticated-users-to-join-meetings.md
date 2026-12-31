# Allow only authenticated users to join meetings
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: RINGCENTRAL_ACCOUNT
FID: 160002783
FType: Allow only authenticated users to join meetings is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/allow-only-authenticated-users-to-join-meetings

## Description

This setting allows only authenticated users to join meetings so that the data and information are secured. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Meetings' in the menu bar. Click on 'Meeting Settings'. Navigate to the 'Security' section. Toggle the 'Allow only authenticated users to join meetings' to the suggested value. Select the required option from dropdown.
