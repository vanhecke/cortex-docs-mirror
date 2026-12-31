# All inbound and outbound traffic to and from the app is monitored for unusual or unauthorized activity
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: DATABRICKS_ACCOUNT; MICROSOFT_365_TENANT; OKTA_INSTANCE; SERVICENOW_INSTANCE; ZOOM_ACCOUNT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/all-inbound-and-outbound-traffic-to-and-from-the-app-is-monitored-for-unusual-or-unauthorized

## Description

To ensure app security, you must monitor the users, services, ports accessing the app so that you can detect anomalous behavior and ensure that users only have access to app features that they require. Employ monitoring to detect unusual or unauthorized inbound or outbound activity.

## Remediation

Databricks: Databricks Account - Please follow steps below to remediate violation for : Network access Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Create an app discovery policy to identify new and trending cloud apps in your org, Please follow steps below to remediate violation for : Enable Gatekeeper in macOS Okta: Okta Instance - Please follow steps below to remediate violation for : Okta ThreatInsight Settings, Please follow steps below to remediate violation for : Workflows Execution Log Streaming ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Validate Remote Host Zoom: Zoom Account - Please follow steps below to remediate violation for : DSCP marking
