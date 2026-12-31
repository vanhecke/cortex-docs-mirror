# Security Contacts
Sev: Low
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT
FID: 160000238
FType: Security Contacts is not enabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/security-contacts

## Description

You can set primary and secondary email addresses to receive security notifications for your Datadog organization, keeping you informed about important account safety events and notifying the appropriate individuals promptly. Recommended Value: Should not be equal to [ ]

## Remediation

Remediation Instructions: Navigate to Organization settings, then click Safety Center. Click on configuration. For First time configuration click on add else click on edit to add more. Click Save.
