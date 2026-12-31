# Enable My Tasks Archive for Terminated Employees
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: WORKDAY_TENANT
FID: 160002207
FType: My Tasks Archive for Terminated Employees is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/enable-my-tasks-archive-for-terminated-employees

## Description

Select to enable terminated employees to view events on the Archive tab of their inbox. Recommended Value: Should be equal to [ false ]

## Remediation

Remediation Instructions: Log into the application. With the search bar in the top right corner, search for Edit Tenant Setup - Business Processes. Go to "Enable My Tasks Archive for Terminated Employees" select the suitable option Click on "OK" button at the bottom
