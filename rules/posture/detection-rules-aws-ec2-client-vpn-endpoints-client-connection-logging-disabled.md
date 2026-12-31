# AWS EC2 Client VPN endpoints client connection logging disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_CLIENT_VPN_ENDPOINT
Clouds: AWS
FID: 60000914
FType: AWS EC2 Client VPN endpoints client connection logging disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-ec2-client-vpn-endpoints-client-connection-logging-disabled

## Description

AWS EC2 Client VPN endpoints lacking client connection logging present a significant security risk. Disabling this feature prevents tracking user activity and compromises visibility into potential malicious actions on the VPN. Client VPN endpoints provide secure access to VPC resources. Connection logs record user logins, session durations, and other critical information. Without logging, unauthorized access, data breaches, or lateral movement within the VPC may go undetected, hindering incident response and security investigations. This lack of visibility increases the attack surface and the risk of successful compromise. The impact of this misconfiguration is the inability to monitor and detect suspicious activities on the VPN. This lack of auditability makes it difficult to identify security incidents, investigate breaches, and meet compliance requirements. Enabling connection logging is crucial for maintaining security posture and minimizing the risk of successful attacks. To mitigate this risk, enable client connection logging on all AWS EC2 Client VPN endpoints. Regularly review logs for anomalous activity. Implement robust security monitoring and intrusion detection systems to identify unauthorized access attempts, even if connection logging is not immediately available. Consider integrating the logs with a Security Information and Event Management (SIEM) system for centralized monitoring and analysis.

## Remediation

Manual steps: EC2 Client VPN Endpoint - Manual remediation steps: To enable connection logging for a new Client VPN endpoint, follow these steps: Sign into the AWS console and navigate to the Amazon VPC console In the navigation pane, choose 'Client VPN Endpoints' Select the 'Client VPN endpoint', choose 'Actions', and then choose 'Modify Client VPN endpoint' Under 'Connection logging', turn on 'Enable log details on client connections' For 'CloudWatch Logs log group name', choose the name of the CloudWatch Logs log group (Optional) For 'CloudWatch Logs log stream name', choose the name of the CloudWatch Logs log stream Choose 'Modify Client VPN endpoint'
