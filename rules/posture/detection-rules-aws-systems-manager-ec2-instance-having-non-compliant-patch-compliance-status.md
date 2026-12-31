# AWS Systems Manager EC2 instance having NON_COMPLIANT patch compliance status
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_SSM_RESOURCE_COMPLIANCE_SUMMARY
Clouds: AWS
FID: 60000849
FType: AWS Systems Manager EC2 instance having NON_COMPLIANT patch compliance status
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-systems-manager-ec2-instance-having-non-compliant-patch-compliance-status

## Description

Unpatched AWS EC2 instances managed by AWS Systems Manager pose a significant security risk. Attackers can exploit known vulnerabilities in outdated systems to gain unauthorized access or execute malicious code. AWS Systems Manager monitors EC2 instance patch compliance status. A 'NON_COMPLIANT' status, especially for critical or high-severity patches, indicates missing security updates. This misconfiguration leaves instances vulnerable to various attacks, including remote code execution, privilege escalation, and data breaches. The impact of this misconfiguration is substantial. Compromised instances can lead to data theft, service disruptions, and reputational damage. Maintaining up-to-date patches is crucial for minimizing the attack surface and ensuring system stability. Regular patching strengthens the security posture. To mitigate this risk, implement automated patching processes through AWS Systems Manager. Regularly scan for and apply critical and high-severity patches to all EC2 instances. Enable automatic patching for non-critical updates where appropriate. Monitor patch compliance status actively and promptly address any 'NON_COMPLIANT' instances.

## Remediation

To remediate the non-compliant managed instances please refer to the below URL: https://docs.aws.amazon.com/systems-manager/latest/userguide/patch-manager-compliance-remediation.html
