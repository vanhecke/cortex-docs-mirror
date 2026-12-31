# Minimum Password Characters
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002047
FType: Minimum Password Characters is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/minimum-password-characters-splunk-instance-80417fe8-13fe-4783-9d31-2f07056e554e

## Description

This setting is is used to set the minimum password Character. Recommended Value: Greater than [ 8 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on 'Settings' and select 'Password Management' under the 'Users and Authentication' section. Under the 'Password Rules' section, enter the suggested value for the 'Minimum Characters' field. Navigate to the bottom of the page and click on the 'Save' button to update the setting.
