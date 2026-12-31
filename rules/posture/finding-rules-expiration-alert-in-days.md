# Expiration Alert In Days
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002054
FType: Expiration Alert In Days is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/expiration-alert-in-days

## Description

The setting is used user to set the expiration alert in days, user specifies the number of days before expiration that warnings appear. Recommended Value: At most [ 15 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on 'Settings' and select 'Password Management' under the 'Users and Authentication' section. Under the 'Expiration' section, enter the suggested value for the 'Expiration Alert In Days' field. Navigate to the bottom of the page and click on the 'Save' button to update the setting.
