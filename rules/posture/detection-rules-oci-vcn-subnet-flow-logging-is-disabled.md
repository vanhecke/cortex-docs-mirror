# OCI VCN subnet flow logging is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_NETWORKING_SUBNET
Clouds: OCI
FID: 60000929
FType: OCI VCN subnet flow logging is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-vcn-subnet-flow-logging-is-disabled

## Description

Disabled flow logging on Oracle Cloud Infrastructure (OCI) Virtual Cloud Network (VCN) subnets allows unauthorized network traffic to go undetected. This lack of visibility hinders the identification of malicious activity and compromises network security. The OCI VCN flow logging service records network traffic within a subnet. Disabling this feature prevents monitoring of all network traffic within the specified subnet. Consequently, attackers could exploit this misconfiguration to move laterally within your network undetected, potentially leading to data breaches or system compromise. Without logs, identifying the source and impact of an attack becomes significantly more challenging and time-consuming. The impact of this misconfiguration is the complete lack of network traffic visibility within affected subnets. This significantly reduces the ability to detect and respond to security incidents, such as data exfiltration or unauthorized access. Enabling VCN flow logs provides crucial network monitoring capabilities, enhancing security posture and enabling proactive threat detection. To mitigate this risk, ensure that VCN flow logging is enabled on all subnets. Regularly review and verify the status of flow logs to ensure continued monitoring. Consider configuring log destinations to a centralized logging system for easier analysis and alerting. Implement monitoring and alerting based on flow log data to proactively detect anomalous traffic patterns.

## Remediation

Manual steps: OCI Networking Subnet - Manual remediation steps: To configure VCN flow log for reported subnet, follow below URL: https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/vcn-flow-logs-enable.htm#vcn-flow-logs-enable
