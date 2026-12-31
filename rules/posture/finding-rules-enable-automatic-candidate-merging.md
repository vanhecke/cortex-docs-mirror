# Enable Automatic Candidate Merging
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002220
FType: Automatic Candidate Merging is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-automatic-candidate-merging

## Description

Automatically merges duplicate candidates when candidates apply to a job posting on an external career site. You use the Put Candidate web service to upload candidate information. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - Recruiting". Go to "Enable Automatic Candidate Merging" select the suitable option Click on "OK" button at the bottom
