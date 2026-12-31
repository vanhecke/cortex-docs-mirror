# Alibaba Cloud Security group allow internet traffic to VNC Server port (5900)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_SECURITY_GROUP
Clouds: ALIBABA_CLOUD
FID: 60000354
FType: Alibaba Cloud Security group allow internet traffic to VNC Server port (5900)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-security-group-allow-internet-traffic-to-vnc-server-port-5900

## Description

Security groups permitting inbound internet traffic on VNC Server port (5900) expose Alibaba Cloud Virtual Machines to unauthorized access. This misconfiguration allows attackers to potentially gain control of the affected Virtual Machines. The VNC Server port (5900) facilitates remote desktop access to Virtual Machines. Allowing unrestricted inbound internet access to this port creates a significant security risk. Attackers can leverage brute-force attacks or exploit known vulnerabilities to compromise the Virtual Machines, gaining unauthorized access to sensitive data and potentially using them for malicious purposes. The impact of this misconfiguration could range from data breaches and service disruptions to complete system compromise and lateral movement within the cloud environment. Restricting access to only trusted IP addresses or internal networks minimizes the attack surface and mitigates the risks associated with unauthorized access. Implement least privilege by restricting inbound traffic on port 5900 to only trusted IP addresses. Regularly review and update security group rules, removing unnecessary permissions. Consider using alternative secure remote access methods like bastion hosts or VPNs to reduce the risk of direct exposure to the internet.

## Remediation

Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule with 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0 and 'Port Range' value as 5900, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range Click on 'OK'
