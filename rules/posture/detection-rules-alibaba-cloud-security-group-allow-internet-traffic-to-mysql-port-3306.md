# Alibaba Cloud Security group allow internet traffic to MySQL port (3306)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_SECURITY_GROUP
Clouds: ALIBABA_CLOUD
FID: 60000334
FType: Alibaba Cloud Security group allow internet traffic to MySQL port (3306)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-security-group-allow-internet-traffic-to-mysql-port-3306

## Description

Unrestricted inbound internet access on MySQL port 3306 for Alibaba Cloud Security Groups presents a significant security risk. This allows attackers to easily access and potentially compromise databases. The service in question is Alibaba Cloud's Security Group, a network-level firewall controlling inbound and outbound traffic for Alibaba Cloud resources. Opening port 3306 to the internet without proper restrictions bypasses crucial security controls. Attackers can leverage this misconfiguration to conduct brute-force attacks against MySQL databases, potentially leading to data breaches or complete server compromise. The impact of this misconfiguration is severe, ranging from data exfiltration and unauthorized database modifications to complete system control. Restricting access to only trusted IP addresses or internal networks prevents unauthorized access and reduces the attack surface, mitigating the risk of database breaches and data loss. Following the principle of least privilege significantly strengthens security posture. To remediate, configure Security Groups to allow inbound traffic on port 3306 only from trusted IP addresses or internal networks. Implement strong passwords and enable features like account lockouts to further protect against brute-force attacks. Regularly review and update Security Group rules to ensure they reflect current security requirements.

## Remediation

Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule having 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0 and 'Port Range' value as 3306, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range. Click on 'OK'
