# Restricted or confidential data transmissions are protected from replay attacks or other types of misdirect techniques
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT; SERVICENOW_INSTANCE; SNOWFLAKE_ACCOUNT; ZOOM_ACCOUNT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/restricted-or-confidential-data-transmissions-are-protected-from-replay-attacks-or-other-types

## Description

Restricted and confidential app data in transit must be protected from all types of replay attacks and techniques that hackers use to eavesdrop on or intercept data transmissions and then fraudulently delaying, altering, misrouting, duplicating, or replaying it to coax a user fall into a trap. To prevent these types of attacks, your sensitive data in transit should be encrypted.

## Remediation

Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Reduce lateral movement path risk to sensitive entities ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Enforce Device Encryption and Passcode Requirements Snowflake: Snowflake Account - Please follow steps below to remediate violation for : Periodic Data Rekeying Zoom: Zoom Account - Please follow steps below to remediate violation for : Allow users to send data to third-party archiving service, Please follow steps below to remediate violation for : Specify how long your messages sent in your personal channel are saved on local devices
