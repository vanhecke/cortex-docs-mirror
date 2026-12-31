# System certificates have an adequate expiration date to minimize the risk of a compromised key
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: JAMF_PRO_INSTANCE; MICROSOFT_365_TENANT; MICROSOFT_TEAMS_TENANT; SERVICENOW_INSTANCE; WORKDAY_TENANT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/system-certificates-have-an-adequate-expiration-date-to-minimize-the-risk-of-a-compromised-key

## Description

To reduce the risk associated with a compromised private key, configure the validity period of the certificates used with your SaaS apps to the shortest period possible to limit the amount of time that a malicious user (such as a terminated administrator) can use the key for malicious purposes. As a best practice, configure the validity period for your certificates to 180 days or less.

## Remediation

Jamf Pro: JamfPro Instance - Please follow steps below to remediate violation for : 180 days before the MDM profile expires [ Computers] Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Edit misconfigured certificate templates ACL (ESC4), Please follow steps below to remediate violation for : Edit overly permissive Certificate Template with privileged EKU (Any purpose EKU or No EKU) (ESC2), Please follow steps below to remediate violation for : Edit misconfigured enrollment agent certificate template (ESC3), Please follow steps below to remediate violation for : Edit misconfigured certificate templates owner (ESC4) Microsoft Teams Tenant - Please follow steps below to remediate violation for : Maximum voicemail recording length (seconds) ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Verify Certificate Revocation, Please follow steps below to remediate violation for : Enforce OCSP Check on Network Error Workday: Workday Tenant - Please follow steps below to remediate violation for : Enable Signature KeyInfo Validation
