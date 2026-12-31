# Credential exposure risk due to a publicly exposed and vulnerable EC2 instance with risky credentials exposure permissions
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: EC2_INSTANCE
Clouds: AWS
FID: 60001106
FType: Credential exposure risk due to a publicly exposed and vulnerable EC2 instance with risky credentials exposure permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/credential-exposure-risk-due-to-a-publicly-exposed-and-vulnerable-ec2-instance-with-risky

## Description

Publicly exposed and vulnerable AWS EC2 instances with excessive permissions pose a significant security risk. Malicious actors could compromise these instances, gaining unauthorized access to sensitive data and resources. Attackers could exploit this attack path by leveraging publicly accessible vulnerabilities to gain initial access to the EC2 instance. The presence of excessive permissions, such as 'ec2:getpassworddata' and 'iam:createaccesskey', then allows attackers to escalate privileges and access other AWS resources, potentially leading to data breaches or account compromise. Mitigation involves immediately restricting public access to the EC2 instance. This is crucial to prevent unauthorized access attempts. Next, review and minimize the instance's permissions, granting only the least privilege necessary for its intended function. Regular vulnerability scanning and patching are also essential for preventing exploitation. To prevent future occurrences, enforce a least privilege security model. Regularly review and audit EC2 instance permissions, removing unnecessary access rights. Implement robust vulnerability management practices, including regular patching and automated scanning. Restrict public access to EC2 instances whenever possible.

## Remediation

[shared B0257]
