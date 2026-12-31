# Hide Management and Job Levels
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002226
FType: Hide Management and Job Levels is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/hide-management-and-job-levels

## Description

Hides the level number in job and management level hierarchies everywhere they display. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - HCM". Go to "Hide Management and Job Levels" select the suitable option Click on "OK" button at the bottom
