# Apps are configured to hide confidential or sensitive information in the UI to prevent information leaks
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_TEAMS_TENANT; POWER_BI_TENANT; SERVICENOW_INSTANCE; SLACK_ORGANIZATION; SNOWFLAKE_ACCOUNT; TABLEAU_SITE; WORKDAY_TENANT; ZENDESK_INSTANCE; ZOOM_ACCOUNT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/apps-are-configured-to-hide-confidential-or-sensitive-information-in-the-ui-to-prevent

## Description

In some cases, apps may show confidential information in the UI. Make sure you configure your apps to hide sensitive information in the UI, or prevent unauthorized users from accessing sensitive areas of the app, to prevent information leaks to unauthorized users.

## Remediation

Microsoft 365: Microsoft Teams Tenant - Please follow steps below to remediate violation for : Anonymous users can interact with apps in meetings Power Bi: Power Bi Tenant - Please follow steps below to remediate violation for : Apply sensitivity labels from data sources to their data in Power BI, Please follow steps below to remediate violation for : Automatically apply sensitivity labels to downstream content, Please follow steps below to remediate violation for : Show entry points for insights (preview), Please follow steps below to remediate violation for : Web content on dashboard tiles ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Cache-Control HTTP header value, Please follow steps below to remediate violation for : Mobile UI Obfuscation, Please follow steps below to remediate violation for : Configure the blur app option to improve security, Please follow steps below to remediate violation for : Require Obfuscation of Mobile App UI, Please follow steps below to remediate violation for : Require Clearing Pasteboard when Backgrounding Mobile Application, Please follow steps below to remediate violation for : Disable Unauthenticated Published Reports, Please follow steps below to remediate violation for : Hide User Comments on Articles Slack: Slack Organization - Please follow steps below to remediate violation for : Always indicate a channel’s workspace Snowflake: Snowflake Account - Please follow steps below to remediate violation for : Log SQL Query Parameter Values Tableau: Tableau Site - Please follow steps below to remediate violation for : Sensitive Lineage Data Workday: Workday Tenant - Please follow steps below to remediate violation for : Hide Former Worker Personal Data when Rehired, Please follow steps below to remediate violation for : Hide Total Salary & Allowances Zendesk: Zendesk Instance - Please follow steps below to remediate violation for : Enable Tags on Tickets, Please follow steps below to remediate violation for : Enable Automatic Ticket Tagging Zoom: Zoom Account - Please follow steps below to remediate violation for : Show the Zoom desktop application when sharing screens
