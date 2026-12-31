# Azure Activity log alert for Create or update network security group does not exist
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBSCRIPTION
Clouds: AZURE
FID: 60000373
FType: Azure Activity log alert for Create or update network security group does not exist
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-activity-log-alert-for-create-or-update-network-security-group-does-not-exist

## Description

Lack of an activity log alert for 'Create or update network security group' operations hinders timely detection of unauthorized network access changes and potential security breaches. Network Security Groups control inbound and outbound traffic to network interfaces and subnets. Failing to monitor 'Create or update network security group' operations means changes to network access rules can go unnoticed. An attacker who gains initial access could modify NSGs to open critical ports, enabling lateral movement, data exfiltration, or establishing persistent control without immediate detection, severely compromising network security. This misconfiguration significantly increases the risk of undetected malicious activity, leading to potential data breaches, unauthorized resource access, and service disruption. Without timely alerts, incident response efforts are delayed, making forensic analysis challenging. Implementing alerts for NSG modifications is a fundamental security best practice to ensure network perimeter integrity and prompt detection of suspicious changes. To mitigate this risk, create activity log alerts specifically for 'Create or update network security group' operations. Configure these alerts to trigger notifications to security teams or integrate them with a centralized security monitoring system. This ensures immediate visibility into any modifications to network access controls, allowing for rapid investigation and response to unauthorized or suspicious changes.

## Remediation

Manual steps: Azure Subscription - Manual remediation steps: Log in to Azure Portal Click on Monitor (Left Panel) Select 'Alerts' Click on Create > Alert rule In 'Create an alert rule' page, choose the Scope as your Subscription and under the CONDITION section, choose 'Create or Update Network Security Group (Microsoft.Network/networkSecurityGroups)' and Other fields you can set based on your custom settings. Click on Create
