# Azure Activity log alert for Create or update public IP address rule does not exist
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBSCRIPTION
Clouds: AZURE
FID: 60000900
FType: Azure Activity log alert for Create or update public IP address rule does not exist
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-activity-log-alert-for-create-or-update-public-ip-address-rule-does-not-exist

## Description

Lack of an activity log alert for changes to public IP address rules represents a significant misconfiguration, hindering the timely detection of unauthorized network exposure and potential compromise attempts. Public IP address rules control network access to resources, often defining inbound connectivity. Without an alert monitoring their creation or updates, malicious actors could modify these rules to establish unauthorized inbound connections, bypass existing security controls, or exfiltrate data, escalating an initial compromise. The impact of this misconfiguration includes delayed detection of unauthorized network changes, potentially leading to prolonged compromise, data breaches, and reputational damage. Proactive monitoring through activity log alerts provides immediate visibility into critical network perimeter modifications, enabling swift response. To mitigate this risk, configure an activity log alert that triggers when an operation to create or update public IP address rule occurs. This best practice ensures security teams are promptly notified of any alterations to network access rules, allowing for immediate investigation and response.

## Remediation

Manual steps: Azure Subscription - Manual remediation steps: Log in to Azure Portal Click on Monitor (Left Panel) Select 'Alerts' Click on Create > Alert rule In 'Create an alert rule' page, choose the Scope as your Subscription and under the CONDITION section, choose 'Create or Update Public Ip Address (Public Ip Address)' and Other fields you can set based on your custom settings. Click on Create
