# Password History Count
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002056
FType: Password History Count is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/password-history-count

## Description

The setting is used the user to specify the Password History Count field, i.e. specify the number of previous passwords that may not be reused. Recommended Value: At least [ 3 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on 'Settings' and select 'Password Management' under the 'Users and Authentication' section. Under the 'History' section, enter the value for the 'Password History Count' field. Navigate to the bottom of the page and click on the 'Save' button to update the setting.
