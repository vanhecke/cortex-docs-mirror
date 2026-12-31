# AWS OpenSearch attached security group overly permissive to all traffic
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_SECURITY_GROUP
Clouds: AWS
FID: 60000697
FType: AWS OpenSearch attached security group overly permissive to all traffic
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-opensearch-attached-security-group-overly-permissive-to-all-traffic

## Description

OpenSearch security groups allowing all traffic present a significant security risk, enabling unauthorized access and data breaches. AWS OpenSearch Service uses security groups to control inbound and outbound network traffic. A misconfiguration allowing all traffic exposes the OpenSearch cluster to attacks from untrusted IPs, potentially leading to data exfiltration, unauthorized modifications, or denial-of-service. Attackers could exploit this to gain complete control over the cluster. The impact of this misconfiguration is severe, ranging from data breaches and regulatory non-compliance to service disruption. Restricting access to known trusted IPs ensures only authorized entities can interact with the OpenSearch cluster, minimizing the attack surface and enhancing data security. To mitigate this, configure security groups to allow inbound traffic only from explicitly defined trusted IP addresses or CIDR blocks. Update these rules, removing any outdated or unnecessary entries.

## Remediation

Manual steps: EC2 Security Group - Manual remediation steps: Before making any changes, please check the impact on your applications/services. If the Security Group reported indeed need to restrict all traffic, follow the instructions below: Log in to the AWS console Navigate to the 'VPC' service Select the 'Security Group' reported in the alert Click on 'Inbound Rules' Remove the rule which has the 'Source' value as 0.0.0.0/0 or ::/0
