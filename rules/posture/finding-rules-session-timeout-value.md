# Session timeout value
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160002930
FType: Session Timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/session-timeout-value

## Description

Timeout value before the session expires. Recommended Value: Should be equal to [ 15 Minutes ]

## Remediation

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. In the 'Session Timeout' section select a suggested value from the 'Timeout Value' drop down. Click 'save' at the bottom of the page. Note: To override suggested value, enter one of these valid values: 'FifteenMinutes', 'ThirtyMinutes', 'SixtyMinutes', 'TwoHours', 'FourHours', 'EightHours', 'TwelveHours', 'TwentyFourHours'
