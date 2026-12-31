# Enable Advancing Unassigned Tasks
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002211
FType: Advancing Unassigned Tasks is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-advancing-unassigned-tasks

## Description

Select to advance unassigned business process tasks to the next step or to completion. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit Tenant Setup - Business Processes. Go to "Enable Advancing Unassigned Tasks" select the suitable option Click on "OK" button at the bottom
