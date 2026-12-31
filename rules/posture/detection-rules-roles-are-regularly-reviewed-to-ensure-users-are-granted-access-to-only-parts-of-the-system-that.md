# Roles are regularly reviewed to ensure users are granted access to only parts of the system that are necessary
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT; MICROSOFT_365_TENANT; MICROSOFT_TEAMS_TENANT; SERVICENOW_INSTANCE
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/roles-are-regularly-reviewed-to-ensure-users-are-granted-access-to-only-parts-of-the-system-that

## Description

A role defines the type of system access that is available to the users assigned to the role. Because a role may be assigned to many users, it is important to ensure that the role is only providing access to those areas of the product that are necessary for the role users to perform their job functions. By evaluating your roles regularly you can limit the risk of data leaks or misuse of your systems.

## Remediation

DataDog: Datadog Tenant - Please follow steps below to remediate violation for : Default Permissions, Please follow steps below to remediate violation for : Rolemapping Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Enable Contextual Security: Role Management plugin for ServiceNow Microsoft Teams Tenant - Please follow steps below to remediate violation for : Chat permissions role ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Deny Unauthorized Access to Request Items
