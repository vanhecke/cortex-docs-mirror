# Alibaba Cloud Security group allow internet traffic to MS SQL Monitor port (1434)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_SECURITY_GROUP
Clouds: ALIBABA_CLOUD
FID: 60000352
FType: Alibaba Cloud Security group allow internet traffic to MS SQL Monitor port (1434)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-security-group-allow-internet-traffic-to-ms-sql-monitor-port-1434

## Description

Unrestricted inbound internet access on Alibaba Cloud Security Groups to the MS SQL Monitor port (1434) exposes Alibaba Cloud Virtual Machines to unauthorized access. This misconfiguration allows attackers to easily scan and potentially compromise database servers. The MS SQL Monitor port (1434) facilitates monitoring and management of Microsoft SQL Server instances. Allowing unrestricted inbound internet access on this port creates a significant security risk. Attackers can leverage this open port to launch brute-force attacks, SQL injection attempts, or other exploits against vulnerable database servers, potentially leading to data breaches or complete system compromise. A successful attack exploiting this misconfiguration could result in data exfiltration, unauthorized database modifications, or even complete server control. Restricting access to this port is crucial for protecting sensitive data and maintaining the integrity of the database systems. Limiting access only to trusted IP addresses or internal networks mitigates the risk of unauthorized access and reduces the attack surface. To mitigate this risk, restrict inbound traffic on port 1434 to only trusted IP addresses or internal networks within your Alibaba Cloud environment. Regularly review and update your security group rules, ensuring only necessary ports and protocols are open to specific trusted sources. Employ additional security measures such as network segmentation and database firewalls to further enhance the protection of your MS SQL servers.

## Remediation

Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule with 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0 and 'Port Range' value as 1434, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range Click on 'OK'
