# Azure Activity log alert for Delete network security group does not exist
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBSCRIPTION
Clouds: AZURE
FID: 60000374
FType: Azure Activity log alert for Delete network security group does not exist
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-activity-log-alert-for-delete-network-security-group-does-not-exist

## Description

The policy identifies a misconfiguration where an activity log alert for the deletion of network security groups is absent, hindering prompt detection of critical network access changes. Network Security Groups (NSGs) are fundamental security layers that filter network traffic to and from resources within a virtual network. When an activity log alert for the deletion of an NSG is not configured, security teams lose immediate visibility into changes affecting network access controls. An attacker, once gaining initial access, could delete an NSG to bypass existing firewall rules, open ports, or enable unrestricted communication to sensitive resources, making it easier to move laterally or exfiltrate data without immediate detection. The absence of an alert for NSG deletion significantly delays the detection of unauthorized network access modifications, potentially allowing attackers to maintain persistence or escalate privileges unnoticed. This misconfiguration impairs incident response capabilities by removing a critical detection mechanism for malicious activity. Establishing such an alert provides an immediate notification of changes to network perimeters, enabling rapid investigation and remediation, thereby safeguarding data integrity and confidentiality. To mitigate this misconfiguration, implement an activity log alert specifically designed to trigger upon the 'Delete network security group' operation. Configure the alert to notify security operations centers or relevant personnel through appropriate channels, such as email, SMS, or integration with security information and event management systems. Regularly review and test these alerts to ensure they are functioning correctly and that response procedures are well-defined for any triggered event.

## Remediation

Manual steps: Azure Subscription - Manual remediation steps: Log in to Azure Portal Click on Monitor (Left Panel) Select 'Alerts' Click on Create > Alert rule In 'Create an alert rule' page, choose the Scope as your Subscription and under the CONDITION section, choose 'Delete Network Security Group (Microsoft.Network/networkSecurityGroups)' and Other fields you can set based on your custom settings. Click on Create
