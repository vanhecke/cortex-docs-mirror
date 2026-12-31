# Alibaba Cloud Security group allow internet traffic to FTP port (21)
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_ECS_SECURITY_GROUP
Clouds: ALIBABA_CLOUD
FID: 60000347
FType: Alibaba Cloud Security group allow internet traffic to FTP port (21)
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-security-group-allow-internet-traffic-to-ftp-port-21

## Description

Security groups permitting inbound internet traffic on FTP port 21 represent a significant misconfiguration. This exposes Alibaba Cloud Virtual Machines to unauthorized access and potential compromise. The FTP service, by default, listens on port 21. Allowing unrestricted inbound access to this port from the internet creates a large attack surface. Attackers can leverage this to launch brute-force attacks against FTP credentials, potentially gaining unauthorized access to sensitive data stored on the Virtual Machines. Successful exploitation could lead to data breaches, data exfiltration, and system compromise. The impact of this misconfiguration includes data loss, unauthorized access to sensitive information, and potential reputational damage. Restricting inbound traffic to only necessary ports minimizes the attack surface and improves overall security posture. This best practice helps prevent unauthorized access and reduces the risk of successful attacks targeting FTP credentials. To mitigate this risk, restrict inbound traffic on port 21 to only trusted IP addresses or ranges. Consider disabling FTP entirely if not absolutely necessary. Implement strong password policies for all FTP accounts and monitor FTP login attempts for suspicious activity. Regularly review and update security group rules to maintain a secure configuration.

## Remediation

Log in to Alibaba Cloud Portal Go to Elastic Compute Service In the left-side navigation pane, choose Network & Security > Security Groups Select the reported security group and then click Add Rules in the Actions column In Inbound tab, Select the rule with 'Action' as Allow, 'Authorization Object' as 0.0.0.0/0 and 'Port Range' value as 21, Click Modify in the Actions column Replace the value 0.0.0.0/0 with specific IP address range Click on 'OK'
