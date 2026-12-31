# Alibaba Cloud Security group allow internet traffic to HTTP port (80)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_SECURITY_GROUP
Clouds: ALIBABA_CLOUD
FID: 60000346
FType: Alibaba Cloud Security group allow internet traffic to HTTP port (80)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-security-group-allow-internet-traffic-to-http-port-80

## Description

Security groups permitting inbound internet traffic on HTTP port 80 represent a significant misconfiguration. Allowing unrestricted access to this port exposes applications to various attacks, including brute-force attacks targeting credentials and injection vulnerabilities. Alibaba Cloud Security Groups control network access to resources like Elastic Compute Service (ECS) instances. By default, a security group might allow all inbound traffic, creating a wide attack surface. Unrestricted access to port 80 exposes web servers to unauthorized access, data breaches, and denial-of-service attacks. Attackers can exploit this to gain unauthorized access to sensitive data or deploy malware. The impact of this misconfiguration is substantial, ranging from data breaches and service disruptions to complete system compromise. Restricting access to only trusted sources significantly reduces the attack surface and mitigates the risk of unauthorized access. This best practice ensures that only legitimate requests reach your application. Mitigate this risk by configuring security groups to only allow inbound HTTP traffic from specific, trusted IP addresses or ranges. Regularly review and update security group rules, removing any unnecessary permissions. Consider implementing web application firewalls (WAFs) for added protection against common web vulnerabilities.

## Remediation

Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule with 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0 and 'Port Range' value as 80, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range Click on 'OK'
