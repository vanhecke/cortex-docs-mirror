# Azure Activity log alert for Create or update security solution does not exist
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBSCRIPTION
Clouds: AZURE
FID: 60000379
FType: Azure Activity log alert for Create or update security solution does not exist
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-activity-log-alert-for-create-or-update-security-solution-does-not-exist

## Description

A missing activity log alert for security solution creation or updates represents a significant misconfiguration, leaving critical security posture changes unmonitored. Configuring activity log alerts specifically for 'Create or update security solution' events is crucial. Without these alerts, any malicious actor or insider threat could modify, disable, or remove existing security controls, such as firewalls, security groups, or endpoint protection settings. This misconfiguration allows an attacker to operate undetected for longer periods, potentially escalating privileges or exfiltrating data before the compromise is noticed. The impact of this misconfiguration can range from compromised data integrity and confidentiality to full system takeover and significant operational disruption. Failing to track changes to security solutions enables attackers to easily bypass defenses, leading to severe financial penalties, reputational damage, and non-compliance with regulatory requirements. Implementing these alerts ensures prompt awareness and response to potential security breaches. To mitigate this risk, establish activity log alerts for all 'Create or update security solution' operations across the environment. Ensure these alerts are configured to trigger notifications to security operations teams and integrated with centralized security information and event management systems for real-time monitoring and incident response. This practice provides immediate visibility into critical security control modifications.

## Remediation

Manual steps: Azure Subscription - Manual remediation steps: Log in to Azure Portal Click on Monitor (Left Panel) Select 'Alerts' Click on Create > Alert rule In 'Create an alert rule' page, choose the Scope as your Subscription and under the CONDITION section, choose 'Create or Update Security Solutions (Microsoft.Security/securitySolutions)' and Other fields you can set based on your custom settings. Click on Create
