# Session Expiration
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: COUCHBASE_ORGANIZATION
FID: 160000870
FType: Session Expiration is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/session-expiration

## Description

This Setting help to control how long a user can be idle before they're prompted to sign in again when they access Couchbase Capella on the web. Recommended Value: Should be one of these values: [ 5 minutes ], [ 15 minutes ], [ 30 minutes ]

## Remediation

Remediation Instructions: Log into the application. Click on the profile icon in the upper right corner. Click on 'Organizations'. Click on the 'Organization name'. Click on the 'Settings' tab. Click on 'Session Expiration' in the left side panel under the 'Security' section. Set 'Time to expire' as per the suggested value. Click on the 'Save' button.
