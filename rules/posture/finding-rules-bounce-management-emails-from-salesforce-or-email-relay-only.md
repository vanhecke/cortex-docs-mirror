# Bounce Management (Emails from Salesforce or Email Relay Only)
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000183
FType: Bounce Management (Emails from Salesforce or Email Relay Only) is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/bounce-management-emails-from-salesforce-or-email-relay-only

## Description

Configure the settings on this page to improve your organization’s email deliverability. Some settings apply to emails sent through Salesforce and emails sent through external accounts that you can connect to Salesforce. Other settings apply to emails sent through Salesforce or email relay. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: To enable Bounce Management: System administrator needs to navigate to Setup > Deliverability. Check the "Activate bounce management" checkbox
