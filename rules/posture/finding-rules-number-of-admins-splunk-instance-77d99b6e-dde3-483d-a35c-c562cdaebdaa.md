# Number of Admins
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160001231
FType: Number of Account Admins is not reviewed
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/number-of-admins-splunk-instance-77d99b6e-dde3-483d-a35c-c562cdaebdaa

## Description

This setting is used the user to view/manage the admins in the application. Recommended Value: At most [ 5 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on the Settings and select 'Users' under 'Users and Authentication'. Click on the user you need to edit. On the 'Edit User' pop-up, for the 'Assign roles' setting, remove the admin role. Click on the 'Save' button.
