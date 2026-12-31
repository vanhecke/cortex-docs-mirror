# Expiration Period for Sign Requests
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DOCHUB_ORGANIZATION
FID: 160002616
FType: Expiration Period for Sign Requests is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/expiration-period-for-sign-requests

## Description

This setting is used to set expiry (in days) after a certain period. No additional changes can be made after expiration. Recommended Value: At most [ 30 ]

## Remediation

Remediation Instructions: Log into the application. Select your organization under 'ORGANIZATIONS' section from left panel. Click on 'Settings' from the left panel. Click on 'Sign Requests' from the left menu. Navigate to the 'Expiration'. Select the suggested value from the 'Expiration Period' dropdown. Click the 'Save' button.
