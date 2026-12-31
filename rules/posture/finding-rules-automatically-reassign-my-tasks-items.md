# Automatically Reassign My Tasks Items
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002228
FType: Automatically Reassign My Tasks Items is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/automatically-reassign-my-tasks-items

## Description

Enables Workday to automatically reassign My Tasks items awaiting action after you correct the supervisory organization on the Hire business process. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for "Edit Tenant Setup - HCM". Go to "Automatically Reassign My Tasks Items" select the suitable option Click on "OK" button at the bottom
