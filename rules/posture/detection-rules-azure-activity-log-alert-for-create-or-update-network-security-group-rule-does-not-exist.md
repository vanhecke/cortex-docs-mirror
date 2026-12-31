# Azure Activity log alert for Create or update network security group rule does not exist
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SUBSCRIPTION
Clouds: AZURE
FID: 60000372
FType: Azure Activity log alert for Create or update network security group rule does not exist
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-activity-log-alert-for-create-or-update-network-security-group-rule-does-not-exist

## Description

Lack of an activity log alert for creation or update of network security group prevents timely detection of unauthorized network access modifications, increasing exposure to security risks. Network Security Groups control inbound and outbound traffic to network interfaces and subnets, acting as a virtual firewall. Without an activity log alert configured for such events, any modification to these critical access controls may remain undetected. An attacker could exploit this misconfiguration by altering NSG rules to open ports, allow traffic from untrusted sources, or block legitimate security monitoring, facilitating unauthorized access or data exfiltration. The misconfiguration significantly hinders an organization's ability to respond promptly to security incidents. Undetected changes to network access can lead to prolonged unauthorized access, data breaches, or denial of service. Establishing an activity log alert for network security group rule modifications is crucial for maintaining a strong security posture, ensuring that any attempts to alter network access are immediately flagged for investigation and remediation. To mitigate this risk, it is best practice to implement an activity log alert for operations involving creation or update of network security group. Proactive alerting ensures immediate visibility into critical network access changes, enabling rapid response to potential threats and preserving the integrity and confidentiality of resources.

## Remediation

Manual steps: Azure Subscription - Manual remediation steps: Log in to Azure Portal Click on Monitor (Left Panel) Select 'Alerts' Click on Create > Alert rule In 'Create an alert rule' page, choose the Scope as your Subscription and under the CONDITION section, choose 'Create or Update Security Rule (Microsoft.Network/networkSecurityGroups/securityRules)' and Other fields you can set based on your custom settings. Click on Create
