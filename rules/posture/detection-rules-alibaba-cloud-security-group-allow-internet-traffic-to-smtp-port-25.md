# Alibaba Cloud Security group allow internet traffic to SMTP port (25)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_SECURITY_GROUP
Clouds: ALIBABA_CLOUD
FID: 60000333
FType: Alibaba Cloud Security group allow internet traffic to SMTP port (25)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-security-group-allow-internet-traffic-to-smtp-port-25

## Description

Security groups permitting inbound internet traffic on SMTP port 25 expose Alibaba Cloud Virtual Machines to unauthorized access. This misconfiguration allows attackers to easily send spam emails, conduct brute-force attacks against email servers, or potentially compromise the entire system. The Alibaba Cloud Security Group service manages network traffic access to Virtual Machines. By default, all inbound traffic is blocked. Allowing inbound SMTP traffic from the internet without proper restrictions bypasses this security mechanism, increasing the attack surface. Attackers can exploit this to perform various malicious activities such as sending unsolicited bulk emails, launching denial-of-service attacks, or gaining unauthorized access to the system. A successful exploit could result in data breaches, reputational damage, and significant financial losses. Restricting inbound SMTP traffic to only trusted sources mitigates these risks. This best practice ensures only authorized entities can communicate with the email server, reducing the likelihood of successful attacks. To remediate this, configure Alibaba Cloud Security Groups to explicitly deny inbound traffic on port 25 from untrusted IP addresses. Only allow inbound connections from specific trusted IP addresses or internal networks necessary for legitimate SMTP communication. Regularly review and update security group rules to maintain a strong security posture.

## Remediation

Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule having 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0 and 'Port Range' value as 25, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range. Click on 'OK'
