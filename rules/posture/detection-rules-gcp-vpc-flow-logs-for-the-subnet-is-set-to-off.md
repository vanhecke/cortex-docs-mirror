# GCP VPC Flow logs for the subnet is set to Off
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_SUBNET
Clouds: GCP
FID: 60000145
FType: GCP VPC Flow logs for the subnet is set to Off
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vpc-flow-logs-for-the-subnet-is-set-to-off

## Description

Disabling VPC flow logs on Google Cloud Platform (GCP) subnets creates a significant security risk by hindering network traffic visibility. This lack of monitoring prevents detection of malicious activities and compromises network security posture. GCP VPC flow logs record metadata about network traffic within a subnet. Disabling this feature eliminates the ability to analyze network activity for suspicious patterns, such as unauthorized access attempts or data exfiltration. Attackers can leverage this lack of visibility to move laterally within the network undetected. The impact of this misconfiguration is the inability to detect and respond to security incidents effectively. Comprehensive network monitoring is crucial for maintaining a strong security posture; flow logs provide essential data for security analysis, incident response, and compliance audits. Without them, identifying and remediating threats becomes significantly more difficult. To mitigate this risk, ensure that VPC flow logs are enabled for all subnets. Regularly review the flow log configurations and ensure they are capturing sufficient data for thorough analysis. Implement a centralized logging and monitoring system to aggregate and analyze the data from these logs, enabling proactive threat detection and response.

## Remediation

Manual steps: Google VPC Subnet - Manual remediation steps: Login to GCP Portal Goto VPC Network (on Left Panel) Select the reported VPC network and then click on the alerted subnet On 'Subnet details' page, click on 'EDIT' Set 'Flow Logs' to value 'On' Click on 'SAVE' For more information, refer : https://cloud.google.com/vpc/docs/using-flow-logs#enable-subnet
