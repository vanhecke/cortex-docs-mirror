# Settings that prevent clicking on malicious buttons that attackers embed within opaque layers in the app are enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT; SALESFORCE_ORGANIZATION; SERVICENOW_INSTANCE; SHOPIFY_INSTANCE
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/settings-that-prevent-clicking-on-malicious-buttons-that-attackers-embed-within-opaque-layers-in

## Description

Attackers can use transparent/opaque layers to mislead users into clicking on a malicious button when in reality the user meant to click on a legitimate button. This type of attack, known as Clickjacking or UI redress attacks, redirect users to a malicious site or domain. Make sure you enable settings that protect against Clickjacking attacks. While these settings may block some app functionality, they are required for the best possible security posture.

## Remediation

Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Enable clickjack protection for non-Setup for Salesforce pages, Please follow steps below to remediate violation for : Enable clickjack protection for customer VisualForce pages with headers disabled, Please follow steps below to remediate violation for : Enable clickjack protection for Setup pages for Salesforce, Please follow steps below to remediate violation for : Block outdated ActiveX controls for Internet Explorer Salesforce: Salesforce Organization - Please follow steps below to remediate violation for : Enable clickjack protection for customer Visualforce pages with standard headers, Please follow steps below to remediate violation for : Enable clickjack protection for customer Visualforce pages with headers disabled, Please follow steps below to remediate violation for : Enable clickjack protection for Setup pages, Please follow steps below to remediate violation for : Enable clickjack protection for non-Setup Salesforce pages, Please follow steps below to remediate violation for : Referrer Policy Directive ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Enable URL Whitelist for Cross-Origin iframe Communication, Please follow steps below to remediate violation for : X-Frame-Options: SAMEORIGIN Shopify: Shopify Instance - Please follow steps below to remediate violation for : Published Embedded Apps, Please follow steps below to remediate violation for : Untrusted Developer Applications Installed
