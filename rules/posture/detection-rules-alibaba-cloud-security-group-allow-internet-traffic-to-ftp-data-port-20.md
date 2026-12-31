# Alibaba Cloud Security group allow internet traffic to FTP-Data port (20)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_SECURITY_GROUP
Clouds: ALIBABA_CLOUD
FID: 60000350
FType: Alibaba Cloud Security group allow internet traffic to FTP-Data port (20)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-security-group-allow-internet-traffic-to-ftp-data-port-20

## Description

Security groups permitting inbound internet traffic on FTP-Data port (20) pose a significant risk of unauthorized access. Exposure of this port allows attackers to easily connect to FTP servers, potentially leading to data breaches and server compromises. Alibaba Cloud Security Groups control network access to resources like Virtual Machines. Allowing unrestricted inbound internet access on port 20 exposes these servers to brute-force attacks and unauthorized data access. Failing to implement proper restrictions increases the attack surface and weakens overall network security. A misconfiguration allowing internet access to port 20 can result in data theft, unauthorized file modifications, and potential server control by malicious actors. Restricting access to only trusted IP addresses and implementing strong password policies significantly mitigates these risks. This best practice minimizes the attack surface, improving overall network security. Mitigate this risk by restricting inbound access on port 20. Only allow traffic from explicitly trusted IP addresses. Regularly review and update security group rules to maintain a secure network posture.

## Remediation

Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule with 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0 and 'Port Range' value as 20, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range Click on 'OK'
