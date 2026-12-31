# Alibaba Cloud Security group allow internet traffic to SSH port (22)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_SECURITY_GROUP
Clouds: ALIBABA_CLOUD
FID: 60000332
FType: Alibaba Cloud Security group allow internet traffic to SSH port (22)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-security-group-allow-internet-traffic-to-ssh-port-22

## Description

Security groups permitting inbound internet traffic on SSH port 22 represent a significant misconfiguration. This exposes Alibaba Cloud ""Virtual Machines"" to unauthorized access attempts and potential compromise via brute-force attacks. The Alibaba Cloud Security Group service manages network access control for ""Virtual Machines"". Allowing unrestricted inbound SSH access from the internet bypasses essential security controls. Attackers can leverage this misconfiguration to scan for vulnerable instances, attempting to gain unauthorized access and potentially escalating privileges within the cloud environment. The impact of this misconfiguration could range from unauthorized access to sensitive data and systems to full server compromise and data exfiltration. Restricting SSH access to only trusted IP addresses is crucial for mitigating these risks and maintaining the integrity of your cloud infrastructure. This ensures only authorized users can connect, minimizing the attack surface and improving overall security posture. To remediate this, restrict SSH access on your security groups to only trusted IP addresses or utilize more secure methods like bastion hosts. Regularly review and update security group rules, removing unnecessary inbound internet access. Implement rate limiting to mitigate brute-force attacks and monitor SSH login attempts for suspicious activity.

## Remediation

Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule having 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0 and 'Port Range' value as 22, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range. Click on 'OK'
