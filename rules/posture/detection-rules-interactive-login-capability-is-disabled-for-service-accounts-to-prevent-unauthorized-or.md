# Interactive login capability is disabled for service accounts to prevent unauthorized or malicious access
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: DATADOG_TENANT; JAMF_PRO_INSTANCE; MICROSOFT_365_TENANT; MICROSOFT_OUTLOOK_TENANT; SERVICENOW_INSTANCE; WORKDAY_TENANT; ZOOM_ACCOUNT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/interactive-login-capability-is-disabled-for-service-accounts-to-prevent-unauthorized-or

## Description

Service accounts enable programmatic access to your apps so that you can automate things like integrations with other applications or network services and they are often created automatically when the system is provisioned. Service accounts also often have elevated privileges, which attackers know and will exploit give the opportunity. One way to prevent malicious actors from attacking via a service account is to configure your apps to deny interactive logons.

## Remediation

DataDog: Datadog Tenant - Please follow steps below to remediate violation for : Select user’s login methods: Password/google Jamf Pro: JamfPro Instance - Please follow steps below to remediate violation for : Ensure SSH is enabled Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Disable Print spooler service on domain controllers, Please follow steps below to remediate violation for : Enable script request authorization for ServiceNow, Please follow steps below to remediate violation for : Set client-callable script includes to private for ServiceNow, Please follow steps below to remediate violation for : Fix unquoted service path for Windows services, Please follow steps below to remediate violation for : Change service executable path to a common protected location Microsoft Outlook Tenant - Please follow steps below to remediate violation for : Minimum password length ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Enable Captcha for External User Registration, Please follow steps below to remediate violation for : Enable the Hardened Java Security Manager Workday: Workday Tenant - Please follow steps below to remediate violation for : Disable Integration Subscriptions Zoom: Zoom Account - Please follow steps below to remediate violation for : Allow the use of an API tokens to integrate with 3rd-party closed captioning services
