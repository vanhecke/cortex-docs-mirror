# Azure Activity log alert for Update security policy does not exist
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBSCRIPTION
Clouds: AZURE
FID: 60000377
FType: Azure Activity log alert for Update security policy does not exist
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-activity-log-alert-for-update-security-policy-does-not-exist

## Description

Unmonitored Azure Activity log alert for changes to security policies represent a significant misconfiguration, potentially allowing malicious activity to go unnoticed within the environment. Azure Activity logs capture crucial management operations, including modifications to security policies. Failing to alert on 'Update security policy' events means critical changes that could weaken the security posture or create backdoors are not immediately flagged. An attacker gaining control of an administrative account could alter policies to disable security controls or grant themselves elevated privileges without detection. The impact of this misconfiguration includes delayed detection of malicious policy alterations, potential data exfiltration, or unauthorized resource access. Proactive monitoring of security policy updates is a foundational security best practice, enabling rapid response to suspicious administrative actions and maintaining the integrity of the security framework. To mitigate this, establish an activity log alert specifically for 'Update security policy' events across all subscriptions. Configure the alert to notify security operations centers or designated personnel immediately upon detection of any such change.

## Remediation

Manual steps: Azure Subscription - Manual remediation steps: Log in to Azure Portal Click on Monitor (Left Panel) Select 'Alerts' Click on Create > Alert rule In 'Create an alert rule' page, choose the Scope as your Subscription and under the CONDITION section, choose 'Update security policy (Microsoft.Security/policies)' and Other fields you can set based on your custom settings. Click on Create
