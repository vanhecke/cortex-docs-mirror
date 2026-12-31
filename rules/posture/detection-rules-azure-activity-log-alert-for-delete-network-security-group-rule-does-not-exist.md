# Azure Activity log alert for Delete network security group rule does not exist
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBSCRIPTION
Clouds: AZURE
FID: 60000378
FType: Azure Activity log alert for Delete network security group rule does not exist
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-activity-log-alert-for-delete-network-security-group-rule-does-not-exist

## Description

Absence of an activity log alert for 'Delete network security group rule' prevents timely detection of critical network access changes, potentially allowing malicious actors to bypass security controls unnoticed. Network Security Groups are crucial for filtering network traffic to and from resources within a subscription. Failing to configure an activity log alert for 'Delete network security group rule' creates a significant misconfiguration. An adversary who compromises an account could silently remove or alter NSG rules, exposing backend services or Virtual Machines to the internet or untrusted networks, enabling unauthorized access or data breaches. The impact of this misconfiguration includes unauthorized access to critical assets, potential data exfiltration, and disruption of services. Such an oversight severely impairs an organization's ability to respond to security incidents promptly, as malicious activity might go unnoticed until significant damage has occurred. Implementing alerts for rule deletions ensures immediate visibility into potentially harmful changes. To mitigate this misconfiguration, establish an activity log alert specifically for the 'Delete network security group rule' operation across all subscriptions. Configure these alerts to trigger notifications to security operations teams or designated personnel. This proactive measure ensures that any attempts to modify or remove network security controls are immediately flagged, enabling a rapid response to potential threats.

## Remediation

Manual steps: Azure Subscription - Manual remediation steps: Log in to Azure Portal Click on Monitor (Left Panel) Select 'Alerts' Click on Create > Alert rule In 'Create an alert rule' page, choose the Scope as your Subscription and under the CONDITION section, choose 'Delete Security Rule (Microsoft.Network/networkSecurityGroups/securityRules)' and Other fields you can set based on your custom settings. Click on Create
