# IP Hijacking risk due to a publicly exposed and vulnerable EC2 instance with risky Elastic IP Hijacking permissions
Sev: High
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001108
FType: IP Hijacking risk due to a publicly exposed and vulnerable EC2 instance with risky Elastic IP Hijacking permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ip-hijacking-risk-due-to-a-publicly-exposed-and-vulnerable-ec2-instance-with-risky-elastic-ip

## Description

Publicly exposed and vulnerable EC2 instances with 'ec2:DisassociateAddress' and 'ec2:EnableAddressTransfer' permissions pose a significant risk of Elastic IP hijacking. Attackers can exploit vulnerabilities in publicly accessible EC2 instances to gain unauthorized access. These permissions then allow attackers to disassociate and transfer the Elastic IP address associated with the compromised instance, potentially impacting other resources and services. This leads to data breaches, service disruptions, and reputational damage. Mitigate this risk by immediately revoking 'ec2:DisassociateAddress' and 'ec2:EnableAddressTransfer' permissions from the vulnerable EC2 instance unless explicitly required for legitimate operational needs. Implement strong access controls, regularly patch vulnerabilities, and minimize public exposure of EC2 instances. To prevent hijacking, enforce the principle of least privilege, regularly scan for vulnerabilities, and restrict public access to only necessary instances. Immediately patch vulnerabilities and revoke unnecessary permissions to minimize the attack surface.

## Remediation

[shared B0257]
