# Connected apps are monitored for high-risk permissions to prevent over-privileged access
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: ATLASSIAN_3RD_PARTY_PLUGIN; GOOGLE_WORKSPACE_3RD_PARTY_PLUGIN; MICROSOFT_365_3RD_PARTY_PLUGIN; MICROSOFT_SHAREPOINT_3RD_PARTY_PLUGIN; MICROSOFT_TEAMS_3RD_PARTY_PLUGIN; SALESFORCE_3RD_PARTY_PLUGIN; SERVICENOW_3RD_PARTY_PLUGIN; SLACK_3RD_PARTY_PLUGIN; ZOOM_3RD_PARTY_PLUGIN
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/connected-apps-are-monitored-for-high-risk-permissions-to-prevent-over-privileged-access

## Description

3rd Party plugins or integrations often request broad permissions, such as the ability to read all files, delete data, or impersonate administrators. If these high-severity apps are compromised, attackers can bypass traditional security controls like MFA to exfiltrate sensitive data. To maintain a secure SaaS environment, ensure that all connected apps are reviewed for high-risk scopes and that over-privileged or untrusted plugins are identified and revoked

## Remediation

NA
