# Alibaba Cloud Security group allow internet traffic to Oracle DB port (1521)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_SECURITY_GROUP
Clouds: ALIBABA_CLOUD
FID: 60000355
FType: Alibaba Cloud Security group allow internet traffic to Oracle DB port (1521)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-security-group-allow-internet-traffic-to-oracle-db-port-1521

## Description

Security groups permitting inbound internet traffic on Oracle DB port (1521) expose databases to unauthorized access. This misconfiguration allows attackers to directly connect to the database server without any authentication, potentially leading to data breaches or server compromise. The Alibaba Cloud Security group controls network access to Alibaba Cloud resources. Allowing inbound internet access on port 1521 for Oracle databases bypasses essential security controls. Attackers can leverage this to perform SQL injection, exploit known database vulnerabilities, or initiate brute-force attacks to gain credentials. A successful attack could result in data exfiltration, unauthorized database modifications, and service disruption. Restricting access to only trusted IP addresses or virtual networks prevents unauthorized connections, minimizing the attack surface and protecting sensitive data. This best practice enhances overall database security posture. Implement a least privilege approach, allowing inbound traffic on port 1521 only from trusted IP addresses or Virtual Private Clouds. Regularly review and update security group rules to ensure they align with current security needs.

## Remediation

Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule with 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0 and 'Port Range' value as 1521, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range Click on 'OK'
