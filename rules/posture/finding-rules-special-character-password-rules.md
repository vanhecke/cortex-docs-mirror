# Special Character Password Rules
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002051
FType: Special Character Password Rules is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/special-character-password-rules

## Description

The setting is used to specify the number of special characters required for user passwords. Recommended Value: Greater than [ 0 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on 'Settings' and select 'Password Management' under the 'Users and Authentication' section. Under the 'Password Rules' section, enter the suggested value in the 'Special Character' field. Navigate to the bottom of the page and click on the 'Save' button to update the setting.
