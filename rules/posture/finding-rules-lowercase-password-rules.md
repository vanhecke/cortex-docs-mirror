# Lowercase Password Rules
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002049
FType: Lowercase Password Rules is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/lowercase-password-rules

## Description

The setting is used to set the minimum number of lowercase letters required in a password. Recommended Value: Greater than [ 0 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on 'Settings' and select 'Password Management' under the 'Users and Authentication Section'. Under the 'Password Rules' section, enter the suggested value for the 'Lowercase' field. Navigate to the bottom of the page and click on the 'Save' button to update the setting.
