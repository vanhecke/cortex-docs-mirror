# Reset on new user activity
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: GOOGLE_ANALYTICS_ACCOUNT
FID: 160001197
FType: Reset on new user activity is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/reset-on-new-user-activity

## Description

Turn this option ON to reset the retention period of the user identifier with each new event from that user (thus setting the expiration date to current time plus retention period). If you do not want the retention period for a user identifier reset based on that user's activity, turn this option OFF. Data associated with the user identifier will be deleted automatically after the retention period. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on 'Admin' from the bottom left. Select the Account from the 'All Accounts' dropdown. Select the property from the 'Property' dropdown. Click on 'Data collection and modification' from the 'Property settings'. Click on 'Data retention'. Toggle the 'Reset on new user activity' button as per the recommended option. Click on the 'Save' button.
