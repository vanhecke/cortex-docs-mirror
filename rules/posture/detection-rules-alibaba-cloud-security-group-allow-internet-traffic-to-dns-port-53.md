# Alibaba Cloud Security group allow internet traffic to DNS port (53)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_SECURITY_GROUP
Clouds: ALIBABA_CLOUD
FID: 60000351
FType: Alibaba Cloud Security group allow internet traffic to DNS port (53)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-security-group-allow-internet-traffic-to-dns-port-53

## Description

Security groups permitting inbound internet traffic on DNS port 53 present a significant misconfiguration risk. Allowing unrestricted inbound access to DNS services exposes Alibaba Cloud Virtual Machines to potential attacks. This misconfiguration exposes Alibaba Cloud Virtual Machines to various threats. Untrusted IPs can leverage open port 53 for DNS amplification attacks, potentially overwhelming your network resources. Malicious actors could also exploit this to conduct reconnaissance or launch further attacks against your infrastructure. The impact of this misconfiguration includes denial-of-service attacks, data breaches, and lateral movement within your network. Restricting access to only trusted IPs ensures that only legitimate DNS requests are processed, minimizing the attack surface and strengthening network security. Mitigate this risk by creating security groups that only allow inbound DNS traffic from specific trusted IP addresses or networks. Regularly review and update these security groups to reflect changes in your network topology and security posture. Implement robust monitoring to detect and respond to suspicious DNS traffic.

## Remediation

Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule with 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0 and 'Port Range' value as 53, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range Click on 'OK'
