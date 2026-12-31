# Azure Activity log alert for Delete security solution does not exist
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBSCRIPTION
Clouds: AZURE
FID: 60000381
FType: Azure Activity log alert for Delete security solution does not exist
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-activity-log-alert-for-delete-security-solution-does-not-exist

## Description

The absence of an activity log alert for 'Delete security solution' events can obscure critical changes to an environment's security posture. This misconfiguration prevents timely detection of actions that weaken defenses, posing a significant risk. The 'Delete security solution' event indicates the removal or deactivation of security controls within the environment. Without a configured activity log alert for this specific setting, such critical administrative actions, whether accidental or malicious, may go unnoticed. This blind spot could allow an attacker to discreetly disable protective measures, facilitating further compromise without immediate detection. The impact of this misconfiguration includes delayed incident response and an increased dwell time for adversaries. Without immediate notification of security solution deletions, security teams lose valuable time to react, investigate, and remediate. This oversight directly undermines an organization's ability to maintain a robust security posture and could lead to compliance violations due to inadequate monitoring. To mitigate this risk, establish an activity log alert specifically for 'Delete security solution' events across all subscriptions. This ensures that any attempt to remove or disable security solutions is promptly identified, allowing for rapid investigation and corrective action.

## Remediation

Manual steps: Azure Subscription - Manual remediation steps: Log in to Azure Portal Click on Monitor (Left Panel) Select 'Alerts' Click on Create > Alert rule In 'Create an alert rule' page, choose the Scope as your Subscription and under the CONDITION section, choose 'Delete Security Solutions (Microsoft.Security/securitySolutions)' and Other fields you can set based on your custom settings. Click on Create
