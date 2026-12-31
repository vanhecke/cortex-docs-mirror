# Regulate cloud app access to sensitive data
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000314
FType: Regulate cloud app access to sensitive data is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/regulate-cloud-app-access-to-sensitive-data

## Description

Regulate cloud app access to sensitive data, Enhances security by controlling access to sensitive data from cloud apps. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: In app governance, open the predefined policy "Access to sensitive data" and activate it. You can edit the predefined policy to specify an action and add exceptions.
