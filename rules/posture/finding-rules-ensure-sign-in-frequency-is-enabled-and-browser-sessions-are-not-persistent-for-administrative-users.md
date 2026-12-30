# Ensure Sign-in frequency is enabled and browser sessions are not persistent for Administrative users

ID: posture/finding-rules-ensure-sign-in-frequency-is-enabled-and-browser-sessions-are-not-persistent-for-administrative-users
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enable sign-in frequency and disable persistent browser sessions for administrative users to enforce regular re-authentication and prevent unauthorized access if a user's device or session is left unattended. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To configure Sign-in frequency and browser sessions persistence for Administrative users: Navigate to Microsoft Entra admin center https://entra.microsoft.com/. Click to Protection > Conditional Access. Click New policy Click Users and groups Under Include select Select users and groups and then select Directory roles. At a minimum, select the roles in the section below: Go to Target resources > Cloud apps > Include > select All cloud apps (and don't exclude any apps). Under Access controls > Grant > select Grant access > check Require multi-factor authentication (and nothing else). Under Session select Sign-in frequency and set to at most 4 hours for E3 tenants. E5 tenants with PIM can be set to a maximum value of 24 hours. Check Persistent browser session then select Never persistent in the drop-down menu. For Enable Policy select On and click Save At minimum these directory roles should be included for MFA: Application administrator Authentication administrator Billing administrator Cloud application administrator Conditional Access administrator Exchange administrator Global administrator Global reader Helpdesk administrator Password administrator Privileged authentication administrator Privileged role administrator Security administrator SharePoint administrator User administrator
