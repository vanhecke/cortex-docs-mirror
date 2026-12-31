# Alibaba Cloud Security group allow internet traffic to Telnet port (23)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_SECURITY_GROUP
Clouds: ALIBABA_CLOUD
FID: 60000348
FType: Alibaba Cloud Security group allow internet traffic to Telnet port (23)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-security-group-allow-internet-traffic-to-telnet-port-23

## Description

Security groups permitting inbound internet traffic on Telnet port (23) pose a significant security risk. Telnet transmits data in plain text, making it highly susceptible to eavesdropping and man-in-the-middle attacks. This misconfiguration exposes Alibaba Cloud Virtual Machines to unauthorized access and potential compromise. Alibaba Cloud Security Groups control network traffic to Virtual Machines. By allowing inbound Telnet traffic from the internet, organizations expose their systems to attackers who can easily exploit the lack of encryption to gain unauthorized access. Successful attacks could lead to data breaches, system compromise, and lateral movement within the network. The impact of this misconfiguration includes sensitive data exposure, unauthorized access to systems, and potential disruption of services. Restricting access to only trusted sources mitigates these risks, ensuring that only authorized users and systems can connect to the Virtual Machines. This is critical for maintaining data integrity and confidentiality. To remediate, ensure that only explicitly trusted IP addresses are allowed inbound access to Telnet port (23). Ideally, Telnet should be disabled entirely, and replaced with a secure alternative such as SSH. Regularly review and update security group rules to maintain a strong security posture and prevent unauthorized access.

## Remediation

Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule with 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0 and 'Port Range' value as 23, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range Click on 'OK'
