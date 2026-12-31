# User data retention
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: GOOGLE_ANALYTICS_ACCOUNT
FID: 160001200
FType: User data retention is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/user-data-retention

## Description

The Google Analytics Data Retention controls give you the ability to set the amount of time before user-level data stored by Google Analytics is automatically deleted from Analytics servers. Recommended Value: Should be equal to [ 14 months ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' from the bottom left. Select the Account from the 'All Accounts' dropdown. Select the property from the 'Property' dropdown. Click on 'Data collection and modification' from the 'Property settings'. Click on 'Data retention'. Select 'User data retention' dropdown as per the recommended option. Click on the 'Save' button.
