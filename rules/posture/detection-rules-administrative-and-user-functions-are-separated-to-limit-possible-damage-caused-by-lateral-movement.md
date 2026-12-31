# Administrative and user functions are separated to limit possible damage caused by lateral movement
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: DATABRICKS_ACCOUNT; MICROSOFT_365_TENANT; MULESOFT_ORGANIZATION; SERVICENOW_INSTANCE
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/administrative-and-user-functions-are-separated-to-limit-possible-damage-caused-by-lateral-movement

## Description

To limit any damage that an attacker can cause moving laterally through your apps, configure your apps such that the administrative functions are isolated from the user functions.

## Remediation

Databricks: Databricks Account - Please follow steps below to remediate violation for : Enable Admin Protection for "No Isolation Shared" Clusters Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Admins and agents can use the Zendesk Support mobile app, Please follow steps below to remediate violation for : Block Win32 API calls from Office macros, Please follow steps below to remediate violation for : Set default behavior for 'AutoRun' to 'Enabled: Do not execute any autorun commands' MuleSoft: Mulesoft Organization - Please follow steps below to remediate violation for : Authorization policy for connected apps ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Configure the mobile app to clear the copy/paste clipboard
