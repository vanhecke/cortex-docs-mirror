# Alibaba Cloud Security group allow internet traffic to RDP port (3389)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_SECURITY_GROUP
Clouds: ALIBABA_CLOUD
FID: 60000335
FType: Alibaba Cloud Security group allow internet traffic to RDP port (3389)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-security-group-allow-internet-traffic-to-rdp-port-3389

## Description

Security groups permitting inbound internet traffic on RDP port 3389 expose Alibaba Cloud Virtual Machines to unauthorized access. This misconfiguration creates a significant security risk. The Alibaba Cloud Security Group service manages network access control for Virtual Machines. Allowing unrestricted inbound traffic on port 3389 from the internet bypasses essential security controls. Attackers can easily leverage this to launch brute-force attacks, potentially gaining unauthorized access and compromising sensitive data. A successful attack could lead to data breaches, ransomware infections, and complete system compromise. Restricting access to only trusted IP addresses and employing multi-factor authentication significantly mitigates these risks, enhancing the overall security posture. Implement least privilege access by allowing RDP access only from specific trusted IP addresses or through a VPN. Regularly review and update security group rules, removing any unnecessary inbound access. Enable additional security measures like multi-factor authentication and intrusion detection systems to further protect against unauthorized access attempts.

## Remediation

Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule having 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0 and 'Port Range' value as 3389, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range. Click on 'OK'
