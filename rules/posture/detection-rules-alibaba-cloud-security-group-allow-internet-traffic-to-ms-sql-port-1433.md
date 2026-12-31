# Alibaba Cloud Security group allow internet traffic to MS SQL port (1433)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_SECURITY_GROUP
Clouds: ALIBABA_CLOUD
FID: 60000349
FType: Alibaba Cloud Security group allow internet traffic to MS SQL port (1433)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-security-group-allow-internet-traffic-to-ms-sql-port-1433

## Description

Security groups permitting inbound internet traffic on MS SQL port (1433) expose Alibaba Cloud Virtual Machines to unauthorized access. This misconfiguration allows attackers to directly connect to the database server, potentially leading to data breaches or server compromise. The Alibaba Cloud Security Group service manages network traffic to and from Virtual Machines. By default, all inbound traffic is blocked. Allowing inbound traffic on port 1433 from the internet without proper restrictions bypasses this security mechanism. Attackers could exploit this by launching brute-force attacks against the database, potentially gaining access with default or weak credentials. Successful exploitation could lead to data exfiltration, unauthorized database modifications, or complete server control. Restricting access to only trusted IP addresses or internal networks minimizes the attack surface and improves overall database security. This best practice prevents unauthorized access and mitigates the risk of data breaches and system compromise. To mitigate this misconfiguration, restrict inbound traffic on port 1433 to only trusted IP addresses or specific Virtual Machines within your Alibaba Cloud environment. Implement robust authentication mechanisms such as strong passwords and multi-factor authentication. Regularly review and update security group rules to ensure they align with your organization's security policies. Consider using a dedicated database security group for enhanced control.

## Remediation

Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule with 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0 and 'Port Range' value as 1433, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range Click on 'OK'
