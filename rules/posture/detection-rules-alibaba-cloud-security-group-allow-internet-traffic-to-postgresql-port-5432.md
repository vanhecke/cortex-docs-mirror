# Alibaba Cloud Security group allow internet traffic to PostgreSQL port (5432)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_SECURITY_GROUP
Clouds: ALIBABA_CLOUD
FID: 60000356
FType: Alibaba Cloud Security group allow internet traffic to PostgreSQL port (5432)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-security-group-allow-internet-traffic-to-postgresql-port-5432

## Description

Security groups permitting inbound internet traffic on PostgreSQL port 5432 represent a significant misconfiguration. This exposes the database to unauthorized access and potential compromise from untrusted IPs. Alibaba Cloud Security Groups manage network access to resources like PostgreSQL databases. Allowing unrestricted inbound connections on port 5432 from the internet bypasses essential security controls. Attackers can exploit this misconfiguration to launch brute-force attacks, gaining unauthorized access to sensitive data and potentially compromising the entire database server. The impact of this misconfiguration includes data breaches, data exfiltration, and service disruption. Restricting access to only trusted IP addresses significantly reduces the attack surface and strengthens the database's security posture. Implementing least privilege access principles minimizes the potential damage from a successful attack. To mitigate this risk, restrict inbound traffic on port 5432 to only explicitly allowed IP addresses or ranges. Implement robust authentication mechanisms, such as strong passwords and multi-factor authentication. Regularly review and update security group rules to ensure they align with current security requirements. Consider using a database firewall for added protection.

## Remediation

Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule with 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0 and 'Port Range' value as 5432, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range Click on 'OK'
