# Alibaba Cloud Security group allow internet traffic to VNC Listener port (5500)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_SECURITY_GROUP
Clouds: ALIBABA_CLOUD
FID: 60000353
FType: Alibaba Cloud Security group allow internet traffic to VNC Listener port (5500)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-security-group-allow-internet-traffic-to-vnc-listener-port-5500

## Description

Security groups permitting inbound internet traffic on VNC Listener port (5500) expose Alibaba Cloud Virtual Machines to unauthorized access. This misconfiguration allows attackers to connect to the VNC server, potentially gaining control of the Virtual Machine. The VNC Listener port (5500) provides a graphical interface to manage Virtual Machines. Allowing unrestricted inbound access on this port from the internet bypasses essential security controls. Attackers can leverage this to launch brute-force attacks, ultimately leading to Virtual Machine compromise and data breaches. Compromised Virtual Machines can be used for various malicious activities, including data exfiltration, lateral movement within the network, and launching further attacks. Restricting access to only trusted IP addresses significantly reduces the attack surface and mitigates the risk of unauthorized access. Implement a least privilege model for security groups. Only allow inbound traffic on port 5500 from specific, trusted IP addresses. Regularly review and update security group rules, removing any unnecessary or outdated permissions.

## Remediation

Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule with 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0 and 'Port Range' value as 5500, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range Click on 'OK'
