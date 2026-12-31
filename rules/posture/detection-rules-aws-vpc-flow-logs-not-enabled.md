# AWS VPC Flow Logs not enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_VPC
Clouds: AWS
FID: 60000025
FType: AWS VPC Flow Logs not enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-vpc-flow-logs-not-enabled

## Description

AWS Virtual Private Clouds (VPCs) lacking enabled flow logs present a significant security risk. This misconfiguration leaves organizations blind to network traffic entering and exiting their VPCs, hindering threat detection and incident response capabilities. AWS VPC Flow Logs provide crucial network traffic visibility. Disabling them prevents monitoring of inbound and outbound IP traffic to and from network interfaces within the VPC. Attackers could exploit this lack of visibility to infiltrate systems undetected, exfiltrate data, or conduct lateral movement within the network. Compromised instances might go unnoticed, leading to prolonged breaches and increased damage. The impact of this misconfiguration is substantial, potentially resulting in undetected data breaches, compromised systems, and significant financial losses. Enabling flow logs is crucial for maintaining network security posture, providing real-time insights into network activity for timely threat identification and response. Continuous monitoring of network traffic enables prompt detection of malicious activities. To mitigate this, immediately enable VPC Flow Logs on all VPCs. Configure logs to export to a centralized logging service such as AWS CloudWatch Logs or an external SIEM for comprehensive analysis. Regularly review log data to identify anomalies and potential security threats. Establish a process for ensuring flow logs remain enabled and actively monitored.

## Remediation

Manual steps: EC2 VPC - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to VPC Dashboard Click on 'Your VPCs' and Choose the reported VPC Click on the 'Flow logs' tab and follow the instructions as in link below to enable Flow Logs for the VPC: https://aws.amazon.com/blogs/aws/vpc-flow-logs-log-and-view-network-traffic-flows/
