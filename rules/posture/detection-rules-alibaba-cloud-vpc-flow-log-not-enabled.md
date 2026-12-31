# Alibaba Cloud VPC flow log not enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_VPC
Clouds: ALIBABA_CLOUD
FID: 60001500
FType: Alibaba Cloud VPC flow log not enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-vpc-flow-log-not-enabled

## Description

Alibaba Cloud VPCs without enabled flow logs present a significant security risk. This lack of visibility hinders the detection of malicious network activity, data breaches, and policy violations. VPC flow logs record network traffic entering and exiting virtual machines within a VPC. Disabling this feature severely limits network monitoring capabilities. Attackers could exploit this lack of visibility to move laterally within the network, exfiltrate data, or remain undetected. Compromised systems may go unnoticed without the detailed traffic information provided by flow logs. The impact of this misconfiguration is a significant reduction in network security posture. Without flow logs, security teams lack crucial data for incident response and threat hunting. This increases the likelihood of successful attacks and compromises, leading to potential data loss, regulatory fines, and reputational damage. Comprehensive network monitoring is essential for effective security. To mitigate this, enable VPC flow logs on all Alibaba Cloud VPCs. Configure logs to be delivered to a centralized logging and security information and event management (SIEM) system for analysis. Regularly review and analyze the collected flow logs to identify and address any suspicious network activity promptly.

## Remediation

Manual steps: Alibaba Virtual Private Cloud - Manual remediation steps: Log in to Alibaba Cloud Portal Navigate to VPC console Under 'O&M and Monitoring', click on 'Flow Log' Create and configure a new flow log for the reported VPC, specifying the required traffic filters and log storage destination Enable and save the configuration
