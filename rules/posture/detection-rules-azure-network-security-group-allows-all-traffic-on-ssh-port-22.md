# Azure Network Security Group allows all traffic on SSH port 22
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SECURITY_GROUP
Clouds: AZURE
FID: 60000047
FType: Azure Network Security Group allows all traffic on SSH port 22
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-network-security-group-allows-all-traffic-on-ssh-port-22

## Description

Azure Network Security Groups (NSGs) permitting unrestricted inbound traffic on SSH port 22 pose a significant security risk. Open SSH access without proper restrictions exposes resources to unauthorized connections and potential compromise. The NSG's rule allowing all inbound traffic on port 22 bypasses fundamental security best practices. This misconfiguration allows any IP address to connect to the resources via SSH, increasing the risk of brute-force attacks, unauthorized access, and data breaches. Attackers could exploit this to gain initial access and escalate privileges within the resources. The impact of this misconfiguration is the potential for complete system compromise, data exfiltration, and lateral movement within the organization's network. Restricting SSH access to only trusted IP addresses minimizes the attack surface and reduces the likelihood of successful attacks. Implementing strong access controls prevents unauthorized access and protects sensitive data. To remediate this, configure the NSG to only allow SSH connections from explicitly defined trusted IP addresses. Regularly review and update the allowed IP list, and consider using multi-factor authentication for SSH access for enhanced security. Restricting access to only necessary users and implementing strong passwords further enhances security.

## Remediation

[shared B0252]
