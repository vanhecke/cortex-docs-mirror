# Restrict Surveys to Domain
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: QUALTRICS_ORGANIZATION
FID: 160001695
FType: Surveys to Domain is not restricted
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/restrict-surveys-to-domain

## Description

This setting require participant to use their organization's ID in the survey URL. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Main menu' icon from the top left corner. Click on the 'Admin' option. Click on the 'Organization Settings' tab. Click on the 'General' option from the left panel. Navigate to 'General' section. Select a suggested value for the checkbox of 'Restrict surveys to domain'. Click on the 'Apply' button.
