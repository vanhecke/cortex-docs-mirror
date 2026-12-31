# Idle timeout
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: CELONIS_INSTANCE
FID: 160000754
FType: Idle timeout is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/idle-timeout-celonis-instance-1a44db69-318f-4d5e-9e46-fa02da575cb9

## Description

This setting will force user's to login again after being inactive for the set time. Recommended Value: At most [ 30 ]

## Remediation

Remediation Instructions: Log into the application. Navigate to and click on 'Admin & Settings' from the left panel. Click on the gear icon of 'Settings' from the extended left panel. Navigate to the 'Session Timeout Settings' section. Enable the toggle button next to 'Session Timeout Settings'. Enter the suggested value for the 'Idle timeout'. Click the 'Save' button.
