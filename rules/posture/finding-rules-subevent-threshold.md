# Subevent Threshold
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002208
FType: Subevent Threshold is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/subevent-threshold

## Description

If the number of subevents is below this threshold, Workday initiates automatic error collection and displays the process history of the event. Recommended Value: At least [ 1000 ]

## Remediation

Remediation Instructions: Log into the application. From the search bar in the top right corner, search for Edit Tenant Setup - Business Processes. Go to "Subevent Threshold" and select the suggested value. Click the "OK" button at the bottom.
