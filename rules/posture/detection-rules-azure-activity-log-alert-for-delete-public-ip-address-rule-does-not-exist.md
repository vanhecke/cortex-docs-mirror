# Azure Activity log alert for Delete public IP address rule does not exist
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBSCRIPTION
Clouds: AZURE
FID: 60000901
FType: Azure Activity log alert for Delete public IP address rule does not exist
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-activity-log-alert-for-delete-public-ip-address-rule-does-not-exist

## Description

Absence of Azure activity log alert for 'Delete Public IP address' operations prevents timely detection of critical network resource changes, potentially obscuring malicious activity or misconfigurations. Public IP addresses are vital for enabling external network connectivity to services, making them critical components of network infrastructure. Without an alert for their deletion, a malicious actor could delete a public IP address, disrupting legitimate services, or even re-provision the IP in another subscription to hijack traffic without immediate detection, leading to a denial of service or facilitating data exfiltration. The impact of not monitoring these deletions includes prolonged service outages, difficulty in tracing malicious activity back to its source, and a significantly degraded security posture. Implementing timely alerts is crucial for identifying potential misconfigurations or malicious actions against core network infrastructure before significant operational or security damage occurs, ensuring continuous availability and integrity. Establish an activity log alert to specifically trigger upon the 'Delete Public IP address' operation. This ensures that any attempts to remove these critical network resources are immediately reported to security operations, enabling rapid investigation and a focused response to potential threats.

## Remediation

Manual steps: Azure Subscription - Manual remediation steps: Log in to Azure Portal Click on Monitor (Left Panel) Select 'Alerts' Click on Create > Alert rule In 'Create an alert rule' page, choose the Scope as your Subscription and under the CONDITION section, choose 'Delete Public Ip Address (Public Ip Address)' and Other fields you can set based on your custom settings. Click on Create
