# Workflow publishing
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: NINTEX_TENANT
FID: 160002762
FType: Workflow publishing is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/workflow-publishing

## Description

This setting will determine which roles or groups can publish production workflows. Recommended Value: Should be equal to [ Designer and Developer ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Settings' tab at the top right corner. Click on 'Workflow settings' from the left panel. Navigate to the 'Workflow publishing' section. Select the suggested value for the 'Designer and Developer'. Click on the 'Save' button.
