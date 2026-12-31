# Audit records are retained for enough time so that they can be revisited if necessary
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: CISCO_DUO_INSTANCE; DATADOG_TENANT; JAMF_PRO_INSTANCE; SNOWFLAKE_ACCOUNT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/audit-records-are-retained-for-enough-time-so-that-they-can-be-revisited-if-necessary

## Description

Because some security incidents occur over a long time span it is important that you retain audit records for a minimum of 90 days.

## Remediation

Cisco Duo: Cisco Duo Instance - Please follow steps below to remediate violation for : Log retention DataDog: Datadog Tenant - Please follow steps below to remediate violation for : Change Retention Period Jamf Pro: JamfPro Instance - Please follow steps below to remediate violation for : Clear policy logs on computers Snowflake: Snowflake Account - Please follow steps below to remediate violation for : Data Retention Time In Days, Please follow steps below to remediate violation for : Minimum Data Retention Time In Days
