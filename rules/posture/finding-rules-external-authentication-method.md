# External Authentication Method
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SPLUNK_INSTANCE
FID: 160002067
FType: External Authentication Method is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/external-authentication-method

## Description

The setting is used to support external authentication for the application. Recommended Value: Should not be equal to [ None ]

## Remediation

Remediation Instructions: Log into the application. Navigate to 'Settings' on the top right of the dashboard. Click on the 'Settings' and select 'Authentication method' under the 'Users and Authentication' section. Under 'External Authentication Method', select the suggested option as per the requirement.
